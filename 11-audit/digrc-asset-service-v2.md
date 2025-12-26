[39 tools called]

# 🧾 Pre-Production Audit Report

**

## 1. Executive Summary

| Category | Critical | High | Medium | Low | Overall Risk |
|-----------|-----------|-------|--------|-----|--------------|
| Security | 2 | 3 | 1 | 1 | **High** |
| Performance | 0 | 2 | 2 | 0 | **Medium** |
| Code Quality | 0 | 1 | 3 | 1 | **Medium** |
| Deployment | 0 | 1 | 1 | 0 | **Medium** |

**Overall Recommendation:** ❌ *Not ready for production.*  
**Next Steps:** Resolve all critical and high-risk issues, then re-run a full audit.

---

## 2. Detailed Findings

### 🔐 Security Issues

#### Issue #1 — Admin guard bypass when secret unset
**File:** `src/auth/admin.guard.ts`  
**Severity:** Critical  
**Description:** If `ASSET_SERVICE_PRIVATE_ACCESS_KEY` is missing, the comparison falls back to `undefined == undefined`, allowing unauthenticated access to admin endpoints. This conflicts with the security controls in `ref.md §5`.  
**Impact:** Administrative routes can be invoked without credentials whenever the environment is misconfigured.

```7:12:src/auth/admin.guard.ts
  validateUser(authHeader: string): boolean {
    if (authHeader["authorization"] == this.env.get("ASSET_SERVICE_PRIVATE_ACCESS_KEY")){
        return true
    }
    return false
  }
```

**✅ Recommendation:**
- Fail fast when the secret is absent and log the misconfiguration.
- Use constant-time comparison and enforce `Bearer` token format.
- Add automated configuration validation during startup.

---

#### Issue #2 — JWT algorithm confusion vulnerability
**File:** `src/auth/jwtHandler.ts`  
**Severity:** Critical  
**Description:** `jsonwebtoken.verify` is invoked without restricting algorithms. With a public RSA key, an attacker can forge an HS256 token using the public key as the shared secret (algorithm confusion).  

```46:58:src/auth/jwtHandler.ts
export async function jwtVerifyRsa(bearerToken) {
    try {
        let auth = await jwt.verify(bearerToken, RsaPubKeyContent)
        let now = Date.now() / 1000
        if (auth.exp < now) {
            throw new Error("jwt token expired")
        }
        if (auth === null) throw new Error("invalid token")
        return auth
    } catch (e) {
        throw new Error("jwt token expired")
    }
}
```

**Impact:** Crafted tokens can bypass authentication, violating `ref.md §5` secure auth guidance.

**✅ Recommendation:**
- Restrict allowed algorithms (`algorithms: ['RS256']`) and enforce issuer/audience.
- Rotate any potentially exposed tokens.
- Centralize JWT validation in a hardened service with auditing.

---

#### Issue #3 — Missing issuer/audience validation for Ed25519 tokens
**File:** `src/auth/jwtHandler.ts`  
**Severity:** High  
**Description:** Ed25519 verification only checks expiration and blindly throws “expired” on any error. Required `iss`, `aud`, and `sub` claims from `JWTHeaderModel` are ignored.  

```31:43:src/auth/jwtHandler.ts
export async function jwtVerifyEd25519(bearerToken) {
    try {
        let { payload } = await jose.jwtVerify<JwtHeaderCustom>(bearerToken, await jose.importSPKI(process.env.JWT_PUB_KEY, 'Ed25519'), {})
        let now = Date.now() / 1000
        if (payload.exp < now) {
            throw new Error("jwt token expired")
        }
        if (payload === null) throw new Error("invalid token")
        return payload
    } catch (e) {
        throw new Error("jwt token expired")
    }
}
```

**Impact:** Tokens from other issuers or tenants could be replayed successfully.

**✅ Recommendation:**
- Enforce `iss`, `aud`, `sub`, and `nbf` validation and reject null tokens explicitly.
- Differentiate error messages to aid monitoring.
- Follow `ref.md §5` guidance on strict authentication checks.

---

#### Issue #4 — Fully permissive CORS
**File:** `src/main.ts`  
**Severity:** High  
**Description:** `app.enableCors()` is invoked with default settings, permitting all origins and methods.  

```6:18:src/main.ts
const app = await NestFactory.create(AppModule);
app.enableCors();
app.useGlobalPipes(
  new ValidationPipe({
    whitelist: true,
    forbidNonWhitelisted: true,
    transform: true,
    transformOptions: {
      enableImplicitConversion: true,
    },
  }),
)
```

**Impact:** Any origin can issue authenticated requests, increasing CSRF/XSSI risk.

**✅ Recommendation:**
- Restrict CORS to trusted origins and methods.
- Disable credentials if not required or configure CSRF protection per `ref.md §5`.

---

#### Issue #5 — `.env` files can be committed
**File:** `.gitignore`  
**Severity:** High  
**Description:** `.env` is not ignored; only environment-specific variants are. Secrets can leak into VCS, violating `ref.md §5`.  

```39:44:.gitignore
.env.development
.env.development.local
.env.test.local
.env.production.local
.env.local
```

**✅ Recommendation:**
- Add `.env` and backup files to `.gitignore`.
- Provide `.env.example` for documentation (see Deployment issue #18).
- Audit past commits for exposed secrets.

---

#### Issue #6 — File upload lacks size limits & malware checks
**File:** `src/import/import.controller.ts`  
**Severity:** Medium  
**Description:** Uploaded files are streamed to disk with no size quota, antivirus scanning, or async cleanup. Attackers can exhaust disk or upload malicious payloads.  

```20:52:src/import/import.controller.ts
@UseInterceptors(
  FileInterceptor('file', {
    storage: diskStorage({
      destination: './uploads',
      filename: (req, file, callback) => {
        const ext = extname(file.originalname);
        callback(null, `${Date.now()}${ext}`);
      },
    }),
    fileFilter: (req, file, callback) => {
      const allowedTypes = ['.csv', '.xlsx', '.xls'];
      if (!allowedTypes.includes(extname(file.originalname).toLowerCase())) {
        return callback(new Error('File type not allowed'), false);
      }
      callback(null, true);
    },
  }),
)
```

**✅ Recommendation:**
- Enforce `limits` (file size, count) in Multer configuration.
- Scan and store files in isolated storage; avoid server-local paths.
- Ensure upload directory is excluded from images and properly secured.

---

#### Issue #7 — Environment name disclosure on `/ping`
**File:** `src/app.controller.ts`  
**Severity:** Low  
**Description:** The ping endpoint returns the `ENV` variable, leaking deployment metadata.  

```7:9:src/app.controller.ts
@Get("ping")
getHello(): any {
  return {ping:"pong",env:process.env.ENV};
}
```

**✅ Recommendation:**
- Return a generic 200 OK without environment data.
- Include health diagnostics via authenticated channels instead.

---

### ⚡ Performance Issues

#### Issue #8 — Import pipeline blocks event loop and inserts one row at a time
**File:** `src/import/import.service.ts`  
**Severity:** High  
**Description:** `XLSX.readFile` performs synchronous I/O and each row is inserted via individual `insertOne`, causing O(n) round-trips.  

```21:45:src/import/import.service.ts
const workbook = XLSX.readFile(filePath);
const data = XLSX.utils.sheet_to_json(workbook.Sheets[sheetName],{ raw: false,dateNF:'yyyy-mm-dd'});
let insertedCount = 0
for (let i=0;i<data.length;i++){
  const elem = data[i]
  const newAsset = { ... }
  const {acknowledged,insertedId} = await this.mongodb.assetCollection().insertOne(newAsset);
  if (acknowledged){
    insertedCount+=1
  }
}
```

**Impact:** Large files will lock the Node.js event loop and overwhelm MongoDB.

**✅ Recommendation:**
- Stream CSV/Excel parsing or offload to worker threads.
- Use `insertMany` with ordered batches.
- Add backpressure metrics per `ref.md §13`.

---

#### Issue #9 — Regex-heavy queries bypass indexes
**File:** `src/mongodb/mongodb.service.ts` (`MongoQueryBuilderService`)  
**Severity:** High  
**Description:** Dynamic filters wrap every string value in `RegExp`, preventing index usage and enabling expensive wildcard scans.  

```59:75:src/mongodb/mongodb.service.ts
if (Array.isArray(value)) {
  ...
  if (value.every(v => typeof v === 'string')) {
    query[key] = { $in: value.map(v => new RegExp(this.escapeRegex(v), 'i')) };
  }
} else if (typeof value === 'string') {
  query[key] = { $regex: new RegExp(this.escapeRegex(value), 'i') };
}
```

**Impact:** Query latency will grow with dataset size, breaking the <200 ms target in `ref.md §13`.

**✅ Recommendation:**
- Prefer prefix search or normalized fields with indexed exact matches.
- Offer opt-in “contains” searches with capped fields and limit usage.

---

#### Issue #10 — Chart bulk requests run sequentially
**File:** `src/chart/chart.controller.ts`  
**Severity:** Medium  
**Description:** The bulk calculation loops with `await` inside, forcing sequential aggregation even when queries are independent.  

```41:45:src/chart/chart.controller.ts
for(let i=0;i<body.list.length;i++){
  const list = await this.chartService.getChartData(this.mongodb.assetCollection(),{companyId,numericFields:body.list[i].sum,groupField:body.list[i].groupBy})
  responses.push({req:body.list[i].reqId,result:list})
}
```

**Impact:** Dashboard requests stall under load.

**✅ Recommendation:**
- Build an array of promises and `await Promise.all`.
- Add per-request limits to enforce `ref.md §13` performance targets.

---

#### Issue #11 — Export loads entire collection into memory
**File:** `src/import/export.controller.ts`  
**Severity:** Medium  
**Description:** The export endpoint loads all assets into RAM before streaming, which can crash the process for large tenants.  

```39:53:src/import/export.controller.ts
let items = await this.mongodb.assetCollection().find({companyId:req.jwtHeader.company_id}).toArray()
items.forEach((item) => {
  ...
  worksheet.addRow(item);
});
await workbook.xlsx.write(res);
```

**✅ Recommendation:**
- Stream Mongo results with cursors and use workbook streaming APIs.
- Enforce pagination or export-size limits.

---

### 🧩 Code Quality & Maintainability Issues

#### Issue #12 — Mongo connection race and missing error handling
**File:** `src/mongodb/mongodb.service.ts`  
**Severity:** High  
**Description:** The constructor calls `connectToDatabase()` without awaiting completion or catching errors. Requests may execute before `this.db` is defined.  

```6:18:src/mongodb/mongodb.service.ts
constructor() {
  this.connectToDatabase()
}
async connectToDatabase() {
  const client: mongoDB.MongoClient = new mongoDB.MongoClient(process.env.MONGODB_URL);
  await client.connect();
  this.db = client.db(process.env.ASSET_SERVICE_MONGO_DB_NAME);
}
```

**Impact:** First requests can throw `TypeError: cannot read properties of undefined`, hurting stability.

**✅ Recommendation:**
- Use Nest lifecycle hooks (`onModuleInit`) and await connection.
- Surface configuration errors clearly per `ref.md §7`.

---

#### Issue #13 — Timestamp units inconsistent (seconds vs milliseconds)
**File:** `src/import/import.service.ts`  
**Severity:** Medium  
**Description:** Imported rows use seconds when parsed from Excel, but fallback uses milliseconds (`Date.now()`), leading to inconsistent data.  

```29:38:src/import/import.service.ts
createdAt:elem["CreatedAt"]!=null ? new Date(elem["CreatedAt"]).getTime()/1000 : Date.now(),
updatedAt:elem["UpdatedAt"]!=null ? new Date(elem["UpdatedAt"]).getTime()/1000 : Date.now(),
```

**Impact:** Sorting and aggregations break because timestamps are not comparable.

**✅ Recommendation:**
- Normalize to milliseconds everywhere or use ISO strings.
- Add schema validation to enforce formats.

---

#### Issue #14 — Response model contracts are inconsistent
**Files:** `src/etc/etc.service.ts`, `src/etc/etc.models.ts`  
**Severity:** Medium  
**Description:** `CastResponse` returns `{data, error}` but controllers pass `HttpException` or plain objects, while `Error` interface requires `{message, code}`.  

```8:9:src/etc/etc.service.ts
CastResponse(data:any,error:any):ResponseModel{
    return {data,error}
}
```

```1:8:src/etc/etc.models.ts
export  interface ResponseModel{
    error:Error
    data:any
}
export interface Error{
    message:string
    code:string
}
```

**Impact:** Type mismatches make error handling brittle and violate the standardized API response format in `ref.md §4`.

**✅ Recommendation:**
- Define a concrete error shape and enforce it in controllers.
- Update DTOs and tests to guarantee consistent responses.

---

#### Issue #15 — Asset filter handler ignores async errors
**File:** `src/assets/assets.controller.ts`  
**Severity:** Medium  
**Description:** `Promise.all` is created but never awaited or returned. Exceptions become unhandled rejections.  

```24:39:src/assets/assets.controller.ts
const list =  this.mongodb.assetCollection<AssetDto>().find({...query,status:{$gt:0}},
  {limit:per_page,skip:((page-1)*per_page),
      projection:{_id:0},sort:{updatedAt:-1}})
      .toArray()
const total =  this.mongodb.assetCollection<AssetDto>().countDocuments({...query,status:{$gt:0}})
Promise.all([list,total]).then(([list,total])=>{
    return resp.status(200).send(this.etc.CastResponse({list,total},null))
}).catch(e=>{
    return resp.status(400).send(this.etc.CastResponse(null,{message:e.message}))
})
```

**Impact:** Nest cannot observe the promise lifecycle; errors may surface as warnings instead of responses.

**✅ Recommendation:**
- Return `await Promise.all(...)` or `return Promise.all(...);`.
- Prefer relying on Nest’s response pipeline rather than manual `res`.

---

#### Issue #16 — E2E test targets non-existent route
**File:** `test/app.e2e-spec.ts`  
**Severity:** Low  
**Description:** The test still expects `'/'` to return “Hello World!”, but the app only exposes `/ping`.  

```18:23:test/app.e2e-spec.ts
return request(app.getHttpServer())
  .get('/')
  .expect(200)
  .expect('Hello World!');
```

**Impact:** CI gives false positives/negatives, undermining regression coverage noted in `ref.md §3`.

**✅ Recommendation:**
- Update tests to reflect `/ping` and expected JSON.
- Expand coverage for critical controllers.

---

### 🚀 Deployment & Production Readiness

#### Issue #17 — Docker image is not production ready
**File:** `Dockerfile`  
**Severity:** High  
**Description:** Single-stage image runs `nest start` (TS compilation at runtime), installs global dev tooling, and runs as root—contrary to `ref.md §6`.  

```1:15:Dockerfile
FROM node:20.18.0-alpine 
WORKDIR /app
ENV PNPM_HOME="/pnpm"
ENV PATH="$PNPM_HOME:$PATH"
COPY . .
RUN npm install -g pnpm
RUN pnpm install
RUN pnpm add typescript -D -g
EXPOSE 9550
CMD [ "pnpm", "run", "start" ]
```

**Impact:** Larger attack surface, slower cold starts, and missing production build (`start:prod`).

**✅ Recommendation:**
- Adopt multi-stage build (`pnpm install --prod`, `pnpm build`) and run `node dist/main`.
- Drop global dev dependencies, use non-root user, and add healthcheck command.

---

#### Issue #18 — Missing environment template and deployment documentation
**File:** `README.md` (lack of content)  
**Severity:** Medium  
**Description:** There is no `.env.example` or documented required variables (`MONGODB_URL`, `JWT_PUB_KEY`, etc.), breaching `ref.md §8` and §7 guidelines.  

**Impact:** Teams risk misconfiguration (triggering Issue #1) and inconsistent deployments.

**✅ Recommendation:**
- Publish `.env.example` with comments.
- Extend README with setup, build, and promotion steps per environment flow in `ref.md §7`.

---

\
\
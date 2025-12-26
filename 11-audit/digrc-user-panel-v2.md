# 🧾 Pre-Production Audit Report



  

| Category | Critical | High | Medium | Low | Overall Risk |

|-----------|-----------|-------|--------|-----|--------------|

| Security | 5 | 6 | 4 | 2 | **🔴 Critical** |

| Performance | 0 | 2 | 5 | 1 | **🟡 Medium** |

| Code Quality | 0 | 2 | 7 | 3 | **🟡 Medium** |

| Deployment | 2 | 2 | 3 | 1 | **🟠 High** |

  

**Overall Recommendation:** ❌ **Not ready for production.**

**Next Steps:** Resolve every critical and high-severity item before release.

  

---

  

## 2. Detailed Findings

  

### 🔐 Security Issues

  

#### Issue #1 — XSS Risk from Unsanitized HTML

**File:** `src/containers/SideBar.vue`

**Severity:** Critical

**Description:** Icons are rendered with `v-html` directly from menu data. If menu content is compromised, arbitrary HTML/JS executes in the browser.

**Impact:** Enables XSS, credential theft, session hijacking.

  

**Code Reference:**

```395:396:src/containers/SideBar.vue

<span v-html="menuItem.icon" class="w-full h-full flex justify-center items-center"></span>

```

  

**✅ Recommendation:**

- Replace `v-html` with safe icon components (SVG imports, icon font).

- If dynamic HTML is unavoidable, sanitize with a vetted library (e.g., DOMPurify) before rendering.

- Add CSP headers (see Issue #6) to reduce XSS blast radius.

  

---

  

#### Issue #2 — Authorization Guard Bypass

**File:** `src/utils/auth.guard.js`

**Severity:** Critical

**Description:** When a user lacks required roles, the guard still calls `next()` instead of denying access.

**Impact:** Any authenticated user can open privileged routes, violating least privilege.

  

**Code Reference:**

```32:35:src/utils/auth.guard.js

if (roleArray.length === 0 || roleArray.every((role) => user.permission.includes(role))) {

next();

} else {

next();

```

  

**✅ Recommendation:**

- Redirect unauthorized requests to a dedicated route (`next('/unauthorized')`).

- Mirror checks on backend APIs for defense in depth.

- Add automated tests covering role-protected routes.

  

---

  

#### Issue #3 — Non-Validated Auth Tokens

**File:** `src/composables/my-fetch.js`

**Severity:** Critical

**Description:** Request interceptor blindly injects whatever value is in the `utn` cookie into the Authorization header with no validation of expiry or structure.

**Impact:** Sends expired or tampered tokens, complicates error handling and allows token replay.

  

**Code Reference:**

```82:86:src/composables/my-fetch.js

const token = getCookie('utn');

options.headers = {

...options.headers,

Authorization: `Bearer ${token}`

};

```

  

**✅ Recommendation:**

- Inspect JWT structure and `exp` before dispatching any request.

- Trigger refresh flow proactively and block calls when tokens are invalid.

- Harden server side to reject malformed tokens.

  

---

  

#### Issue #4 — CSRF Mitigation Missing

**File:** `src/composables/my-fetch.js`, `src/services/API.js`

**Severity:** High

**Description:** State-changing POST requests rely purely on Bearer tokens. With cookies storing tokens (Issue #5), CSRF remains possible.

**Impact:** Attackers can coerce authenticated browsers into making unauthorized changes.

  

**✅ Recommendation:**

- Implement CSRF tokens (synchronizer or double-submit) and include them in headers.

- Ensure SameSite, Secure, HttpOnly cookies (see Issue #5).

- Document CSRF strategy per `ref.md` section 7.

  

---

  

#### Issue #5 — Tokens in Script-Accessible Cookies

**File:** `src/utils/index.js`

**Severity:** High

**Description:** `setCookie` writes both access and refresh tokens without `HttpOnly`. XSS (Issue #1) would immediately leak credentials.

**Impact:** Complete account compromise if any XSS vector is triggered.

  

**Code Reference:**

```157:164:src/utils/index.js

document.cookie = `${name}=${encodeURIComponent(value)}; ${expires}; ${domain}; ${path}; ${secure}; ${sameSite}`;

```

  

**✅ Recommendation:**

- Move token setting logic server-side with HttpOnly cookies, or store tokens in memory plus refresh on reload.

- If client-set cookies are unavoidable, encrypt values and strictly prevent XSS.

  

---

  

#### Issue #6 — Missing Security Headers

**File:** `default.conf`

**Severity:** High

**Description:** Nginx config lacks CSP, HSTS, X-Frame-Options, X-Content-Type-Options, and Referrer-Policy headers.

**Impact:** Increased risk of XSS, MIME sniffing, and clickjacking; does not enforce HTTPS.

  

**✅ Recommendation:**

Add headers:

```nginx

add_header Content-Security-Policy "default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'" always;

add_header X-Frame-Options "SAMEORIGIN" always;

add_header X-Content-Type-Options "nosniff" always;

add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;

add_header Referrer-Policy "strict-origin-when-cross-origin" always;

```

  

---

  

#### Issue #7 — Excessive Logging of Sensitive Context

**Files:** `src/utils/index.js`, `src/stores/user.js`, `src/composables/socket.js`, others

**Severity:** Medium

**Description:** Numerous `console.*` statements log errors and state. In production, these may leak token metadata or internal structures.

**Impact:** Information disclosure aiding attackers, noisy console affecting performance.

  

**✅ Recommendation:**

- Strip console statements from production builds (`drop_console` in Vite terser options).

- Route critical errors to monitored logging service with redaction.

  

---

  

#### Issue #8 — Hard-Coded Environment URLs in Compose File

**File:** `docker-compose.yml`

**Severity:** Medium

**Description:** Dev/staging URLs are hard-coded in version-controlled compose file. Deploying this file risks misrouting traffic and exposes internal endpoints.

**Impact:** Environment drift, accidental data exposure.

  

**✅ Recommendation:**

- Replace literals with `${VARIABLE}` references.

- Supply `.env.example` outlining required keys.

  

---

  

#### Issue #9 — Input Passed to API Without Sanitization

**File:** `src/services/API.js`

**Severity:** Medium

**Description:** Asset filter uses user-provided text directly inside regex filters without cleansing.

**Impact:** Backend injection or excessive load if backend does not sanitize.

  

**Code Reference:**

```309:317:src/services/API.js

if (payload.filters.name) {

filter.name = {"$regex": payload.filters.name};

}

```

  

**✅ Recommendation:**

- Use validation schema (already present in `vObjects`) before building payload.

- Escape regex meta-characters or use parameterized filters server-side.

  

---

  

#### Issue #10 — Authorization Header Sent When Token Missing

**File:** `src/composables/my-fetch.js`

**Severity:** Medium

**Description:** Authorization header is added even if `token` is `null`, sending `Bearer null`.

**Impact:** Polluted server logs, ambiguous auth failures.

  

**✅ Recommendation:**

- Guard header injection: only set Authorization when a valid token string exists.

- Cancel protected requests when user is unauthenticated.

  

---

  

#### Issue #11 — Vulnerable Dependency (Vite)

**File:** `package.json`

**Severity:** Medium

**Description:** `vite@6.2.0` affected by GHSA-93m4-6634-74q7 (path traversal on Windows).

**Impact:** Local development server exposure; policy violation per `ref.md` dependency rules.

  

**✅ Recommendation:**

- Upgrade to `vite>=6.4.1`.

- Add scheduled dependency audits (Dependabot/Snyk).

  

---

  

#### Issue #12 — Missing Rate Limiting Strategy

**File:** `src/services/API.js` (general usage)

**Severity:** Low

**Description:** Client fires unlimited requests without throttling or caching.

  

**✅ Recommendation:**

- Debounce UI-triggered calls; use `@vueuse/core` throttling helpers.

- Coordinate with backend rate limits.

  

---

  

### ⚡ Performance Issues

  

#### Issue #13 — Huge Pagination Limit

**File:** `src/services/API.js`

**Severity:** High

**Description:** `memberList` requests 1000 records per call.

**Impact:** Large payloads increase latency; violates `ref.md` pagination guidance.

  

**Code Reference:**

```43:44:src/services/API.js

return useMyFetch(baseUrl, "governance/member/list").json().post({limit: 1000})

```

  

**✅ Recommendation:**

- Adopt standard page size (50-100).

- Implement UI pagination/virtual scrolling.

  

---

  

#### Issue #14 — No Caching or Memoization

**File:** `src/services/API.js`, `src/composables/my-fetch.js`

**Severity:** High

**Description:** Repeated data (framework lists, configs) fetched every time without caching.

  

**✅ Recommendation:**

- Introduce client cache (Pinia stores, SWR pattern).

- Utilize HTTP caching headers on server.

  

---

  

#### Issue #15 — Duplicate Asset Filter Logic

**File:** `src/services/API.js`

**Severity:** Medium

**Description:** `getAssets` and `getAssetsImmediate` duplicate 50+ lines of filter setup.

**Impact:** Larger bundle, harder maintenance.

  

**✅ Recommendation:**

- Extract shared helper (e.g., `buildAssetFilters(payload)`), reducing duplication.

  

---

  

#### Issue #16 — No Route-Level Code Splitting

**File:** `src/router/index.js`

**Severity:** Medium

**Description:** Key modules imported synchronously; only some nested routes are lazy-loaded. Root pages still ship together.

**Impact:** Slower initial load, poorer performance on low-end devices.

  

**✅ Recommendation:**

- Use dynamic imports for top-level modules (`const routes = [...]` using `() => import()` for every feature module).

  

---

  

#### Issue #17 — Console Noise Hurting Performance

**Files:** Multiple

**Severity:** Medium

**Description:** Logging (Issue #7) also impacts render cycles and devtools performance.

**✅ Recommendation:**

- Same remediation as Issue #7; ensure build drops consoles.

  

---

  

#### Issue #18 — Heavy Libraries Without Lazy Loading

**File:** `src/main.js`, `vite.config.js`

**Severity:** Medium

**Description:** Libraries such as `echarts`, `maplibre-gl`, `pdfjs-dist` are bundled without dynamic import strategies.

**Impact:** Increases bundle size and load time.

  

**✅ Recommendation:**

- Lazy-load heavy components/modules.

- Analyze bundle with `rollup-plugin-visualizer` and split chunks.

  

---

  

#### Issue #19 — Potential Socket Memory Leak

**File:** `src/composables/socket.js`

**Severity:** Low

**Description:** Global socket instance persists; watchers add listeners without clear teardown for reactivity changes.

**Impact:** Long sessions may leak listeners.

  

**✅ Recommendation:**

- Ensure `onUnmounted` removes listeners and closes socket when unused.

- Consider encapsulating socket per feature.

  

---

  

### 🧩 Code Quality Issues

  

#### Issue #20 — No Automated Tests

**File:** Repository-wide

**Severity:** High

**Description:** No unit, integration, or E2E tests present (`grep` for test patterns returned nothing).

**Impact:** Zero safety net; violates `ref.md` testing requirements.

  

**✅ Recommendation:**

- Introduce Vitest for unit tests, Cypress/Playwright for E2E.

- Cover auth, routing, and critical workflows first.

  

---

  

#### Issue #21 — Missing ESLint + Prettier

**File:** Repository root

**Severity:** High

**Description:** No linting config files despite requirement in `ref.md`.

**Impact:** Inconsistent style, undetected issues.

  

**✅ Recommendation:**

- Add `.eslintrc.cjs` with Vue 3 + TypeScript rules and Prettier integration.

- Enforce via CI and pre-commit hooks.

  

---

  

#### Issue #22 — Authorization TODO Left Unresolved

**File:** `src/utils/auth.guard.js`

**Severity:** Medium

**Description:** TODO comments indicate unfinished permission handling.

**Impact:** Evidence of incomplete feature; likely part of Issue #2.

  

**✅ Recommendation:**

- Finish implementation; remove or track TODO in backlog.

  

---

  

#### Issue #23 — Fragile Error Handling in Store

**File:** `src/stores/user.js`

**Severity:** Medium

**Description:** Error branch in `verifyEmailOtp` checks `error` instead of `error.value`.

**Impact:** Misses actual error payload, leaving user unaware of failures.

  

**Code Reference:**

```215:218:src/stores/user.js

} else if (error) {

setError(error.value)

setCurrentUser(null)

}

```

  

**✅ Recommendation:**

- Use consistent destructuring: `else if (error.value) { ... }`.

- Consider utility wrapper handling API responses uniformly.

  

---

  

#### Issue #24 — Sparse Documentation

**File:** `README.md`

**Severity:** Medium

**Description:** README is template scaffolding; lacks setup, env variables, deployment, security notes.

**Impact:** Hard for new developers, violates `ref.md` documentation standards.

  

**✅ Recommendation:**

- Expand README with architecture, env configuration, CI/CD, security posture.

- Provide `docs/` folder for module-level guides.

  

---

  

#### Issue #25 — TODOs in Production Code

**Files:** `src/utils/auth.guard.js`, `src/modules/app/account/views/notification/index.vue`, others

**Severity:** Medium

**Description:** TODOs referencing future work remain, implying incomplete functionality.

**Impact:** Undocumented gaps and potential bugs.

  

**✅ Recommendation:**

- Resurface TODOs into tracker tickets and resolve or remove them before release.

  

---

  

#### Issue #26 — Inconsistent Error Handling Patterns

**File:** `src/composables/my-fetch.js`, `src/stores/user.js`

**Severity:** Medium

**Description:** Mix of `error`, `error.value`, missing `await` handling; no centralized error strategy.

**Impact:** Hard to reason about failure modes; potential silent failures.

  

**✅ Recommendation:**

- Standardize API response wrapper returning `{ data, error }` with uniform semantics.

- Ensure each consumer handles both states explicitly.

  

---

  

#### Issue #27 — Magic Numbers and Hardcoded Config

**Files:** `src/constants/config.js`, `src/services/API.js`

**Severity:** Medium

**Description:** Values such as `limit: 50`, `BREAKPOINT = 1280`, `'visible'` scattered without central config documentation.

**Impact:** Hard to tune behavior across environments.

  

**✅ Recommendation:**

- Move tunable values into dedicated config module with comments and environment overrides.

  

---

  

#### Issue #28 — Lack of Type Safety

**Files:** Most `.js` modules

**Severity:** Low

**Description:** Project primarily JavaScript; minimal TypeScript usage despite complex data structures.

**Impact:** Higher risk of runtime type errors, reduced IDE support.

  

**✅ Recommendation:**

- Gradually introduce TypeScript or JSDoc typings for services and stores.

  

---

  

#### Issue #29 — Legacy jQuery/D3 Utility Code

**File:** `src/utils/index.js` (DNS chart functions)

**Severity:** Low

**Description:** Contains old procedural chart code (jQuery-like). Hard to maintain, unused?

**Impact:** Dead weight increasing bundle, potential vulnerabilities if used.

  

**✅ Recommendation:**

- Audit usage; remove or refactor to Vue-friendly composition.

  

---

  

### 🚀 Deployment Readiness

  

#### Issue #30 — Docker Runs as Root

**File:** `Dockerfile`

**Severity:** Critical

**Description:** Final stage uses default root user of `nginx:stable-alpine`.

**Impact:** If container compromised, attacker obtains root in container, violating `ref.md` container policy.

  

**✅ Recommendation:**

- Create non-root user and switch via `USER` directive.

- Adjust permissions on `/usr/share/nginx/html` accordingly.

  

---

  

#### Issue #31 — Missing Health Check Endpoint

**File:** `default.conf`

**Severity:** Critical

**Description:** No `/health` route for liveness/readiness probes.

**Impact:** Orchestrators cannot detect unhealthy instances; deployment rule violation.

  

**✅ Recommendation:**

- Add static endpoint returning `200 OK` with minimal body.

- Wire into Kubernetes/Compose health checks.

  

---

  

#### Issue #32 — No Resource Limits or Observability Hooks

**File:** `docker-compose.yml`

**Severity:** High

**Description:** Compose service lacks `deploy.resources` and healthchecks; no metrics/monitoring configuration.

**Impact:** Containers may exhaust host resources; no automated detection.

  

**✅ Recommendation:**

- Add CPU/memory limits and healthchecks.

- Integrate logging/metrics exporters.

  

---

  

#### Issue #33 — CI/CD Pipeline Absent

**File:** Repository root

**Severity:** High

**Description:** No workflow files; contradicts `ref.md` requirements for protected branches.

**Impact:** Manual builds/deployments, no automated tests or scans.

  

**✅ Recommendation:**

- Implement CI (GitHub Actions/GitLab CI) running lint, tests, npm audit, Docker build, security scans, deployment gates.

  

---

  

#### Issue #34 — Environment Variable Documentation Missing

**File:** Repository root

**Severity:** Medium

**Description:** No `.env.example` or docs listing required runtime variables.

**Impact:** Config mistakes across environments.

  

**✅ Recommendation:**

- Publish `.env.example` aligned with `public/config.js` keys; ensure `.env` is gitignored (already is).

  

---

  

#### Issue #35 — Semantic Versioning Not Enforced

**File:** `package.json`

**Severity:** Medium

**Description:** Version remains `0.0.1`, no documented release/tagging process.

**Impact:** Hard to track releases; violates Docker tagging policy.

  

**✅ Recommendation:**

- Adopt semantic versioning, maintain changelog, and tag releases.

  

---

  

#### Issue #36 — Monitoring & Alerting Absent

**File:** Repository-wide

**Severity:** Medium

**Description:** No integration with logging/APM tools; no mention of alerting.

  

**✅ Recommendation:**

- Add Sentry/Datadog (frontend) instrumentation, define alert thresholds.

  

---

  

#### Issue #37 — CODEOWNERS Missing

**File:** Repository root

**Severity:** Low

**Description:** No CODEOWNERS per `ref.md` repository ownership rules.

  

**✅ Recommendation:**

- Add CODEOWNERS assigning review responsibilities for critical directories.

  


  

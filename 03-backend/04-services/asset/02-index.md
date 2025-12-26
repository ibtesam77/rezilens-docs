# Asset Manager System Documentation

## Overview

The Asset Manager is a NestJS-based system designed for managing assets in various industries. Assets can be tangible or intangible and are highly dynamic, encompassing side domains such as location tracking, custom specifications, and integration with risk management. The system leverages MongoDB for flexible data storage, enabling geospatial indexing, dynamic fields via key-value pairs, and aggregation for charting and reporting.

This system is a key component within a larger Governance, Risk, and Compliance (GRC) domain. In GRC, assets directly influence risk invocation and issue management, as they represent critical elements that can be affected by or contribute to risks. The Asset Manager facilitates asset tracking, importation, charting, and administration, ensuring scalability and integration with broader GRC workflows.

The repository is structured with modular components:
- **Auth**: Handles JWT authentication and middleware.
- **Admin**: Manages high-level configurations and manual asset addition.
- **Assets**: Core component for asset management, including dynamic fields and geospatial data.
- **Chart**: Generates charts and summaries using aggregation builders.
- **Env**: Loads and manages environment variables.
- **Etc**: Provides common utilities, such as response models.
- **Import**: Supports importing assets via Excel.
- **DB**: Handles MongoDB connections.

The system uses a modular NestJS architecture, with the root `AppModule` importing all necessary modules and providing services like `AuthHeaderService` and `DataService`.

## System Architecture

The Asset Manager is built as a NestJS application with MongoDB as the backend database. It emphasizes dynamism:
- **Dynamic Fields**: Assets include custom specifications (via `Spec` array) to accommodate industry-specific attributes without rigid schemas.
- **Geospatial Support**: Locations are stored with GeoJSON-compatible points, enabling MongoDB geospatial queries and indexing.
- **Integration**: Assets can be imported via Excel, added manually via Admin, or pushed through APIs. Charts are generated dynamically based on aggregation pipelines.
- **Authentication**: JWT-based, with role-based access control (RBAC) for admin and API roles.
- **GRC Relevance**: Assets are central to risk assessment; each asset's properties (e.g., location, status, CVEs) can trigger risk evaluations in the larger GRC system.

The root module (`AppModule`) ties everything together:

```typescript
@Module({
  imports: [
    EnvModule.forRoot(),
    MongodbModule,
    EtcModule,
    AdminModule,
    AssetsModule,
    ImportModule,
    ChartModule,
  ],
  controllers: [AppController],
  providers: [AuthHeaderService, DataService],
})
export class AppModule {}
```

## Components and Models

Below is a detailed breakdown of each component, including their models and functionality.

### Auth Component

The Auth component manages JWT handling, middleware, and user information. It ensures secure access with role-based permissions.

#### Models

- **JWTHeaderModel**: Represents the decoded JWT payload with user and company details.
  ```typescript
  export interface JWTHeaderModel {
    id: string;
    uid: number;
    iat: number;
    exp: number;
    type: string;
    iss: string;
    aud: string;
    sub: string;
    company_id: number;
    company_title: string;
    identity: string;
    email: string;
    name: string;
    first_name: string;
    last_name: string;
    avatar: string;
    roles: string[];
  }
  ```

- **Information**: User profile details.
  ```typescript
  export interface Information {
    avatar_params: any;
    first_name: string;
    last_name: string;
    name: string;
    avatar: any;
  }
  ```

- **RolesFull**: Structure for admin and API roles.
  ```typescript
  export interface RolesFull {
    admin: Admin[];
    api: Api[];
  }

  export interface Admin {
    role: string;
    title: string;
    section: string;
  }

  export interface Api {
    role: string;
    title: string;
    section: string;
  }
  ```

- **TokenPayload**: Basic token expiration info.
  ```typescript
  export interface TokenPayload {
    iat: number;
    exp: number;
  }
  ```

#### Functionality
- Generates and validates JWTs.
- Middleware intercepts requests to enforce authentication.
- Roles (e.g., admin for configuration, API for integrations) control access to components like Assets and Admin.

### Admin Component

The Admin component handles high-level configurations and manual asset addition. It is useful for scenarios where assets are not imported via bulk methods.

#### Functionality
- Defines system configs at a higher level.
- Allows manual entry of assets, complementing API pushes and Excel imports.
- Integrates with Auth for role-restricted access (e.g., admin roles).

No specific models provided beyond integration with core Asset models.

### Assets Component

The core of the system, managing asset records with dynamic and geospatial features.

#### Models

- **Asset**: Main asset interface.
  ```typescript
  export interface Asset {
    _id: ObjectId;
    companyId: number;
    uuid: string;
    name: string;
    category: string[];
    location: Location;
    tags: string[];
    spec: Spec[];
    createdAt: number;
    updatedAt: number;
    status: number;
    by: any;
    cvesInfo?: any[];
  }
  ```

- **Location**: Geospatial location data.
  ```typescript
  export interface Location {
    point: PointCoordinate;
  }

  export interface PointCoordinate {
    type: string;  // e.g., 'Point'
    coordinates: number[];  // [longitude, latitude]
  }
  ```

- **Spec**: Custom key-value pairs for dynamic fields.
  ```typescript
  export interface Spec {
    key: string;
    value?: any;
    type: string;
  }
  ```

#### Functionality
- Stores assets in MongoDB with geospatial indexing for location-based queries (e.g., proximity searches).
- Supports dynamic custom fields via `Spec` array, allowing adaptation to different industries (e.g., hardware specs for IT assets, compliance details for financial assets).
- Integrates with Chart for location-based aggregations.
- Assets link to GRC by tracking CVEs (vulnerabilities) and status, which can invoke risks/issues.
- Creation/updates via API, imports, or manual admin entry.

### Chart Component

Handles chart generation and summary reports using MongoDB aggregations.

#### Models

- **ChartRequest**: Input for chart queries.
  ```typescript
  export interface ChartRequest {
    reqId: string;
    groupBy: string;
    sum: string[];
  }
  ```

#### Functionality
- Builds dynamic aggregation pipelines based on `ChartRequest`.
- Supports grouping (e.g., by category, location), summing fields, and bulk queries.
- Integrates with Assets for data sourcing, enabling reports on asset distributions, risks by location, etc.
- Outputs charts for visualization in GRC dashboards.

### Env Component

Manages environment variable loading.

#### Module Definition
```typescript
@Module({
  imports: [
    ConfigModule.forRoot({
      expandVariables: true;
      envFilePath: [`.env${process.env.NODE_ENV ? '.' + process.env.NODE_ENV : ""}`],
      isGlobal: true,
    }),
  ],
})
export class EnvModule {
  static forRoot(): DynamicModule {
    return {
      global: true,
      module: EnvModule,
      providers: [EnvService],
      exports: [EnvService],
    };
  }
}
```

#### Functionality
- Loads `.env` files based on `NODE_ENV`.
- Provides `EnvService` globally for accessing variables (e.g., DB connections, JWT secrets).

### Etc Component

Provides common utilities.

#### Models

- **ResponseModel**: Standard API response structure.
  ```typescript
  export interface ResponseModel {
    error: Error;
    data: any;
  }

  export interface Error {
    message: string;
    code: string;
  }
  ```

#### Functionality
- Defines reusable response formats for API endpoints across components.

### Import Component

Supports asset importation via Excel.

#### Functionality
- Defines Excel worksheet columns for import:
  ```typescript
  worksheet.columns = [
    { header: 'UUID', key: 'uuid', width: 24 },
    { header: 'Name', key: 'name', width: 24 },
    { header: 'Category', key: 'category', width: 30 },
    { header: 'Tags', key: 'tags', width: 30 },
    { header: 'Location', key: 'location', width: 30 },
    { header: 'UpdatedAt', key: 'updatedAt', width: 30 },
  ];
  ```
- Maps Excel data to Asset models and inserts into MongoDB.
- Handles bulk imports for efficiency in GRC asset onboarding.

### DB Component

Handles MongoDB connections (via `MongodbModule`).

#### Functionality
- Manages connections, schemas, and queries.
- Supports geospatial indexing on `Location`.
- Used by Assets and Chart for data operations.

## How It Works

1. **Authentication**: Users authenticate via JWT, populating headers with user info and roles.
2. **Asset Management**: Assets are created/updated via Import (Excel), Admin (manual), or API. Dynamic `Spec` allows custom fields; locations enable geo-queries.
3. **Charting**: Send `ChartRequest` to aggregate data (e.g., group by category, sum statuses), generating reports/charts.
4. **GRC Integration**: Assets feed into risk models; e.g., a vulnerable asset (via `cvesInfo`) triggers GRC alerts.
5. **Environment & Utils**: Env loads configs; Etc standardizes responses; DB handles persistence.

For setup: Clone repo, install dependencies, configure `.env`, run with NestJS CLI.


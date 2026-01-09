# Technical Architecture - Open Referral UK API

## Table of Contents
- [Overview](#overview)
- [Technology Stack](#technology-stack)
- [System Architecture](#system-architecture)
- [Core Components](#core-components)
- [Data Flow](#data-flow)
- [API Endpoints](#api-endpoints)
- [Validation Process](#validation-process)
- [Data Persistence](#data-persistence)
- [External Integrations](#external-integrations)
- [Configuration & Settings](#configuration--settings)
- [Background Services](#background-services)
- [Security Considerations](#security-considerations)
- [Deployment Architecture](#deployment-architecture)
- [Development Setup](#development-setup)
- [Testing Strategy](#testing-strategy)
- [Performance & Caching](#performance--caching)
- [Monitoring & Observability](#monitoring--observability)
- [Extension Points](#extension-points)

---

## Overview

The Open Referral UK (ORUK) API is a .NET-based validation service designed to verify that service directory APIs conform to the Human Services Data Specification UK (HSDS-UK) standard. The system validates both individual service endpoints and bulk dashboard services against JSON schemas, ensuring compliance with Open Referral UK standards.

### Purpose
- Validate service directory APIs against HSDS-UK specifications (versions 1.0, 3.0, 3.1)
- Provide detailed validation reports with schema compliance issues
- Support batch validation of multiple registered services
- Enable periodic automated validation through background workers
- Offer a public API for third-party validation requests

### Key Features
- **Multi-version Support**: Validates against HSDS-UK v1.0, v3.0, and v3.1
- **Flexible Validation**: Single service or bulk dashboard validation
- **Pagination Testing**: Comprehensive validation of paginated endpoints
- **Test Profiles**: Configurable test suites for different validation scenarios
- **Caching**: In-memory caching for improved performance
- **Background Processing**: Periodic validation scheduler
- **Detailed Reporting**: Issue-level error messages with line numbers and paths

---

## Technology Stack

### Runtime & Framework
- **.NET 9.0**: Core runtime and framework
- **ASP.NET Core**: Web API framework
- **C# 11+**: Programming language with nullable reference types

### Core Libraries
```xml
MongoDB.Driver (3.0.0)           - MongoDB data access
Newtonsoft.Json.Schema (4.0.1)   - JSON Schema validation
FluentResults (3.16.0)            - Result pattern implementation
Swashbuckle.AspNetCore (6.4.0)   - OpenAPI/Swagger documentation
```

### Health & Monitoring
```xml
AspNetCore.HealthChecks.MongoDb (9.0.0)
AspNetCore.HealthChecks.UI.Client (9.0.0)
```

### GitHub Integration
```xml
Octokit (14.0.0)                 - GitHub API client
GitHubJwt (0.0.6)                - GitHub JWT authentication
```

### Additional Dependencies
```xml
JsonSchema.Net (7.2.1)           - Additional JSON schema support
System.IdentityModel.Tokens.Jwt (8.3.1) - JWT handling
```

### Infrastructure
- **MongoDB**: NoSQL database for service metadata storage
- **Docker**: Containerization (multi-stage builds)
- **Heroku**: Cloud deployment platform
- **GitHub**: Version control and CI/CD integration

---

## System Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         Client Layer                             │
│  ┌────────────────┐  ┌────────────────┐  ┌──────────────────┐  │
│  │  Web Browsers  │  │  API Clients   │  │  Swagger UI      │  │
│  └────────────────┘  └────────────────┘  └──────────────────┘  │
└────────────────────────────┬────────────────────────────────────┘
                             │ HTTP/HTTPS
┌────────────────────────────▼────────────────────────────────────┐
│                   ASP.NET Core Web API                           │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │               Controllers Layer                           │  │
│  │  ┌────────────────────┐  ┌─────────────────────────┐     │  │
│  │  │ ValidateController │  │ DashboardController     │     │  │
│  │  │ /api/validate      │  │ /api/dashboard/validate │     │  │
│  │  └────────────────────┘  └─────────────────────────┘     │  │
│  └──────────────────────────────────────────────────────────┘  │
│                             ▼                                    │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │               Services Layer (Business Logic)             │  │
│  │  ┌────────────────┐  ┌─────────────────┐  ┌───────────┐ │  │
│  │  │ValidatorService│  │DashboardService │  │RequestServ│ │  │
│  │  └────────────────┘  └─────────────────┘  └───────────┘ │  │
│  │  ┌────────────────┐  ┌─────────────────┐  ┌───────────┐ │  │
│  │  │TestProfileServ │  │PaginationTestSrv│  │PeriodicVal│ │  │
│  │  └────────────────┘  └─────────────────┘  └───────────┘ │  │
│  └──────────────────────────────────────────────────────────┘  │
│                             ▼                                    │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │               Repository Layer                            │  │
│  │  ┌────────────────────────────────────────────────────┐  │  │
│  │  │  DataRepository (MongoDB Driver)                   │  │  │
│  │  └────────────────────────────────────────────────────┘  │  │
│  └──────────────────────────────────────────────────────────┘  │
│                             ▼                                    │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │          Static Resources (File System)                  │  │
│  │  ┌─────────────────┐  ┌──────────────────────────────┐  │  │
│  │  │ JSON Schemas    │  │ Test Profiles                │  │  │
│  │  │ V1.0-UK/        │  │ HSDS-UK-1.0.json            │  │  │
│  │  │ V3.0-UK/        │  │ HSDS-UK-3.0.json            │  │  │
│  │  │ V3.1-UK/        │  │ test-profile-schema.json    │  │  │
│  │  └─────────────────┘  └──────────────────────────────┘  │  │
│  └──────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                             │
         ┌───────────────────┴───────────────────┐
         ▼                                       ▼
┌──────────────────┐                   ┌──────────────────────┐
│   MongoDB Atlas  │                   │  External Service    │
│                  │                   │  Directory APIs      │
│  Collections:    │                   │  (Being Validated)   │
│  - services      │                   │                      │
│  - columns       │                   │  - HSDS-UK v1.0      │
│  - views         │                   │  - HSDS-UK v3.0      │
└──────────────────┘                   │  - HSDS-UK v3.1      │
                                       └──────────────────────┘
```

### Project Structure

```
OpenReferralApi/
├── OpenReferralApi/              # Main API project
│   ├── Controllers/              # HTTP endpoints
│   ├── Services/                 # Business logic
│   │   └── Interfaces/          # Service contracts
│   ├── Repositories/            # Data access
│   │   └── Interfaces/          # Repository contracts
│   ├── Models/                  # Domain models & DTOs
│   │   ├── Responses/          # Response DTOs
│   │   └── Settings/           # Configuration models
│   ├── Schemas/                 # JSON Schema files
│   │   ├── V1.0-UK/
│   │   ├── V3.0-UK/
│   │   └── V3.1-UK/
│   ├── TestProfiles/            # Test suite definitions
│   ├── Constants/               # Constant values
│   └── Program.cs               # App startup & DI config
├── OpenReferralApi.Core/        # Shared core library
│   ├── Models/                  # Shared domain models
│   └── Services/                # Shared services
├── OpenReferralApi.Tests/       # Unit & integration tests
│   ├── Mocks/                   # Test data
│   └── TestData/                # Mock responses
└── Docs/                        # Documentation
```

---

## Core Components

### 1. Controllers Layer

#### ValidateController
**Path**: `/api/validate`  
**Responsibility**: Handles single service validation requests

```csharp
[HttpPost]
public async Task<IResult> ValidateService(
    [FromQuery] string serviceUrl, 
    [FromQuery] string? profile)
```

**Functionality**:
- Accepts service URL and optional profile parameter
- Delegates to `IValidatorService`
- Returns validation results or error responses
- Handles exceptions with detailed error messages

#### DashboardController
**Path**: `/api/dashboard`  
**Responsibility**: Manages bulk validation operations

```csharp
[HttpGet]
[Route("validate")]
public async Task<IActionResult> ValidateDashboardServices()
```

**Functionality**:
- Validates all active services from database
- Returns aggregated validation results
- Updates service status in MongoDB

### 2. Services Layer

#### ValidatorService
**Lifetime**: Scoped  
**Core Responsibility**: Schema validation and test execution

**Key Methods**:
- `ValidateService(serviceUrl, profile)`: Main validation orchestrator
- `ValidateResponseSchema(response, schema)`: JSON Schema validation
- `FetchIds(url, schemaVersion)`: Random ID sampling for testing
- `TestTestGroup(serviceUrl, testSchema, testGroup)`: Test group execution
- `ValidateTestCase(testCase, serviceUrl, schemaVersion)`: Individual test validation

**Process Flow**:
1. Determine test profile (version detection)
2. Load appropriate test profile from file
3. Execute all test groups in parallel
4. For each test case:
   - Fetch API response
   - Validate against JSON schema
   - Run pagination tests if applicable
   - Collect validation issues
5. Aggregate results into `ValidationResponse`

**Dependencies**:
- `IRequestService`: HTTP communication
- `ITestProfileService`: Profile selection
- `IPaginationTestingService`: Pagination validation

#### DashboardService
**Lifetime**: Scoped  
**Core Responsibility**: Bulk validation coordination

**Key Methods**:
- `ValidateDashboardServices()`: Validates all active services
- `ValidateOneService(service)`: Individual service validation
- `IsServiceAvailable(serviceUrl)`: Health check

**Process Flow**:
1. Retrieve all active services from `DataRepository`
2. Validate services in parallel using `Task.WhenAll`
3. For each service:
   - Check service availability
   - Run full validation suite
   - Update test status in database
4. Return aggregated results with timing metrics

#### RequestService
**Lifetime**: Scoped  
**Core Responsibility**: HTTP client wrapper with caching

**Features**:
- 30-second timeout on requests
- 20-second in-memory cache with absolute expiration
- Custom User-Agent header (`oruk`)
- Comprehensive error handling (timeout, JSON parsing, network errors)
- Result pattern for error propagation

**Key Method**:
```csharp
Task<Result<JsonNode>> GetApiResponse(string url)
```

#### TestProfileService
**Lifetime**: Scoped  
**Core Responsibility**: Test profile management

**Key Methods**:
- `SelectTestSchema(serviceUrl, profile)`: Version detection and schema selection
- `ReadTestProfileFromFile(testSchema)`: Load test profile JSON

**Schema Selection Logic**:
1. If profile parameter provided → use specified profile
2. Fetch root endpoint (`/`) and read `version` field
3. Map version to test schema (1.0, 3.0, or default to 3.0)
4. Return schema identifier and reason

#### PaginationTestingService
**Lifetime**: Scoped  
**Core Responsibility**: Pagination validation

**Validation Checks**:
- First page validation
- Last page validation
- Content consistency across pages
- Metadata correctness (page numbers, sizes)
- Navigation link validation

#### PeriodicValidationService
**Lifetime**: Singleton + Hosted Service  
**Core Responsibility**: Background validation scheduler

**Configuration**:
```json
{
  "Validator": {
    "dashboardTestingEnabled": false,
    "dashboardTestingPeriod": 72  // hours
  }
}
```

**Functionality**:
- Runs on configurable schedule (default 72 hours)
- Executes `DashboardService.ValidateDashboardServices()`
- Can be enabled/disabled via configuration
- Registered as both singleton and hosted service for DI

### 3. Repository Layer

#### DataRepository
**Lifetime**: Singleton  
**Core Responsibility**: MongoDB data access

**Collections**:
- `services`: Service directory registrations
- `columns`: Field/column definitions
- `views`: View configurations

**Key Methods**:
```csharp
Task<Result<List<ServiceData>>> GetServices()
Task<Result<ServiceData>> GetServiceById(string id)
Task<Result<List<Field>>> GetColumns()
Task<Result<List<View>>> GetViews()
Task<Result> UpdateServiceTestStatus(string id, Success apiStatus, Success testStatus)
```

**Connection Management**:
- Uses `IOptions<DatabaseSettings>` for configuration
- MongoDB.Driver 3.0 for native async operations
- Singleton lifetime for connection pooling

---

## Data Flow

### Single Service Validation Flow

```
┌──────────┐
│  Client  │
└────┬─────┘
     │ POST /api/validate?serviceUrl=...&profile=...
     ▼
┌────────────────────┐
│ValidateController │
└────────┬───────────┘
         │ ValidateService(url, profile)
         ▼
┌────────────────────┐
│ ValidatorService   │──────────────┐
└────────┬───────────┘              │
         │                          │
         │ 1. SelectTestSchema      │
         ▼                          │
┌────────────────────┐              │
│TestProfileService  │              │
└────────┬───────────┘              │
         │ Fetch '/' endpoint       │
         │ Read version field       │
         │ Return HSDS-UK-X.0       │
         ▼                          │
┌────────────────────┐              │
│  RequestService    │◄─────────────┤
└────────┬───────────┘              │
         │ HTTP GET                 │
         ▼                          │
┌────────────────────┐              │
│  Service API       │              │
│  (External)        │              │
└────────┬───────────┘              │
         │ JSON Response            │
         ▼                          │
┌────────────────────┐              │
│  RequestService    │──────────────┤
│  (Cache 20s)       │              │
└────────┬───────────┘              │
         │ Return JsonNode          │
         ▼                          │
┌────────────────────┐              │
│ ValidatorService   │◄─────────────┘
└────────┬───────────┘
         │ 2. Load Test Profile (TestProfiles/HSDS-UK-X.0.json)
         │ 3. Execute Test Groups in Parallel
         │ 4. For each test case:
         │    ├─ Fetch endpoint response
         │    ├─ Load JSON Schema (Schemas/V3.0-UK/...)
         │    ├─ Validate with Newtonsoft.Json.Schema
         │    └─ Run pagination tests
         │ 5. Aggregate Issues
         ▼
┌────────────────────┐
│ ValidationResponse │
│  - Service info    │
│  - Test suites     │
│  - Issues list     │
└────────┬───────────┘
         │ Return 200 OK or 400 Bad Request
         ▼
┌──────────┐
│  Client  │
└──────────┘
```

### Dashboard Validation Flow

```
┌──────────┐
│  Client  │
└────┬─────┘
     │ GET /api/dashboard/validate
     ▼
┌────────────────────┐
│DashboardController │
└────────┬───────────┘
         │ ValidateDashboardServices()
         ▼
┌────────────────────┐
│ DashboardService   │
└────────┬───────────┘
         │ 1. GetServices()
         ▼
┌────────────────────┐
│  DataRepository    │
└────────┬───────────┘
         │ Find active services
         ▼
┌────────────────────┐
│    MongoDB         │
│  services collection
└────────┬───────────┘
         │ List<ServiceData>
         ▼
┌────────────────────┐
│ DashboardService   │
└────────┬───────────┘
         │ 2. Parallel validation (Task.WhenAll)
         │
         ├─────────────┬─────────────┬─────────────┐
         ▼             ▼             ▼             ▼
  ValidateOne   ValidateOne   ValidateOne   ValidateOne
   Service#1     Service#2     Service#3     Service#N
         │             │             │             │
         │    Each service validation:              │
         │    ├─ IsServiceAvailable()               │
         │    │  └─ GET {url}/services              │
         │    ├─ ValidatorService.ValidateService() │
         │    └─ UpdateServiceTestStatus()          │
         │                                           │
         └─────────────┴─────────────┴───────────────┘
                       │
                       ▼
         ┌─────────────────────────┐
         │ List<DashboardValidation│
         │       Response>          │
         └────────┬────────────────┘
                  │ Return results with timing
                  ▼
         ┌──────────┐
         │  Client  │
         └──────────┘
```

---

## API Endpoints

### 1. POST /api/validate
**Purpose**: Validate a single service directory API

**Request**:
```http
POST /api/validate?serviceUrl=https://example.com/api&profile=3.0
```

**Query Parameters**:
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| serviceUrl | string | Yes | Full URL to the service directory API |
| profile | string | No | HSDS-UK version (1.0, 3.0). Auto-detected if omitted |

**Response 200 OK**:
```json
{
  "service": {
    "url": "https://example.com/api",
    "isValid": true,
    "profile": "HSDS-UK-3.0",
    "profileReason": "Standard version HSDS-UK-3.0 read from '/' endpoint"
  },
  "testSuites": [
    {
      "name": "Core Endpoints",
      "description": "Validates required core endpoints",
      "required": true,
      "messageLevel": "error",
      "success": true,
      "tests": [
        {
          "name": "Services List",
          "description": "Validates /services endpoint",
          "endpoint": "https://example.com/api/services",
          "success": true,
          "messages": []
        }
      ]
    }
  ]
}
```

**Response 400 Bad Request**:
```json
{
  "errors": [
    "Invalid URL provided"
  ]
}
```

**Response 500 Internal Server Error**:
```json
{
  "title": "Internal Server Error",
  "detail": "A critical failure occurred during validation...",
  "instance": "/api/validate?serviceUrl=...",
  "status": 500
}
```

### 2. GET /api/dashboard/validate
**Purpose**: Validate all registered services in bulk

**Request**:
```http
GET /api/dashboard/validate
```

**Response 200 OK**:
```json
[
  {
    "id": "service-123",
    "name": "Example Service Directory",
    "version": "3.0",
    "service": "https://example.com/api",
    "serviceAvailable": true,
    "testsPassed": true,
    "message": null,
    "results": []
  },
  {
    "id": "service-456",
    "name": "Another Service",
    "version": "1.0",
    "service": "https://another.com/api",
    "serviceAvailable": false,
    "testsPassed": false,
    "message": "Service unavailable",
    "results": []
  }
]
```

**Response 400 Bad Request**:
```json
{
  "errors": [
    "An error occurred while validating the dashboard services"
  ]
}
```

### 3. GET /
**Purpose**: Serve Swagger/OpenAPI JSON specification

### 4. GET /swagger
**Purpose**: Interactive Swagger UI for API exploration

### 5. GET /health-check
**Purpose**: Health check endpoint for monitoring

**Response 200 OK**:
```json
{
  "status": "Healthy"
}
```

---

## Validation Process

### Test Profile Structure

Test profiles define the validation test suite for each HSDS-UK version.

**Location**: `TestProfiles/HSDS-UK-{version}.json`

**Schema**:
```json
{
  "profile": "HSDS-UK-3.0",
  "testGroups": [
    {
      "name": "Core Endpoints",
      "description": "Validates required endpoints",
      "required": true,
      "messageLevel": "error",
      "tests": [
        {
          "name": "Services List",
          "description": "GET /services endpoint",
          "endpoint": "/services",
          "schema": "V3.0-UK/services-schema.json",
          "pagination": true,
          "useIdFrom": null
        },
        {
          "name": "Service Detail",
          "description": "GET /services/{id}",
          "endpoint": "/services/",
          "schema": "V3.0-UK/service-schema.json",
          "pagination": false,
          "useIdFrom": "/services"
        }
      ]
    }
  ]
}
```

### Validation Steps

#### 1. Profile Selection
```csharp
// Priority order:
// 1. Explicit profile parameter
// 2. Version field from GET {url}/
// 3. Default to HSDS-UK-3.0
```

#### 2. Schema Loading
- Schemas stored in `Schemas/{version}/` directory
- Loaded using `Newtonsoft.Json.Schema.JSchema`
- Supports JSON Schema Draft 4/6/7

#### 3. Test Execution
```csharp
// Parallel execution of test groups
var testGroupTasks = testProfile.TestGroups
    .Select(testGroup => TestTestGroup(serviceUrl, testSchema, testGroup));
var results = await Task.WhenAll(testGroupTasks);
```

#### 4. Response Validation
```csharp
// Parse response and validate against schema
var responseJToken = JToken.Parse(response.ToString());
var isValid = responseJToken.IsValid(schema, out IList<ValidationError> errors);
```

#### 5. Issue Collection
```csharp
// Convert validation errors to Issue objects
var issues = errors.Select(error => new Issue
{
    Description = "Schema validation issue",
    Name = error.ErrorType.ToString(),
    Message = error.Message,
    ErrorAt = $"{error.Path}, line {error.LineNumber}",
    ErrorIn = error.SchemaId.ToString()
});
```

### Pagination Validation

**Tests Performed**:
1. **First Page Validation**
   - Correct page number (1)
   - Content matches schema
   - Metadata consistency

2. **Last Page Validation**
   - Correct `last_page` flag
   - Content within expected size
   - No broken pagination links

3. **Random Page Sampling**
   - Fetch 3 random pages
   - Validate content consistency
   - Check ID uniqueness

4. **Edge Cases**
   - Empty pages
   - Single-page results
   - Large page sizes

---

## Data Persistence

### MongoDB Schema

#### Services Collection
```json
{
  "_id": "ObjectId",
  "name": { "value": "Service Name" },
  "serviceUrl": { 
    "url": "https://example.com/api",
    "value": "https://example.com/api"
  },
  "schemaVersion": { "value": "3.0" },
  "active": true,
  "statusIsUp": { "value": "pass" },
  "statusIsValid": { "value": "pass" },
  "statusOverall": { "value": "pass" },
  "lastTested": { "value": "2026-01-09T10:30:00Z" },
  "testDate": { "value": "2026-01-09T10:30:00Z" }
}
```

#### Columns Collection
```json
{
  "_id": "ObjectId",
  "fieldName": "name",
  "displayName": "Service Name",
  "dataType": "string",
  "visible": true
}
```

#### Views Collection
```json
{
  "_id": "ObjectId",
  "viewName": "default",
  "columns": ["name", "status", "lastTested"],
  "sortField": "name",
  "sortOrder": "asc"
}
```

### Database Operations

**Read Operations**:
- `GetServices()`: Retrieves all active services
- `GetServiceById(id)`: Retrieves single service
- `GetColumns()`: Retrieves column definitions
- `GetViews()`: Retrieves view configurations

**Write Operations**:
- `UpdateServiceTestStatus()`: Updates validation results
  - Sets `lastTested` timestamp
  - Updates `statusIsUp` (API availability)
  - Updates `statusIsValid` (validation result)
  - Updates `statusOverall` (combined status)

---

## External Integrations

### 1. Service Directory APIs
**Purpose**: APIs being validated for HSDS-UK compliance

**Supported Versions**:
- HSDS-UK 1.0
- HSDS-UK 3.0
- HSDS-UK 3.1

**Expected Endpoints**:
- `GET /`: Root endpoint with version metadata
- `GET /services`: Paginated service list
- `GET /services/{id}`: Individual service details
- Additional endpoints per HSDS-UK specification

**Requirements**:
- Must return valid JSON
- Must include CORS headers for browser clients
- Should respond within 30 seconds
- Must follow HSDS-UK schema specifications

### 2. MongoDB Atlas
**Purpose**: Service registry and validation history

**Connection**:
```json
{
  "Database": {
    "ConnectionString": "mongodb://...",
    "DatabaseName": "oruk",
    "ServicesCollection": "services",
    "ColumnsCollection": "columns",
    "ViewsCollection": "views"
  }
}
```

**Features Used**:
- Document queries with filters
- Update operations
- Connection pooling (singleton repository)

### 3. GitHub API (Optional)
**Purpose**: Potential integration for issue tracking or schema updates

**Configuration**:
```json
{
  "Github": {
    "token": "ghp_...",
    "appId": "12345",
    "installationId": "67890"
  }
}
```

**Dependencies**:
- `Octokit` (14.0.0)
- `GitHubJwt` (0.0.6)

---

## Configuration & Settings

### Configuration Sources
1. `appsettings.json` (base configuration)
2. `appsettings.Development.json` (environment-specific)
3. Environment variables with `ORUK_API_` prefix

### Settings Structure

#### Database Settings
```csharp
public class DatabaseSettings
{
    public string ConnectionString { get; set; }
    public string DatabaseName { get; set; }
    public string ServicesCollection { get; set; }
    public string ColumnsCollection { get; set; }
    public string ViewsCollection { get; set; }
}
```

#### Validator Settings
```csharp
public class ValidatorSettings
{
    public bool DashboardTestingEnabled { get; set; }
    public int DashboardTestingPeriod { get; set; } // hours
}
```

#### GitHub Settings
```csharp
public class GithubSettings
{
    public string Token { get; set; }
    public string AppId { get; set; }
    public string InstallationId { get; set; }
}
```

### Environment Variable Mapping

```bash
# Example environment variables
ORUK_API_Database__ConnectionString="mongodb://localhost:27017"
ORUK_API_Database__DatabaseName="oruk"
ORUK_API_Validator__dashboardTestingEnabled="true"
ORUK_API_Validator__dashboardTestingPeriod="72"
```

---

## Background Services

### PeriodicValidationService

**Purpose**: Automated periodic validation of all dashboard services

**Configuration**:
```json
{
  "Validator": {
    "dashboardTestingEnabled": true,
    "dashboardTestingPeriod": 72
  }
}
```

**Lifecycle**:
1. Registered as singleton in DI container
2. Added as hosted service using singleton instance
3. Starts on application startup
4. Runs validation on configured schedule
5. Logs execution times and results

**Implementation Pattern**:
```csharp
// Registration in Program.cs
builder.Services.AddSingleton<PeriodicValidationService>();
builder.Services.AddHostedService(provider => 
    provider.GetRequiredService<PeriodicValidationService>());
```

**Error Handling**:
- Exceptions are logged but don't crash the service
- Failed validations are recorded in database
- Service continues on next scheduled run

---

## Security Considerations

### Current Implementation

**Authentication**: None (public API)

**Authorization**: None (public API)

**Input Validation**:
- URL format validation (HTTP/HTTPS only)
- URL trimming and sanitization
- Query parameter validation

**HTTPS**:
- Supported and recommended
- Configuration via hosting environment

**External API Security**:
- 30-second timeout to prevent long-running requests
- No credentials stored or transmitted
- User-Agent header identification (`oruk`)

### Production Recommendations

1. **Add Authentication**:
   - API key authentication
   - JWT bearer tokens
   - OAuth 2.0 integration

2. **Rate Limiting**:
   - Per-client request throttling
   - IP-based rate limiting
   - Queue management for bulk operations

3. **CORS Configuration**:
   - Whitelist allowed origins
   - Restrict allowed methods
   - Configure credential policies

4. **Secrets Management**:
   - Use Azure Key Vault or similar
   - Rotate MongoDB credentials
   - Encrypt sensitive configuration

5. **Logging & Monitoring**:
   - Log authentication attempts
   - Monitor for suspicious patterns
   - Alert on validation failures

---

## Deployment Architecture

### Docker Container

**Multi-Stage Build**:
```dockerfile
# Stage 1: Base runtime
FROM mcr.microsoft.com/dotnet/aspnet:9.0 AS base

# Stage 2: Build
FROM mcr.microsoft.com/dotnet/sdk:9.0 AS build
# ... build steps ...

# Stage 3: Publish
FROM build AS publish

# Stage 4: Final
FROM base AS final
# Runtime configuration with dynamic PORT binding
```

**Port Configuration**:
- Default: 80, 443
- Heroku: Dynamic via `$PORT` environment variable

### Heroku Deployment

**Configuration**: `heroku.yml`
```yaml
build:
  docker:
    web: Dockerfile
```

**Process**:
1. Git push to Heroku remote
2. Heroku builds Docker image
3. Container starts with dynamic port binding
4. Health check validates deployment

**Scaling**:
- Horizontal scaling via dyno count
- MongoDB connection pooling handles concurrent requests

### Environment Configuration

**Development**:
- Local MongoDB instance
- `appsettings.Development.json`
- Debug logging enabled

**Production**:
- MongoDB Atlas (cloud)
- Environment variables for secrets
- Information-level logging
- Health checks enabled

---

## Development Setup

### Prerequisites
- .NET 9.0 SDK
- MongoDB 3.0+ (local or Atlas)
- Docker (optional)
- Visual Studio 2022, VS Code, or Rider

### Local Development

1. **Clone Repository**:
   ```bash
   git clone https://github.com/tpximpact/mhclg-open-referral.git
   cd OpenReferralApi
   ```

2. **Configure Settings**:
   ```bash
   # Edit appsettings.Development.json
   {
     "Database": {
       "ConnectionString": "mongodb://localhost:27017",
       "DatabaseName": "oruk_dev"
     }
   }
   ```

3. **Restore Dependencies**:
   ```bash
   dotnet restore
   ```

4. **Build Solution**:
   ```bash
   dotnet build OpenReferralApi.sln
   ```

5. **Run API**:
   ```bash
   cd OpenReferralApi
   dotnet run
   ```

6. **Access Swagger**:
   ```
   http://localhost:5000/swagger
   ```

### Docker Development

```bash
# Build image
docker build -t openreferral-api .

# Run container
docker run -p 8080:80 \
  -e ORUK_API_Database__ConnectionString="mongodb://host.docker.internal:27017" \
  -e ORUK_API_Database__DatabaseName="oruk" \
  openreferral-api
```

---

## Testing Strategy

### Unit Tests
**Location**: `OpenReferralApi.Tests/`

**Test Categories**:
1. **Service Tests**
   - `ValidatorServiceShould.cs`: Validation logic
   - `PaginationTestingServiceShould.cs`: Pagination testing

2. **Mock Data**
   - `Mocks/V1.0-UK-Default/`: HSDS-UK 1.0 responses
   - `Mocks/V3.0-UK-*`: HSDS-UK 3.0 test scenarios
   - `TestData/pagination*.json`: Pagination test data

**Test Framework**:
- xUnit
- Moq (via `RequestServiceMock.cs`)

**Running Tests**:
```bash
dotnet test OpenReferralApi.Tests/OpenReferralApi.Tests.csproj
```

### Integration Tests

**Approach**:
- Test against real MongoDB (test database)
- Mock external service APIs
- Validate end-to-end flows

### Test Coverage Areas

1. **Validation Logic**
   - Schema validation accuracy
   - Error message formatting
   - Issue collection

2. **Pagination**
   - First/last page detection
   - Content consistency
   - Metadata validation

3. **Error Handling**
   - Network failures
   - Timeout scenarios
   - Invalid JSON responses
   - Schema mismatches

---

## Performance & Caching

### Caching Strategy

**In-Memory Cache** (`IMemoryCache`):
- **Duration**: 20 seconds absolute expiration
- **Scope**: Per `RequestService` instance (Scoped lifetime)
- **Cache Key**: Full request URL
- **Purpose**: Avoid redundant API calls during validation

**Benefits**:
- Reduces load on external APIs
- Improves validation speed for repeated endpoints
- Handles multiple test cases hitting same URL

**Limitations**:
- Not distributed (single instance only)
- Clears on application restart
- Memory footprint grows with unique URLs

### Performance Optimizations

1. **Parallel Execution**:
   ```csharp
   // Test groups run in parallel
   var tasks = testGroups.Select(group => TestGroup(group));
   await Task.WhenAll(tasks);
   
   // Dashboard services validated in parallel
   var validations = services.Select(svc => ValidateOne(svc));
   await Task.WhenAll(validations);
   ```

2. **Connection Pooling**:
   - MongoDB Driver handles connection pooling
   - HttpClient factory manages HTTP connections
   - Singleton repository lifetime

3. **Timeout Management**:
   - 30-second HTTP timeout prevents hanging
   - Graceful degradation on timeout

### Scalability Considerations

**Horizontal Scaling**:
- Stateless API design
- No session state
- MongoDB handles concurrent access

**Bottlenecks**:
- External API response times
- MongoDB query performance
- JSON schema validation CPU usage

**Recommendations**:
- Implement distributed caching (Redis)
- Add request queuing for bulk operations
- Consider response streaming for large datasets

---

## Monitoring & Observability

### Logging

**Framework**: `ILogger<T>` (ASP.NET Core)

**Log Levels**:
- **Information**: Successful operations, timing metrics
- **Warning**: Retryable errors, deprecated features
- **Error**: Validation failures, external API errors
- **Critical**: System failures, configuration errors

**Key Log Points**:
```csharp
_logger.LogInformation("Dashboard validation completed in {ms} ms", elapsed);
_logger.LogError(ex, "Error occurred while validating {service}", serviceName);
_logger.LogWarning("Service unavailable: {url}", serviceUrl);
```

### Health Checks

**Endpoint**: `/health-check`

**Health Check Configuration**:
```csharp
builder.Services.AddHealthChecks();
app.MapHealthChecks("/health-check");
```

**Future Enhancements**:
- MongoDB connection health check
- External API availability checks
- Disk space monitoring

### Metrics

**Current Metrics**:
- Validation execution time (logged)
- Service availability status (stored in DB)
- Test pass/fail counts

**Recommended Additions**:
- Request rate (requests per minute)
- Error rate (failures per minute)
- Average validation duration
- Cache hit ratio

### Application Insights Integration

**Future Enhancement**:
```csharp
builder.Services.AddApplicationInsightsTelemetry();
```

**Benefits**:
- Distributed tracing
- Performance profiling
- Custom metrics dashboard
- Alert configuration

---

## Extension Points

### Adding New HSDS-UK Versions

1. **Create Schema Directory**:
   ```bash
   mkdir OpenReferralApi/Schemas/V4.0-UK
   ```

2. **Add JSON Schemas**:
   - Place schema files in new directory
   - Follow naming convention: `{entity}-schema.json`

3. **Create Test Profile**:
   ```json
   // TestProfiles/HSDS-UK-4.0.json
   {
     "profile": "HSDS-UK-4.0",
     "testGroups": [...]
   }
   ```

4. **Update Constants**:
   ```csharp
   // Constants/HSDSUKVersions.cs
   public const string V4 = "4.0";
   ```

5. **Update Version Detection**:
   ```csharp
   // TestProfileService.cs
   return apiResult.Value["version"]!.ToString() switch
   {
       HSDSUKVersions.V4 => (HSDSUKVersions.V4, "..."),
       // ...
   };
   ```

### Adding New Validation Rules

1. **Extend Test Profile**:
   - Add new test cases to test group
   - Reference appropriate schema

2. **Create Custom Validators**:
   ```csharp
   public interface ICustomValidator
   {
       Task<Result<List<Issue>>> Validate(JsonNode response);
   }
   ```

3. **Register in DI**:
   ```csharp
   builder.Services.AddScoped<ICustomValidator, MyValidator>();
   ```

### Adding Authentication

1. **Install Package**:
   ```bash
   dotnet add package Microsoft.AspNetCore.Authentication.JwtBearer
   ```

2. **Configure in Program.cs**:
   ```csharp
   builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
       .AddJwtBearer(options => { ... });
   
   app.UseAuthentication();
   app.UseAuthorization();
   ```

3. **Protect Endpoints**:
   ```csharp
   [Authorize]
   [ApiController]
   public class ValidateController : ControllerBase
   ```

### Adding Rate Limiting

```csharp
// Install: AspNetCoreRateLimit
builder.Services.AddInMemoryRateLimiting();
builder.Services.Configure<IpRateLimitOptions>(options => { ... });
app.UseIpRateLimiting();
```

---

## Related Documentation

- [Architecture Diagram](ArchitectureDiagram.md) - Visual architecture diagrams
- [Validator Documentation](Validator.md) - Validation process details
- [Dashboard Documentation](Dashboard.md) - Dashboard features
- [Build & Deploy Guide](Build&Deploy.md) - Deployment instructions
- [Test Profiles](TestProfiles.md) - Test profile specifications
- [How-To Guides](HowTo/) - Step-by-step implementation guides

---

## Glossary

- **HSDS-UK**: Human Services Data Specification UK - Open standard for service directory data
- **ORUK**: Open Referral UK - UK implementation of Open Referral specification
- **Test Profile**: JSON configuration defining validation test suite for a specific HSDS-UK version
- **Schema**: JSON Schema definition describing expected data structure
- **Service Directory**: API providing human services data (e.g., social services, community resources)
- **Dashboard**: Collection of registered service directories being monitored
- **Pagination Testing**: Validation of paginated API responses across multiple pages

---

**Last Updated**: January 9, 2026  
**Version**: 1.0  
**Maintained By**: TPXimpact ORUK Team

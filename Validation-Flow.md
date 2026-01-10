# OpenAPI Validation Flow - Technical Documentation

## Overview

The OpenAPI validation system provides comprehensive validation of OpenAPI specifications and their associated endpoints. This document describes how validation works, from the initial HTTP request to the final response.

## Architecture

The validation system follows a multi-layered architecture:

```
User Request
    ↓
OpenApiController (Entry Point)
    ↓
OpenApiValidationService (Orchestration)
    ├→ OpenApiDiscoveryService (Optional Discovery)
    ├→ JsonSchemaResolverService (Schema Resolution)
    ├→ JsonValidatorService (Schema Validation)
    └→ OpenApiToValidationResponseMapper (Response Formatting)
```

---

## Request Flow

### 1. Entry Point: `OpenApiController.ValidateOpenApiSpecificationAsync()`

**Location:** [OpenReferralApi/Controllers/OpenApiController.cs](OpenReferralApi/Controllers/OpenApiController.cs)

**Responsibilities:**
- Receives HTTP POST requests to `/api/OpenApi/validate`
- Handles initial request validation
- Optionally discovers OpenAPI schema URL if not provided
- Orchestrates the validation workflow
- Formats and returns the response

**Key Steps:**

#### Step 1.1: Request Validation
```csharp
[HttpPost("validate")]
public async Task<ActionResult<object>> ValidateOpenApiSpecificationAsync(
    [FromBody] OpenApiValidationRequest request,
    CancellationToken cancellationToken = default)
```

The request object contains:
- `OpenApiSchemaUrl`: URL to the OpenAPI specification (optional if BaseUrl provided)
- `BaseUrl`: Base URL for testing endpoints
- `Options`: Configuration options for validation behavior

#### Step 1.2: OpenAPI Schema Discovery (Optional)
If `OpenApiSchemaUrl` is not provided but `BaseUrl` is:

```csharp
if (string.IsNullOrEmpty(request.OpenApiSchemaUrl))
{
    if (!string.IsNullOrEmpty(request.BaseUrl))
    {
        var discovered = await _discoveryService.DiscoverOpenApiUrlAsync(
            request.BaseUrl, cancellationToken);
        if (!string.IsNullOrEmpty(discovered))
        {
            request.OpenApiSchemaUrl = discovered;
        }
    }
}
```

The `OpenApiDiscoveryService` attempts to find the OpenAPI schema URL by:
1. Making a request to the BaseUrl
2. Looking for `openapi_url` field in the response
3. Using conventional paths like `/openapi.json` or `/swagger.json`

#### Step 1.3: Invoke Core Validation Service
```csharp
var result = await _openApiValidationService
    .ValidateOpenApiSpecificationAsync(request, cancellationToken);
```

#### Step 1.4: Response Formatting
```csharp
if (request.Options?.ReturnRawResult == true)
{
    return Ok(result);
}
else
{
    var mappedResult = _mapper.MapToValidationResponse(result);
    return Ok(mappedResult);
}
```

Two response formats are available:
- **Raw Result**: Detailed technical output with all validation data
- **Mapped Result**: Standardized format compatible with the existing validation response structure

---

## 2. Core Validation: `OpenApiValidationService`

**Location:** [OpenReferralApi.Core/Services/OpenApiValidationService.cs](OpenReferralApi.Core/Services/OpenApiValidationService.cs)

**Responsibilities:**
- Fetches and parses the OpenAPI specification
- Validates specification structure and compliance
- Tests individual endpoints
- Analyzes quality metrics
- Generates recommendations

### Phase 1: Fetch OpenAPI Specification

```csharp
private async Task<JSchema> FetchOpenApiSpecFromUrlAsync(
    string specUrl, CancellationToken cancellationToken)
```

**Process:**
1. Validates the URL format
2. Makes HTTP GET request to fetch the specification
3. Parses JSON content
4. Resolves all external schema references using `JsonSchemaResolverService`
5. Returns a fully-resolved `JSchema` object

**Key Feature:** External references in the OpenAPI spec (like `$ref: 'external-schema.json#/definitions/User'`) are automatically resolved and embedded.

### Phase 2: Validate OpenAPI Specification Structure

```csharp
private async Task<OpenApiSpecificationValidation> 
    ValidateOpenApiSpecificationInternalAsync(
        JObject openApiSpec, CancellationToken cancellationToken)
```

**Validation Checks:**

#### 2.1 Required Fields Validation
- Checks for `openapi` or `swagger` version field
- Validates `info` section exists
- Ensures `paths` section is present
- Verifies required fields within `info` (title, version)

#### 2.2 JSON Schema Compliance
```csharp
var schemaUri = GetOpenApiSchemaUri(specObject, validation.OpenApiVersion);
var validationRequest = new ValidationRequest
{
    JsonData = dataForValidation,
    SchemaUri = schemaUri
};
var schemaValidation = await _jsonValidatorService.ValidateAsync(
    validationRequest, cancellationToken);
```

The schema URI is determined by:
1. Checking for `jsonSchemaDialect` field (OpenAPI 3.1+)
2. Falling back to version-based schema selection (OpenAPI 3.0, Swagger 2.0)
3. Supporting JSON Schema dialects: 2020-12, 2019-09, draft-07, draft-06, draft-04

#### 2.3 Schema Analysis
```csharp
validation.SchemaAnalysis = AnalyzeSchemaStructure(openApiSpec);
```

Analyzes:
- Component count (schemas, responses, parameters, request bodies)
- Reference resolution statistics
- Definition counts

#### 2.4 Quality Metrics Analysis
```csharp
validation.QualityMetrics = AnalyzeQualityMetrics(openApiSpec);
```

Calculates:
- **Documentation Coverage**: Percentage of endpoints with descriptions
- **Parameter Documentation**: Percentage of parameters with descriptions
- **Schema Documentation**: Percentage of schemas with descriptions
- **Response Documentation**: Percentage of response codes documented
- **Quality Score**: Weighted average (0-100) of all quality factors

Weights:
- Documentation coverage: 30%
- Parameter documentation: 25%
- Schema documentation: 25%
- Response documentation: 20%

#### 2.5 Generate Recommendations
```csharp
validation.Recommendations = GenerateRecommendations(openApiSpec, errors);
```

Generates actionable recommendations for:
- Fixing validation errors (High priority)
- Addressing warnings (Medium priority)
- Improving documentation (Low priority)
- Adding legal/contact information

### Phase 3: Test Endpoints (if enabled)

```csharp
if (request.Options.TestEndpoints && !string.IsNullOrEmpty(request.BaseUrl))
{
    endpointTests = await TestEndpointsAsync(
        openApiSpec, request.BaseUrl, request.Options, 
        request.OpenApiSchemaUrl, cancellationToken);
}
```

#### 3.1 Intelligent Dependency Ordering

The system groups endpoints by dependencies to test them in the correct order:

```csharp
private List<EndpointGroup> GroupEndpointsByDependencies(
    JObject pathsObject, OpenApiValidationOptions options)
```

**Grouping Strategy:**
1. **Extract all endpoints** from the OpenAPI `paths` object
2. **Group by root path** (e.g., `/services`, `/users`)
3. **Separate into two categories:**
   - **Collection endpoints**: Non-parameterized GET endpoints (e.g., `GET /services`)
   - **Parameterized endpoints**: Endpoints with path parameters (e.g., `GET /services/{id}`)

**Example:**
```
Group: /services
├─ Collection: GET /services (tests first)
├─ Parameterized: GET /services/{id} (uses ID from collection)
└─ Parameterized: PUT /services/{id} (uses ID from collection)
```

#### 3.2 Two-Phase Testing

**Phase 1: Collection Endpoints (Sequential)**
```csharp
foreach (var endpoint in group.CollectionEndpoints)
{
    var result = await TestSingleEndpointWithIdExtractionAsync(
        endpoint.Path, endpoint.Method, endpoint.Operation,
        baseUrl, options, extractedIds, semaphore, 
        openApiDocument, documentUri, endpoint.PathItem, cancellationToken);
    results.Add(result);
}
```

Collection endpoints are tested sequentially because:
- They populate the `extractedIds` dictionary with real IDs
- Later parameterized endpoints depend on these IDs
- Order matters for dependency resolution

**ID Extraction Process:**
1. Execute HTTP request to collection endpoint (e.g., `GET /services`)
2. Parse JSON response
3. Extract IDs using schema-aware logic:
   - Analyzes OpenAPI response schema to identify ID fields
   - Looks for properties matching patterns: `id`, `_id`, `uuid`, `identifier`
   - Checks schema descriptions for ID indicators
   - Falls back to common field names if schema analysis fails
4. Store IDs in `ConcurrentDictionary<string, List<string>>` keyed by root path

**Phase 2: Parameterized Endpoints (Concurrent)**
```csharp
var parameterizedTasks = new List<Task<EndpointTestResult>>();
foreach (var endpoint in group.ParameterizedEndpoints)
{
    var task = TestSingleEndpointWithIdSubstitutionAsync(
        endpoint.Path, endpoint.Method, endpoint.Operation,
        baseUrl, options, extractedIds, semaphore, 
        openApiDocument, documentUri, endpoint.PathItem, cancellationToken);
    parameterizedTasks.Add(task);
}
var parameterizedResults = await Task.WhenAll(parameterizedTasks);
```

Parameterized endpoints are tested concurrently because:
- They are independent of each other
- They all depend on Phase 1 (already completed)
- Concurrent testing improves performance

**ID Substitution Process:**
1. Retrieve IDs from `extractedIds` dictionary using root path
2. Select up to 10 random IDs for testing
3. For each ID, substitute all path parameters (e.g., `{id}`, `{service_id}`)
4. Execute requests concurrently (respecting `MaxConcurrentRequests` limit)
5. Aggregate results from all tested IDs

#### 3.3 Pagination Testing

```csharp
private async Task TestPaginatedEndpointAsync(
    EndpointTestResult result, string path, string method, 
    JObject operation, string baseUrl, OpenApiValidationOptions options,
    JArray resolvedParams, JObject openApiDocument, 
    string? documentUri, JObject pathItem, 
    CancellationToken cancellationToken)
```

**Pagination Detection:**
- Checks if endpoint has a `page` query parameter
- Only applies to GET requests
- Parameters are resolved from both path-level and operation-level definitions

**Testing Strategy:**
1. **First Page**: Test with `page=1`
2. **Extract Pagination Info**: Parse response for:
   - `total_pages` or `totalPages`
   - Item count in response
3. **Check for Empty Feed**: Warn if 0 items returned
4. **Middle Page**: If > 2 pages, test page at `totalPages / 2`
5. **Last Page**: Test final page

**Validation Performed:**
- Response schema validation for each page
- Pagination metadata consistency
- Empty feed warnings

#### 3.4 Individual Endpoint Testing

```csharp
private async Task<EndpointTestResult> TestSingleEndpointAsync(
    string path, string method, JObject operation, 
    string baseUrl, OpenApiValidationOptions options, 
    SemaphoreSlim semaphore, JObject openApiDocument, 
    string? documentUri, JObject pathItem, 
    CancellationToken cancellationToken, string? testedId = null)
```

**Process:**

**Step 1: Build Request URL**
```csharp
var fullUrl = BuildFullUrl(baseUrl, path, resolvedParams, options);
```
- Combines base URL with endpoint path
- Adds pagination parameters if applicable
- Resolves parameter references

**Step 2: Execute HTTP Request**
```csharp
var testResult = await ExecuteHttpRequestAsync(
    fullUrl, method, operation, options, cancellationToken, testedId);
```

Captures:
- HTTP status code
- Response body
- Response time
- Performance metrics (DNS lookup, TCP connection, TLS handshake, server processing, content transfer)

**Step 3: Status Code Validation**
- **Required Endpoints**: Non-success status codes result in validation errors
- **Optional Endpoints**: Non-success status codes result in warnings
- Differentiation based on OpenAPI extensions (e.g., `x-hsds-optional: true`)

**Step 4: Response Schema Validation**
```csharp
await ValidateResponseAsync(
    testResult, operation, openApiDocument, documentUri, cancellationToken);
```

**Schema Resolution:**
1. Locate response schema from operation definition:
   ```
   operation → responses → {statusCode} → content → application/json → schema
   ```
2. Check if schema contains internal references (e.g., `#/components/schemas/Page`)
3. **If internal references exist:**
   - Use `JsonSchemaResolverService.CreateSchemaWithOpenApiContextAsync()`
   - Resolves references within the OpenAPI document context
   - Validates directly against resolved schema
4. **If no internal references:**
   - Use standard `JsonValidatorService.ValidateAsync()`
   - Faster path for simple schemas

**Validation Output:**
- List of validation errors with paths, messages, and severity
- Schema version used
- Validation duration

---

## 3. JSON Validation: `JsonValidatorService`

**Location:** [OpenReferralApi.Core/Services/JsonValidatorService.cs](OpenReferralApi.Core/Services/JsonValidatorService.cs)

**Responsibilities:**
- Generic JSON schema validation
- Schema fetching and caching
- Error reporting and formatting

### Validation Process

```csharp
public async Task<ValidationResult> ValidateAsync(
    ValidationRequest request, CancellationToken cancellationToken = default)
```

**Steps:**

#### 3.1 Get JSON Data
```csharp
var jsonData = await GetJsonDataAsync(request, effectiveToken);
```
- From direct object (`request.JsonData`)
- Or from URL (`request.DataUrl`)

#### 3.2 Get Schema
```csharp
var schema = await GetSchemaAsync(request, effectiveToken);
```
- From direct object (`request.Schema`)
- Or from URI (`request.SchemaUri`)

**Schema URI Resolution:**
- Validates URI format
- Fetches schema content via HTTP
- Uses `JsonSchemaResolverService` for reference resolution
- Caches resolved schemas

#### 3.3 Perform Validation
```csharp
var validationErrors = await ValidateJsonAgainstSchemaAsync(
    jsonDataString, schema, request.Options);
```

**Newtonsoft.Json.Schema Validation:**
```csharp
jsonToken.Validate(schema, (sender, args) =>
{
    validationErrors.Add(new ValidationError
    {
        Path = args.Path ?? "",
        Message = args.Message,
        ErrorCode = "VALIDATION_ERROR",
        Severity = "Error"
    });
});
```

**Error Information:**
- **Path**: JSON path to the invalid property (e.g., `$.services[0].name`)
- **Message**: Human-readable error description
- **ErrorCode**: Classification of error type
- **Severity**: Error, Warning, or Info

#### 3.4 Build Result
```csharp
result.Metadata = new ValidationMetadata
{
    SchemaTitle = GetSchemaTitle(request, schema),
    SchemaDescription = GetSchemaDescription(request, schema),
    DataSize = jsonDataString.Length,
    ValidationTimestamp = DateTime.UtcNow,
    DataSource = !string.IsNullOrEmpty(request.DataUrl) 
        ? request.DataUrl : "direct"
};
```

---

## 4. Schema Resolution: `JsonSchemaResolverService`

**Location:** [OpenReferralApi.Core/Services/JsonSchemaResolverService.cs](OpenReferralApi.Core/Services/JsonSchemaResolverService.cs)

**Responsibilities:**
- Resolving external schema references (`$ref`)
- Creating schemas with proper context for internal references
- Handling circular references
- Managing schema loading and parsing

### Key Methods

#### 4.1 Standard Schema Creation
```csharp
Task<JSchema> CreateSchemaFromJsonAsync(
    string schemaJson, 
    string? documentUri = null, 
    CancellationToken cancellationToken = default)
```

Used for schemas without OpenAPI-specific internal references.

#### 4.2 OpenAPI Context Schema Creation
```csharp
Task<JSchema> CreateSchemaWithOpenApiContextAsync(
    string schemaJson, 
    JObject openApiDocument, 
    string? documentUri, 
    CancellationToken cancellationToken = default)
```

**Purpose:** Resolves internal OpenAPI references like `#/components/schemas/Service`

**Process:**
1. Creates a custom `JSchemaUrlResolver`
2. Registers OpenAPI document as base context
3. Resolves references within the OpenAPI structure
4. Returns fully-resolved schema ready for validation

**Example:**
```json
// Schema references internal definition
{
  "$ref": "#/components/schemas/Page"
}

// Resolver finds and expands:
{
  "type": "object",
  "properties": {
    "contents": { "type": "array", "items": { "$ref": "#/components/schemas/Service" } },
    "page": { "type": "integer" },
    "size": { "type": "integer" }
  }
}
```

---

## 5. Response Mapping: `OpenApiToValidationResponseMapper`

**Location:** [OpenReferralApi.Core/Services/OpenApiToValidationResponseMapper.cs](OpenReferralApi.Core/Services/OpenApiToValidationResponseMapper.cs)

**Responsibilities:**
- Transforms technical validation results into user-friendly format
- Separates required and optional endpoints
- Organizes validation output into test suites
- Maintains compatibility with existing validation response structure

### Mapping Process

```csharp
public object MapToValidationResponse(OpenApiValidationResult openApiResult)
```

**Output Structure:**
```json
{
  "service": {
    "url": "https://api.example.com",
    "isValid": true,
    "profile": "HSDS-UK-3.0",
    "profileReason": "Standard version HSDS-UK-3.0 read from '/' endpoint"
  },
  "testSuites": [
    {
      "name": "OpenAPI Specification Validation",
      "description": "Validates structure and compliance",
      "messageLevel": "error",
      "required": true,
      "success": true,
      "tests": [...]
    },
    {
      "name": "Level 1 Compliance - Basic checks",
      "description": "Required endpoints",
      "messageLevel": "error",
      "required": true,
      "success": true,
      "tests": [...]
    },
    {
      "name": "Level 2 Compliance - Extended checks",
      "description": "Optional endpoints",
      "messageLevel": "warning",
      "required": false,
      "success": true,
      "tests": [...]
    }
  ]
}
```

**Test Suite Categories:**

1. **OpenAPI Specification Validation**
   - Structure validation
   - Schema compliance
   - Documentation quality

2. **Level 1 Compliance** (Required Endpoints)
   - `messageLevel: "error"`
   - `required: true`
   - Failures cause overall validation to fail

3. **Level 2 Compliance** (Optional Endpoints)
   - `messageLevel: "warning"`
   - `required: false`
   - Failures do not cause overall validation to fail

---

## Configuration Options

### OpenApiValidationOptions

```csharp
public class OpenApiValidationOptions
{
    // Specification validation
    public bool ValidateSpecification { get; set; } = true;
    
    // Endpoint testing
    public bool TestEndpoints { get; set; } = true;
    public bool TestOptionalEndpoints { get; set; } = true;
    public bool TreatOptionalEndpointsAsWarnings { get; set; } = true;
    
    // Concurrency and performance
    public int MaxConcurrentRequests { get; set; } = 5;
    public int TimeoutSeconds { get; set; } = 30;
    
    // Response customization
    public bool IncludeResponseBody { get; set; } = false;
    public bool IncludeTestResults { get; set; } = true;
    public bool ReturnRawResult { get; set; } = false;
}
```

**Option Descriptions:**

- **ValidateSpecification**: Perform OpenAPI schema validation
- **TestEndpoints**: Execute HTTP requests to test endpoints
- **TestOptionalEndpoints**: Include optional endpoints in testing
- **TreatOptionalEndpointsAsWarnings**: Report optional endpoint failures as warnings instead of errors
- **MaxConcurrentRequests**: Limit concurrent HTTP requests to prevent overwhelming the server
- **TimeoutSeconds**: Maximum time to wait for each HTTP request
- **IncludeResponseBody**: Include full response bodies in results (increases payload size)
- **IncludeTestResults**: Include detailed test results array (disable to reduce payload size)
- **ReturnRawResult**: Return technical format instead of mapped format

---

## Error Handling

### Controller Level
```csharp
catch (ArgumentException ex)
{
    return BadRequest(new ValidationProblemDetails(
        new Dictionary<string, string[]>
        {
            ["request"] = new[] { ex.Message }
        }));
}
catch (Exception ex)
{
    return StatusCode(StatusCodes.Status500InternalServerError, 
        new { error = "An error occurred during validation", message = ex.Message });
}
```

### Service Level
- Errors captured in `ValidationResult.Errors`
- Exceptions logged with appropriate severity
- Partial results returned when possible
- Graceful degradation (e.g., skip problematic endpoints)

---

## Performance Considerations

### 1. Concurrent Endpoint Testing
- Parameterized endpoints tested concurrently
- Respects `MaxConcurrentRequests` limit
- Uses `SemaphoreSlim` for throttling

### 2. Schema Caching
- Resolved schemas cached by `JsonSchemaResolverService`
- Reduces redundant HTTP requests
- Improves performance for repeated validations

### 3. Response Size Optimization
- `IncludeResponseBody: false` reduces payload size
- `IncludeTestResults: false` provides summary-only results
- Pagination tests limited to first, middle, and last pages

### 4. Timeout Management
- Configurable timeout per request
- Cancellation token propagation
- Prevents hanging on slow/unresponsive endpoints

---

## Example Request/Response

### Request
```json
{
  "openApiSchemaUrl": "https://api.example.com/openapi.json",
  "baseUrl": "https://api.example.com",
  "options": {
    "validateSpecification": true,
    "testEndpoints": true,
    "testOptionalEndpoints": true,
    "treatOptionalEndpointsAsWarnings": true,
    "maxConcurrentRequests": 5,
    "timeoutSeconds": 30,
    "includeResponseBody": false,
    "returnRawResult": false
  }
}
```

### Response (Mapped Format)
```json
{
  "service": {
    "url": "https://api.example.com",
    "isValid": true,
    "profile": "HSDS-UK-3.0",
    "profileReason": "Standard version HSDS-UK-3.0 read from '/' endpoint"
  },
  "testSuites": [
    {
      "name": "OpenAPI Specification Validation",
      "description": "Validates the structure, quality, and compliance",
      "messageLevel": "error",
      "required": true,
      "success": true,
      "tests": [
        {
          "name": "OpenAPI Specification Structure",
          "endpoint": "",
          "description": "Validates the OpenAPI specification structure",
          "success": true,
          "messages": []
        }
      ]
    },
    {
      "name": "Level 1 Compliance - Basic checks",
      "description": "Will validate the required basic endpoints",
      "messageLevel": "error",
      "required": true,
      "success": true,
      "tests": [
        {
          "name": "GET /services",
          "endpoint": "https://api.example.com/services",
          "description": "Get all services",
          "id": null,
          "success": true,
          "messages": []
        },
        {
          "name": "GET /services/{id}",
          "endpoint": "https://api.example.com/services/{id}",
          "description": "Get service by ID",
          "id": "12345",
          "success": true,
          "messages": []
        }
      ]
    }
  ]
}
```

---

## Summary

The OpenAPI validation system provides comprehensive validation through:

1. **Controller Layer**: Request handling, discovery, and response formatting
2. **Validation Service**: Orchestration, specification validation, endpoint testing
3. **JSON Validator**: Generic schema validation with flexible input/output
4. **Schema Resolver**: Reference resolution for complex schemas
5. **Response Mapper**: User-friendly output formatting

**Key Features:**
- ✅ OpenAPI 3.0/3.1 and Swagger 2.0 support
- ✅ Intelligent endpoint dependency ordering
- ✅ Real ID extraction and substitution
- ✅ Pagination testing
- ✅ Quality metrics and recommendations
- ✅ Required vs optional endpoint differentiation
- ✅ Concurrent testing with throttling
- ✅ Comprehensive error reporting
- ✅ Flexible configuration options

**Performance Optimizations:**
- Concurrent parameterized endpoint testing
- Schema caching
- Configurable response size
- Timeout management
- Concurrency limits

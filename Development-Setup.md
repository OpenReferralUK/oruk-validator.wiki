# Development Setup

This guide covers everything you need to get the Open Referral UK API running locally for development.

## Table of Contents

- [Prerequisites](#prerequisites)
- [Dependencies](#dependencies)
- [Getting Started](#getting-started)
- [Configuration](#configuration)
- [Running the Application](#running-the-application)
- [Troubleshooting](#troubleshooting)

## Prerequisites

Before you begin, ensure you have the following installed on your development machine:

### Required

- **.NET 9.0 SDK** - [Download here](https://dotnet.microsoft.com/download/dotnet/9.0)
- **MongoDB** - [Installation guide](https://www.mongodb.com/docs/manual/installation/)
  - Either a local MongoDB instance or access to a MongoDB Atlas cluster
- **Git** - For cloning the repository

### Optional

- **Docker** - If you prefer running MongoDB in a container
- **Visual Studio 2022** or **JetBrains Rider** - For a full IDE experience
- **VS Code** - Lightweight alternative with C# extension

### Verify Installation

```bash
# Check .NET version
dotnet --version
# Should output 9.0.x or higher

# Check MongoDB is running (if installed locally)
mongosh --version
# Should output MongoDB shell version
```

## Dependencies

The project uses the following key dependencies (automatically restored when building):

### Backend (.NET)

- **ASP.NET Core 9.0** - Web framework
- **MongoDB.Driver 3.0.0** - MongoDB database driver
- **Newtonsoft.Json.Schema 4.0.1** - JSON Schema validation
- **JsonSchema.Net 7.2.1** - Additional JSON Schema validation
- **Octokit 14.0.0** - GitHub API integration
- **Swashbuckle 6.4.0** - OpenAPI/Swagger documentation
- **AspNetCore.HealthChecks.MongoDb 9.0.0** - Health check endpoints
- **FluentResults 3.16.0** - Result pattern library

All dependencies are defined in the `.csproj` files and will be automatically restored.

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/tpximpact/OpenReferralApi.git
cd OpenReferralApi
```

### 2. Set Up MongoDB

#### Option A: Local MongoDB

Install MongoDB locally and start the service:

```bash
# macOS (using Homebrew)
brew tap mongodb/brew
brew install mongodb-community
brew services start mongodb-community

# Linux (Ubuntu/Debian)
sudo systemctl start mongod
sudo systemctl enable mongod

# Verify MongoDB is running
mongosh
```

#### Option B: MongoDB with Docker

```bash
# Run MongoDB in a Docker container
docker run -d \
  --name mongodb \
  -p 27017:27017 \
  -e MONGO_INITDB_ROOT_USERNAME=admin \
  -e MONGO_INITDB_ROOT_PASSWORD=password123 \
  mongo:latest

# If using authentication, your connection string will be:
# mongodb://admin:password123@localhost:27017
```

#### Option C: MongoDB Atlas (Cloud)

1. Create a free account at [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
2. Create a new cluster
3. Whitelist your IP address
4. Create a database user
5. Get your connection string (looks like: `mongodb+srv://username:password@cluster.mongodb.net/`)

### 3. Restore Dependencies

```bash
# Navigate to the solution directory
cd /path/to/OpenReferralApi

# Restore all NuGet packages
dotnet restore
```

### 4. Build the Solution

```bash
# Build the entire solution
dotnet build

# Or build in Release mode
dotnet build -c Release
```

## Configuration

The application uses `appsettings.json` for configuration, but **sensitive settings should be provided via environment variables or user secrets**.

### Required Configuration

#### Database Settings

Configure MongoDB connection in one of the following ways:

**Option 1: Environment Variables (Recommended)**

The application reads environment variables prefixed with `ORUK_API_`. Set these before running:

```bash
# MongoDB connection
export ORUK_API_Database__ConnectionString="mongodb://localhost:27017"
export ORUK_API_Database__DatabaseName="oruk"
export ORUK_API_Database__ServicesCollection="services"
export ORUK_API_Database__ColumnsCollection="columns"
export ORUK_API_Database__ViewsCollection="views"
```

**Option 2: User Secrets (Development)**

For local development, use .NET user secrets to avoid committing sensitive data:

```bash
cd OpenReferralApi

# Initialize user secrets
dotnet user-secrets init

# Set MongoDB connection string
dotnet user-secrets set "Database:ConnectionString" "mongodb://localhost:27017"
dotnet user-secrets set "Database:DatabaseName" "oruk"
dotnet user-secrets set "Database:ServicesCollection" "services"
dotnet user-secrets set "Database:ColumnsCollection" "columns"
dotnet user-secrets set "Database:ViewsCollection" "views"
```

**Option 3: appsettings.Development.json (Local Only)**

Create an `appsettings.Development.json` file (this file is gitignored):

```json
{
  "Database": {
    "ConnectionString": "mongodb://localhost:27017",
    "DatabaseName": "oruk",
    "ServicesCollection": "services",
    "ColumnsCollection": "columns",
    "ViewsCollection": "views"
  }
}
```

#### Optional: GitHub Integration Settings

If you're working on GitHub integration features (dashboard service registration):

```bash
# Using user secrets
dotnet user-secrets set "Github:RepoOwner" "your-github-org"
dotnet user-secrets set "Github:RepoName" "your-repo"
dotnet user-secrets set "Github:ClientHeader" "OpenReferralAPI"
dotnet user-secrets set "Github:IssueAssignees" "username1,username2"
dotnet user-secrets set "Github:Labels" "dashboard-service"
dotnet user-secrets set "Github:ClientId" "your-github-app-id"
dotnet user-secrets set "Github:InstallationId" "12345678"
dotnet user-secrets set "Github:Key" "-----BEGIN RSA PRIVATE KEY-----\n..."
```

Or using environment variables:

```bash
export ORUK_API_Github__RepoOwner="your-github-org"
export ORUK_API_Github__RepoName="your-repo"
export ORUK_API_Github__ClientHeader="OpenReferralAPI"
# ... etc
```

**Note**: GitHub integration is optional. The API will work without it, but dashboard service registration features won't be available.

#### Optional: Validator Settings

Configure periodic validation:

```bash
# Enable/disable periodic validation testing
dotnet user-secrets set "Validator:DashboardTestingEnabled" "true"

# Set validation period in hours (default: 72)
dotnet user-secrets set "Validator:DashboardTestingPeriod" "24"
```

### Configuration Summary

| Setting | Required | Default | Description |
|---------|----------|---------|-------------|
| `Database:ConnectionString` | **Yes** | `""` | MongoDB connection string |
| `Database:DatabaseName` | **Yes** | `""` | MongoDB database name |
| `Database:ServicesCollection` | No | `"services"` | Collection for service data |
| `Database:ColumnsCollection` | No | `"columns"` | Collection for column metadata |
| `Database:ViewsCollection` | No | `"views"` | Collection for view data |
| `Validator:DashboardTestingEnabled` | No | `false` | Enable periodic validation |
| `Validator:DashboardTestingPeriod` | No | `72` | Hours between validation runs |
| `Github:*` | No | - | GitHub App settings for service registration |

## Running the Application

### Using .NET CLI (Recommended)

The simplest way to run the application:

```bash
cd OpenReferralApi

# Run the application
dotnet run

# The API will start at http://localhost:6969
# Swagger UI will be available at http://localhost:6969
```

### Using Visual Studio / Rider

1. Open `OpenReferralApi.sln`
2. Set `OpenReferralApi` as the startup project
3. Press F5 to run with debugging or Ctrl+F5 to run without debugging

### Using Docker

Build and run using Docker:

```bash
# Build the Docker image
docker build -t openreferral-api .

# Run the container
docker run -d \
  -p 8080:80 \
  -e ORUK_API_Database__ConnectionString="mongodb://host.docker.internal:27017" \
  -e ORUK_API_Database__DatabaseName="oruk" \
  --name openreferral-api \
  openreferral-api

# View logs
docker logs -f openreferral-api
```

**Note**: Use `host.docker.internal` instead of `localhost` in the connection string when connecting to MongoDB running on your host machine from a Docker container.

### Accessing the Application

Once running, you can access:

- **Swagger UI (Interactive API Documentation)**: http://localhost:6969
- **Health Check (Overall)**: http://localhost:6969/health-check
- **Health Check (Ready)**: http://localhost:6969/health-check/ready
- **Health Check (Live)**: http://localhost:6969/health-check/live

### Running Tests

```bash
# Run all tests
dotnet test

# Run tests with verbose output
dotnet test -v normal

# Run tests in a specific project
dotnet test OpenReferralApi.Tests/OpenReferralApi.Tests.csproj

# Run tests with code coverage (requires coverage tool)
dotnet test --collect:"XPlat Code Coverage"
```

## Troubleshooting

### MongoDB Connection Issues

**Problem**: `Unable to connect to MongoDB`

**Solutions**:
- Verify MongoDB is running: `mongosh` or check Docker container status
- Check connection string format is correct
- Ensure MongoDB port (27017) is not blocked by firewall
- If using MongoDB Atlas, verify IP whitelist and credentials

### Port Already in Use

**Problem**: `Address already in use: localhost:6969`

**Solutions**:
- Check if another instance is running: `lsof -i :6969` (macOS/Linux)
- Kill the process using the port or change the port in `launchSettings.json`
- Modify `ASPNETCORE_URLS` environment variable to use a different port:
  ```bash
  export ASPNETCORE_URLS="http://localhost:7000"
  dotnet run
  ```

### Missing Dependencies

**Problem**: Build errors related to NuGet packages

**Solutions**:
```bash
# Clear NuGet cache
dotnet nuget locals all --clear

# Restore packages
dotnet restore --force

# Rebuild
dotnet build
```

### Health Check Fails

**Problem**: `/health-check` endpoint returns unhealthy status

**Solutions**:
- Check MongoDB connection is configured correctly
- Verify MongoDB is accessible from the application
- Review application logs for specific error messages
- Test MongoDB connection independently using `mongosh`

### User Secrets Not Loading

**Problem**: Configuration values from user secrets not being read

**Solutions**:
```bash
# Verify user secrets are set
dotnet user-secrets list

# Ensure you're in the correct project directory (OpenReferralApi/)
cd OpenReferralApi
dotnet user-secrets list

# Re-initialize if needed
dotnet user-secrets init
```

### Certificate/SSL Issues

**Problem**: SSL certificate validation errors when calling external APIs

**Note**: The application is configured to accept all certificates in development for testing purposes. This is handled by the `HttpClientHandler` configuration in `Program.cs`. For production, proper certificate validation should be implemented.

## Next Steps

Now that you have the development environment set up:

1. **Explore the API**: Visit http://localhost:6969 to see the Swagger UI
2. **Read the Documentation**: Check out the other docs in the `/Docs` folder
   - [Validator Documentation](Validator.md)
   - [Dashboard Documentation](Dashboard.md)
   - [Test Profiles](TestProfiles.md)
3. **Run Tests**: Familiarize yourself with the test suite
4. **Make Changes**: Start contributing!

## Development Tips

### Hot Reload

.NET 9.0 supports hot reload. When running with `dotnet watch`, changes to C# files will automatically reload:

```bash
dotnet watch run
```

### Database Debugging

Use MongoDB Compass (GUI) to inspect your local database:
- Download: https://www.mongodb.com/products/compass
- Connect to: `mongodb://localhost:27017`

### API Testing

Besides Swagger UI, you can use:
- **curl**: Command-line HTTP requests
- **Postman**: GUI-based API testing
- **HTTPie**: User-friendly curl alternative
- **OpenReferralApi.http**: VS Code REST Client file in the project

Example using curl:
```bash
# Test health endpoint
curl http://localhost:6969/health-check

# Validate an API endpoint
curl -X POST http://localhost:6969/api/validate \
  -H "Content-Type: application/json" \
  -d '{"url": "https://example.com/api", "version": "3.0"}'
```

---

**Questions or Issues?**

If you encounter problems not covered in this guide:
- Check existing [GitHub Issues](https://github.com/tpximpact/OpenReferralApi/issues)
- Create a new issue with detailed information about your environment and the problem
- Visit the [Open Referral community forum](https://forum.openreferral.org/)

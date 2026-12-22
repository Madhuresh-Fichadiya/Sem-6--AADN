# Practical 0: Project Setup and Understanding Concept.md

## 1. Conceptual & Architectural Diagrams

### 1: Why Database-per-Service? (Monolith vs. Microservices)

In a traditional monolith, all modules share a single database. In our **Database-per-Service** architecture, each microservice owns its private SQL Server database, preventing tight schema coupling.

```mermaid
flowchart TB
    subgraph Monolith["❌ Traditional Monolith (Shared DB)"]
        M_App["Single Web Application<br/>(Catalog + Orders)"] --> M_DB[("Single Shared SQL DB<br/>(Tightly Coupled Tables)")]
    end

    subgraph Microservices["✅ Database-per-Service Architecture (Our Lab Setup)"]
        C_API["Catalog.API<br/>(https://localhost:7001)"] --> C_DB[("CatalogDb<br/>(Products)")]
        O_API["Order.API<br/>(https://localhost:7002)"] --> O_DB[("OrderDb<br/>(Orders, OrderDetails)")]
        O_API -. "HTTP API Calls Only<br/>(No Direct DB Access)" .-> C_API
    end
```

### 2: Local Runtime & Port Isolation Architecture

Each project runs as an independent OS process with its own Kestrel web server, fixed port binding, and isolated `appsettings.json` connection string.

```mermaid
flowchart LR
    Dev["Client / Browser / Swagger UI / Scalar"]
    
    subgraph Process1["Process 1: Catalog.API"]
        P1_Port["Kestrel Server<br/>HTTPS: 7001 | HTTP: 5001"]
        P1_Cfg["appsettings.json<br/>CatalogConnection"]
        P1_Port --- P1_Cfg
    end

    subgraph Process2["Process 2: Order.API"]
        P2_Port["Kestrel Server<br/>HTTPS: 7002 | HTTP: 5002"]
        P2_Cfg["appsettings.json<br/>OrderConnection"]
        P2_Port --- P2_Cfg
    end

    subgraph SQL["SQL Server Instance"]
        DB1[("CatalogDb")]
        DB2[("OrderDb")]
    end

    Dev -- "https://localhost:7001/swagger" --> P1_Port
    Dev -- "https://localhost:7002/swagger" --> P2_Port
    P1_Cfg --> DB1
    P2_Cfg --> DB2
```

### 3: Solution & Layered Folder Structure: Create Web API Project and Develop 2 API Projects with given folder structure

Each microservice uses a clean, standard folder structure inside a single Web API project:

```text
ECommercePlatform/
├── ECommercePlatform.sln                <-- Master Solution File
│
├── Catalog.API/                         <-- Microservice 1 (Port 7001)
│   ├── Controllers/                     <-- REST API Endpoints
│   ├── Data/                            <-- CatalogDbContext (EF Core)
│   ├── DTOs/                            <-- Data Transfer Objects
│   ├── Models/                          <-- Entity Classes (Product)
│   ├── Properties/
│   │   └── launchSettings.json          <-- Port 7001 / 5001 Config
│   ├── appsettings.json                 <-- CatalogDb Connection String
│   └── Program.cs                       <-- DI & Middleware Pipeline
│
└── Order.API/                           <-- Microservice 2 (Port 7002)
    ├── Controllers/                     <-- REST API Endpoints
    ├── Data/                            <-- OrderDbContext (EF Core)
    ├── DTOs/                            <-- Data Transfer Objects
    ├── Models/                          <-- Entity Classes (Order, OrderDetail)
    ├── Services/                        <-- HTTP Clients & Business Logic
    ├── Properties/
    │   └── launchSettings.json          <-- Port 7002 / 5002 Config
    ├── appsettings.json                 <-- OrderDb Connection String
    └── Program.cs                       <-- DI & Middleware Pipeline
```

## 4. Install Required packages
- Microsoft.EntityFrameworkCore.SqlServer
- Microsoft.EntityFrameworkCore.Tools
- Scalar.AspNetCore

## 5: Configure Fixed Local Ports (`launchSettings.json`)

**Open `launchSettings.json` and enable launchBrowser to true and set launchUrl as scalar in both the projects**

```json
{
  "$schema": "https://json.schemastore.org/launchsettings.json",
  "profiles": {
    "http": {
      "commandName": "Project",
      "dotnetRunMessages": true,
      **"launchBrowser": true,**
      **"launchUrl": "scalar",**
      "applicationUrl": "http://localhost:5001",
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
    },
    "https": {
      "commandName": "Project",
      "dotnetRunMessages": true,
      **"launchBrowser": true,**
      **"launchUrl": "scalar",**
      "applicationUrl": "https://localhost:7001;http://localhost:5001",
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
    }
  }
}
```

## 6: Configure Isolated Connection Strings (`appsettings.json`)

**1. Update `Catalog.API/appsettings.json`:**

```json
{
  "ConnectionStrings": {
    "CatalogConnection": "Server=localhost\\SQLEXPRESS;Database=CatalogDb;Trusted_Connection=True;TrustServerCertificate=True;"
  },
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*"
}
```

**2. Update `Order.API/appsettings.json`:**

```json
{
  "ConnectionStrings": {
    "OrderConnection": "Server=localhost\\SQLEXPRESS;Database=OrderDb;Trusted_Connection=True;TrustServerCertificate=True;"
  },
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*"
}
```

## 7: Configure Scalar & Service Status Endpoint (`Program.cs`)

Update `Program.cs` in both projects so Swagger loads in Development mode and a root health endpoint (`GET /`) confirms which service and database are configured.

**1. Update `Catalog.API/Program.cs`:**

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

var app = builder.Build();

if (app.Environment.IsDevelopment())
{
    app.MapOpenApi();
    app.MapScalarApiReference();
}

app.UseHttpsRedirection();
app.UseAuthorization();
app.MapControllers();

app.MapGet("/", () => Results.Ok(new
{
    Service = "Catalog.API",
    Framework = ".NET 10.0",
    Database = "CatalogDb",
    Status = "Running"
}));

app.Run();
```

**2. Update `Order.API/Program.cs`:**

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

var app = builder.Build();

if (app.Environment.IsDevelopment())
{
    app.MapOpenApi();
    app.MapScalarApiReference();
}

app.UseHttpsRedirection();
app.UseAuthorization();
app.MapControllers();

app.MapGet("/", () => Results.Ok(new
{
    Service = "Order.API",
    Framework = ".NET 10.0",
    Database = "OrderDb",
    Status = "Running"
}));

app.Run();
```

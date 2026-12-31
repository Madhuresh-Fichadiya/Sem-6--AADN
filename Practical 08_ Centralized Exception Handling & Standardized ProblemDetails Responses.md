# Practical 8: Centralized Exception Handling & Standardized ProblemDetails Responses

## 1. Aim

To eliminate repetitive `try-catch` blocks inside controllers and standardize all API error responses across `Catalog.API` and `Order.API` by implementing:

1. **Custom Domain Exceptions** (`NotFoundException`, `BadRequestException`, `ServiceUnavailableException`) mapped cleanly to semantic HTTP status codes (`404`, `400`, `503`).
2. **Centralized Global Exception Handler (`IExceptionHandler`):** Catching unhandled and domain exceptions in a single pipeline component.
3. **RFC 9457 Standardized `ProblemDetails` Responses:** Returning consistent JSON error envelopes containing `type`, `title`, `status`, `detail`, `instance`, and a unique `traceId` for production diagnostics.

## 2. Conceptual & Architectural Diagrams

### Why Do We Need RFC 7807 / 9457 `ProblemDetails` Responses?

In a microservices architecture, different teams or services often return inconsistent error formats when something goes wrong:
* `Catalog.API` might return `{ "error": "Product not found" }`
* `Order.API` might return `{ "message": "Invalid quantity", "code": 400 }`
* ASP.NET Core Model Binding returns `{ "errors": { "Price": ["Required"] } }`

Without a unified error contract, frontend applications, API Gateways, and downstream services must write custom parsing logic for every microservice.
```mermaid
flowchart TB
    subgraph Before["❌ Before: Fragmented Microservice Error Responses"]
        direction LR
        S1["Catalog.API<br/>{ 'error': 'Not found' }"]
        S2["Order.API<br/>{ 'msg': 'Bad qty', 'code': 400 }"]
        S3["ASP.NET Validation<br/>{ 'errors': { 'Price': [...] } }"]
    end

    subgraph After["✅ After: Unified RFC 7807 / 9457 ProblemDetails (application/problem+json)"]
        direction TB
        Core["Standard RFC Fields:<br/>• type: 'https://tools.ietf.org/html/rfc9110#section-15.5.5'<br/>• title: 'Resource Not Found'<br/>• status: 404<br/>• detail: 'Product with ID 2 was not found.'<br/>• instance: 'GET /api/products/2'"]
        Ext["Custom Diagnostic Extensions:<br/>• traceId: '00-cca53152a8e6ccde...'<br/>• service: 'Catalog.API' / 'Order.API'"]
        Core --- Ext
    end

    Client["Frontend App / API Gateway / Downstream Microservice<br/>(Single Unified Error Parser)"]

    Before -. "Brittle Custom Parsing" .-> Client
    After == "Consistent Contract" ==> Client
```

**RFC 7807 (superseded by RFC 9457) `ProblemDetails`** solves this by enforcing a **single, machine-readable JSON contract** (`application/problem+json`) across all services:

| Field | Purpose |
| :--- | :--- |
| **`type`** | A URI identifying the error category so clients can programmatically handle error classes without fragile string matching. |
| **`title`** | A short, human-readable summary of the error type that remains constant for the same problem category. |
| **`status`** | The HTTP status code (`400`, `404`, `503`), duplicated in the JSON body so proxies, gateways, and clients can inspect it easily. |
| **`detail`** | A human-readable explanation specific to *this* occurrence (e.g., `"Product with ID 2 was not found."`). |
| **`instance`** | The exact endpoint path (`GET /api/products/2`) that triggered the error. |
| **Extensions (`traceId`, `service`)** | Custom diagnostic metadata used to correlate a client's error response with server logs across multiple microservices. |

### 3: Centralized `IExceptionHandler` Pipeline

Instead of wrapping every controller action in `try-catch` blocks and returning ad-hoc anonymous objects (`new { Message = "..." }`), controllers simply throw typed domain exceptions. ASP.NET Core's `UseExceptionHandler()` middleware intercepts the exception and delegates formatting to our `GlobalExceptionHandler` (`IExceptionHandler`), returning a uniform RFC 9457 `ProblemDetails` JSON payload.

```mermaid
flowchart LR

    Req["HTTP Request"] --> MW["app.UseExceptionHandler()<br/>(ASP.NET Core Middleware)"]
    MW --> Ctrl["Controller Action<br/>(Products / Orders)"]
    Ctrl -- "Normal Execution" --> Ok["HTTP 200 / 201 JSON"]
    Ctrl -- "Throws Exception<br/>(NotFound / BadRequest / HttpRequest / Unhandled)" --> Handler["GlobalExceptionHandler : IExceptionHandler"]
    Handler -- "Maps Status Code & Logs Error" --> PD["IProblemDetailsService<br/>(RFC 9457 ProblemDetails JSON + traceId)"]
    PD --> Client["Client / Swagger UI<br/>(HTTP 400 / 404 / 503 / 500)"]

```

### 2: Exception-to-HTTP Status Code Mapping Strategy

| Exception Type | HTTP Status Code | RFC Title | Use Case in E-Commerce APIs |
| :--- | :--- | :--- | :--- |
| `BadRequestException` | `400 Bad Request` | Bad Request | Insufficient stock, invalid product reference, or validation failure |
| `NotFoundException` | `404 Not Found` | Resource Not Found | Product ID or Order ID does not exist in SQL Server |
| `HttpRequestException` / `ServiceUnavailableException` | `503 Service Unavailable` | Downstream Service Unavailable | `Order.API` cannot reach `Catalog.API` over HTTP |
| `Exception` (Fallback) | `500 Internal Server Error` | Internal Server Error | Unhandled database or runtime failure (stack trace hidden in Production) |

## 2. Step-by-Step Lab Execution

### PART A: `Catalog.API` — Custom Exceptions & `GlobalExceptionHandler`

### Step 1: Create Custom Exception Classes in `Catalog.API/Exceptions/` folder

Create a new folder `Catalog.API/Exceptions/` and add `AppExceptions.cs`:

```csharp
namespace Catalog.API.Exceptions;

public class NotFoundException : Exception
{
    public NotFoundException(string message) : base(message)
    {
    }
}

public class BadRequestException : Exception
{
    public BadRequestException(string message) : base(message)
    {
    }
}
```

### Step 2: Implement `GlobalExceptionHandler.cs` in `Catalog.API/Exceptions/` folder

Inside `Catalog.API/Exceptions/`, create `GlobalExceptionHandler.cs` implementing `IExceptionHandler` interface and `IProblemDetailsService`:

```csharp
using Microsoft.AspNetCore.Diagnostics;
using Microsoft.AspNetCore.Mvc;

namespace Catalog.API.Exceptions;

public class GlobalExceptionHandler : IExceptionHandler
{
    private readonly ILogger<GlobalExceptionHandler> _logger;
    private readonly IProblemDetailsService _problemDetailsService;
    private readonly IHostEnvironment _env;

    public GlobalExceptionHandler(
        ILogger<GlobalExceptionHandler> logger,
        IProblemDetailsService problemDetailsService,
        IHostEnvironment env)
    {
        _logger = logger;
        _problemDetailsService = problemDetailsService;
        _env = env;
    }

    public async ValueTask<bool> TryHandleAsync(
        HttpContext httpContext,
        Exception exception,
        CancellationToken cancellationToken)
    {
        _logger.LogError(
            exception,
            "Unhandled exception occurred while processing {Method} {Path}. TraceId: {TraceId}",
            httpContext.Request.Method,
            httpContext.Request.Path,
            httpContext.TraceIdentifier);

        var (statusCode, title, detail) = exception switch
        {
            NotFoundException notFound => (
                StatusCodes.Status404NotFound,
                "Resource Not Found",
                notFound.Message),

            BadRequestException badRequest => (
                StatusCodes.Status400BadRequest,
                "Bad Request",
                badRequest.Message),

            _ => (
                StatusCodes.Status500InternalServerError,
                "Internal Server Error",
                _env.IsDevelopment()
                    ? exception.Message
                    : "An unexpected error occurred. Please contact support with the traceId.")
        };

        httpContext.Response.StatusCode = statusCode;

        var problemDetails = new ProblemDetails
        {
            Status = statusCode,
            Title = title,
            Detail = detail,
            Instance = $"{httpContext.Request.Method} {httpContext.Request.Path}"
        };

        problemDetails.Extensions["traceId"] = httpContext.TraceIdentifier;
        problemDetails.Extensions["service"] = "Catalog.API";

        return await _problemDetailsService.TryWriteAsync(new ProblemDetailsContext
        {
            HttpContext = httpContext,
            ProblemDetails = problemDetails,
            Exception = exception
        });
    }
}
```

### Step 3: Register `ProblemDetails` and `GlobalExceptionHandler` in `Catalog.API/Program.cs`

Open `Catalog.API/Program.cs` and register `AddProblemDetails()` and `AddExceptionHandler<GlobalExceptionHandler>()`, then activate `app.UseExceptionHandler()` at the top of the middleware pipeline:

```csharp
...
var builder = WebApplication.CreateBuilder(args);
...
// Register Standardized ProblemDetails & Centralized Exception Handler
builder.Services.AddProblemDetails();
builder.Services.AddExceptionHandler<GlobalExceptionHandler>();
...
var app = builder.Build();
// Call UseExceptionHandler() FIRST in the pipeline — BEFORE IsDevelopment() / MapOpenApi / Scalar!
app.UseExceptionHandler();
...
app.Run();
```

### Step 4: Refactor `Catalog.API/Controllers/ProductsController.cs` to Throw Domain Exceptions

Replace `Catalog.API/Controllers/ProductsController.cs` so `GetProductById`, `UpdateProduct`, and `DeleteProduct` throw `NotFoundException` instead of manually formatting error responses:

```csharp
using Catalog.API.Data;
using Catalog.API.DTOs;
using Catalog.API.Exceptions;
using Catalog.API.Models;
using FluentValidation;
using Microsoft.AspNetCore.Mvc;
using Microsoft.EntityFrameworkCore;

namespace Catalog.API.Controllers;

[ApiController]
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    private readonly CatalogDbContext _db;
    private readonly IValidator<ProductDto> _validator;

    public ProductsController(CatalogDbContext db, IValidator<ProductDto> validator)
    {
        _db = db;
        _validator = validator;
    }

    // 1. GET: /api/products?pageNumber=1&pageSize=10
    [HttpGet]
    public async Task<ActionResult<PagedResponse<ProductDto>>> GetAllProducts(
        [FromQuery] int pageNumber = 1,
        [FromQuery] int pageSize = 10)
    {
        pageNumber = pageNumber < 1 ? 1 : pageNumber;
        pageSize = pageSize is < 1 or > 50 ? 10 : pageSize;

        var totalRecords = await _db.Products.CountAsync();
        var products = await _db.Products
            .AsNoTracking()
            .OrderByDescending(p => p.CreatedAt)
            .Skip((pageNumber - 1) * pageSize)
            .Take(pageSize)
            .Select(p => MapToDto(p))
            .ToListAsync();
        
        var response = new PagedResponse<ProductDto>
        {
            PageNumber = pageNumber,
            PageSize = pageSize,
            TotalRecords = totalRecords,
            TotalPages = (int)Math.Ceiling(totalRecords / (double)pageSize),
            Data = products
        };

        return Ok(response);
    }

    // 2. GET: /api/products/{id}
    [HttpGet("{id:int}")]
    public async Task<ActionResult<ProductDto>> GetProductById(int id)
    {
        var product = await _db.Products
            .AsNoTracking()
            .FirstOrDefaultAsync(p => p.Id == id);

        if (product is null)
            throw new NotFoundException($"Product with ID {id} was not found.");

        return Ok(MapToDto(product));
    }

    // 3. POST: /api/products
    [HttpPost]
    public async Task<ActionResult<ProductDto>> CreateProduct([FromBody] ProductDto dto)
    {
        var validationResult = await _validator.ValidateAsync(dto);
        if (!validationResult.IsValid)
        {
            var errors = string.Join(" | ", validationResult.Errors.Select(e => e.ErrorMessage));
            throw new BadRequestException(errors);
        }

        var product = new Product
        {
            Name = dto.Name,
            Description = dto.Description,
            Price = dto.Price,
            StockQuantity = dto.StockQuantity,
            CreatedBy = dto.CreatedBy > 0 ? dto.CreatedBy : 1,
            CreatedAt = DateTime.UtcNow
        };

        _db.Products.Add(product);
        await _db.SaveChangesAsync();

        var resultDto = MapToDto(product);
        return CreatedAtAction(nameof(GetProductById), new { id = resultDto.Id }, resultDto);
    }

    // 4. PUT: /api/products/{id}
    [HttpPut("{id:int}")]
    public async Task<ActionResult<ProductDto>> UpdateProduct(int id, [FromBody] ProductDto dto)
    {
        var validationResult = await _validator.ValidateAsync(dto);
        if (!validationResult.IsValid)
        {
            var errors = string.Join(" | ", validationResult.Errors.Select(e => e.ErrorMessage));
            throw new BadRequestException(errors);
        }

        var product = await _db.Products.FindAsync(id);
        if (product is null)
            throw new NotFoundException($"Product with ID {id} was not found.");

        product.Name = dto.Name;
        product.Description = dto.Description;
        product.Price = dto.Price;
        product.StockQuantity = dto.StockQuantity;
        product.UpdatedBy = dto.UpdatedBy ?? 1;
        product.UpdatedAt = DateTime.UtcNow;

        await _db.SaveChangesAsync();

        return Ok(MapToDto(product));
    }

    // 5. DELETE: /api/products/{id}
    [HttpDelete("{id:int}")]
    public async Task<IActionResult> DeleteProduct(int id)
    {
        var product = await _db.Products.FindAsync(id);
        if (product is null)
            throw new NotFoundException($"Product with ID {id} was not found.");

        _db.Products.Remove(product);
        await _db.SaveChangesAsync();

        return NoContent();
    }

    private static ProductDto MapToDto(Product p) => new()
    {
        //No Changes
    };
}
```

---

### PART B: `Order.API` — Removing Controller `try-catch` via `GlobalExceptionHandler`

### Step 5: Create Custom Exceptions & `GlobalExceptionHandler` in `Order.API/Exceptions/`

Create a new folder `Order.API/Exceptions/` and add two files.

**1. `Order.API/Exceptions/AppExceptions.cs`:**

```csharp
namespace Order.API.Exceptions;

public class NotFoundException : Exception
{
    public NotFoundException(string message) : base(message)
    {
    }
}

public class BadRequestException : Exception
{
    public BadRequestException(string message) : base(message)
    {
    }
}

public class ServiceUnavailableException : Exception
{
    public ServiceUnavailableException(string message) : base(message)
    {
    }
}
```

**2. `Order.API/Exceptions/GlobalExceptionHandler.cs`:**

Notice how `HttpRequestException` (thrown automatically when `Catalog.API` is offline or unreachable) is intercepted centrally here and converted into an RFC 9457 `503 Service Unavailable` `ProblemDetails` response—eliminating the `try-catch` block from `OrdersController`!

```csharp
using Microsoft.AspNetCore.Diagnostics;
using Microsoft.AspNetCore.Mvc;

namespace Order.API.Exceptions;

public class GlobalExceptionHandler : IExceptionHandler
{
    private readonly ILogger<GlobalExceptionHandler> _logger;
    private readonly IProblemDetailsService _problemDetailsService;
    private readonly IHostEnvironment _env;

    public GlobalExceptionHandler(
        ILogger<GlobalExceptionHandler> logger,
        IProblemDetailsService problemDetailsService,
        IHostEnvironment env)
    {
        _logger = logger;
        _problemDetailsService = problemDetailsService;
        _env = env;
    }

    public async ValueTask<bool> TryHandleAsync(
        HttpContext httpContext,
        Exception exception,
        CancellationToken cancellationToken)
    {
        _logger.LogError(
            exception,
            "Unhandled exception occurred while processing {Method} {Path}. TraceId: {TraceId}",
            httpContext.Request.Method,
            httpContext.Request.Path,
            httpContext.TraceIdentifier);

        var (statusCode, title, detail) = exception switch
        {
            NotFoundException notFound => (
                StatusCodes.Status404NotFound,
                "Resource Not Found",
                notFound.Message),

            BadRequestException badRequest => (
                StatusCodes.Status400BadRequest,
                "Bad Request",
                badRequest.Message),

            ServiceUnavailableException or HttpRequestException or TaskCanceledException => (
                StatusCodes.Status503ServiceUnavailable,
                "Downstream Service Unavailable",
                "Catalog service is currently unreachable or timed out. Please try again later."),

            _ => (
                StatusCodes.Status500InternalServerError,
                "Internal Server Error",
                _env.IsDevelopment()
                    ? exception.Message
                    : "An unexpected error occurred. Please contact support with the traceId.")
        };

        httpContext.Response.StatusCode = statusCode;

        var problemDetails = new ProblemDetails
        {
            Status = statusCode,
            Title = title,
            Detail = detail,
            Instance = $"{httpContext.Request.Method} {httpContext.Request.Path}"
        };

        problemDetails.Extensions["traceId"] = httpContext.TraceIdentifier;
        problemDetails.Extensions["service"] = "Order.API";

        return await _problemDetailsService.TryWriteAsync(new ProblemDetailsContext
        {
            HttpContext = httpContext,
            ProblemDetails = problemDetails,
            Exception = exception
        });
    }
}
```

### Step 6: Register `ProblemDetails` and `GlobalExceptionHandler` in `Order.API/Program.cs`

Open `Order.API/Program.cs` and update it as follows:

```csharp
var builder = WebApplication.CreateBuilder(args);
...
// Register Standardized ProblemDetails & Centralized Exception Handler
builder.Services.AddProblemDetails();
builder.Services.AddExceptionHandler<GlobalExceptionHandler>();
...
var app = builder.Build();

// Global Exception Handling Middleware (Must be registered early in pipeline)
app.UseExceptionHandler();

...

app.Run();
```

### Step 7: Refactor `Order.API/Controllers/OrdersController.cs` (Zero `try-catch` Blocks!)

Notice how clean `OrdersController.cs` becomes once exception handling is centralized in `GlobalExceptionHandler`:

```csharp
using FluentValidation;
using Microsoft.AspNetCore.Mvc;
using Microsoft.EntityFrameworkCore;
using Order.API.Data;
using Order.API.DTOs;
using Order.API.Exceptions;
using Order.API.Models;
using Order.API.Services;

namespace Order.API.Controllers;

[ApiController]
[Route("api/[controller]")]
public class OrdersController : ControllerBase
{
    private readonly OrderDbContext _db;
    private readonly ICatalogClient _catalogClient;
    private readonly IValidator<OrderDto> _validator;

    public OrdersController(
        OrderDbContext db,
        ICatalogClient catalogClient,
        IValidator<OrderDto> validator)
    {
        _db = db;
        _catalogClient = catalogClient;
        _validator = validator;
    }

    // 1. GET: /api/orders?pageNumber=1&pageSize=10
    [HttpGet]
    public async Task<ActionResult<PagedResponse<OrderDto>>> GetAllOrders(
        [FromQuery] int pageNumber = 1,
        [FromQuery] int pageSize = 10)
    {
        pageNumber = pageNumber < 1 ? 1 : pageNumber;
        pageSize = pageSize is < 1 or > 50 ? 10 : pageSize;

        var totalRecords = await _db.Orders.CountAsync();
        var orders = await _db.Orders
            .AsNoTracking()
            .Include(o => o.OrderDetails)
            .OrderByDescending(o => o.CreatedAt)
            .Skip((pageNumber - 1) * pageSize)
            .Take(pageSize)
            .Select(o => MapToDto(o))
            .ToListAsync();

        var response = new PagedResponse<OrderDto>
        {
            PageNumber = pageNumber,
            PageSize = pageSize,
            TotalRecords = totalRecords,
            TotalPages = (int)Math.Ceiling(totalRecords / (double)pageSize),
            Data = orders
        };

        return Ok(response);
    }

    // 2. GET: /api/orders/{id}
    [HttpGet("{id:int}")]
    public async Task<ActionResult<OrderDto>> GetOrderById(int id)
    {
        var order = await _db.Orders
            .AsNoTracking()
            .Include(o => o.OrderDetails)
            .FirstOrDefaultAsync(o => o.Id == id);

        if (order is null)
            throw new NotFoundException($"Order with ID {id} was not found.");

        return Ok(MapToDto(order));
    }

    // 3. POST: /api/orders (Clean business logic — exceptions handled globally!)
    [HttpPost]
    public async Task<ActionResult<OrderDto>> PlaceOrder([FromBody] OrderDto dto)
    {
        var validationResult = await _validator.ValidateAsync(dto);
        if (!validationResult.IsValid)
        {
            var errors = string.Join(" | ", validationResult.Errors.Select(e => e.ErrorMessage));
            throw new BadRequestException(errors);
        }

        var orderDetails = new List<OrderDetail>();

        foreach (var item in dto.OrderDetails)
        {
            var catalogProduct = await _catalogClient.GetProductByIdAsync(item.ProductId);

            if (catalogProduct is null)
                throw new BadRequestException($"Product with ID {item.ProductId} does not exist in Catalog.");

            if (catalogProduct.StockQuantity < item.Quantity)
                throw new BadRequestException(
                    $"Insufficient stock for '{catalogProduct.Name}'. Available: {catalogProduct.StockQuantity}, Requested: {item.Quantity}.");

            orderDetails.Add(new OrderDetail
            {
                ProductId = catalogProduct.Id,
                ProductName = catalogProduct.Name,
                UnitPrice = catalogProduct.Price,
                Quantity = item.Quantity
            });
        }

        var order = new Order
        {
            UserId = dto.UserId,
            Status = "Pending",
            InvoiceUrl = null,
            CreatedAt = DateTime.UtcNow,
            OrderDetails = orderDetails,
            TotalAmount = orderDetails.Sum(d => d.UnitPrice * d.Quantity)
        };

        _db.Orders.Add(order);
        await _db.SaveChangesAsync();

        var resultDto = MapToDto(order);
        return CreatedAtAction(nameof(GetOrderById), new { id = resultDto.Id }, resultDto);
    }

    private static OrderDto MapToDto(Order o) => new()
    {
        //No Changes
    };
}
```

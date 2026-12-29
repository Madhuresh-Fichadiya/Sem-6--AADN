# Practical 7: Synchronous Inter-Service Communication via `HttpClient`

## 1. Aim

To implement **synchronous inter-service communication** between `Order.API` and `Catalog.API` using `IHttpClientFactory` (Typed `HttpClient`), ensuring that `Order.API` validates product existence, checks real-time `StockQuantity`, and fetches authoritative prices directly from `Catalog.API` before persisting an order in `OrderDb`.

## 2. Conceptual & Architectural Diagrams

### 1: Synchronous Order Validation Flow (`Order.API` $\rightarrow$ `Catalog.API`)

In Practical 5, clients submitted `ProductName` and `UnitPrice` directly inside `OrderDto`. In Practical 6, clients submit **only** `UserId`, `ProductId`, and `Quantity`. `Order.API` calls `Catalog.API` over HTTPS to fetch the real product name, authoritative price, and live stock count.

```mermaid
sequenceDiagram
    actor Client as Client / Swagger UI
    participant OrderAPI as Order.API (Port 7002)
    participant CatalogAPI as Catalog.API (Port 7001)
    participant CatalogDB as SQL Server (CatalogDb)
    participant OrderDB as SQL Server (OrderDb)

    Client->>OrderAPI: POST /api/orders (OrderDto with ProductId & Quantity)
    OrderAPI->>OrderAPI: Validate OrderDto via FluentValidation
    
    loop For each item in dto.OrderDetails
        OrderAPI->>CatalogAPI: GET https://localhost:7001/api/products/{productId}
        CatalogAPI->>CatalogDB: SELECT * FROM Products WHERE Id = {productId}
        CatalogDB-->>CatalogAPI: ProductDto { Id, Name, Price, StockQuantity }
        CatalogAPI-->>OrderAPI: HTTP 200 OK (ProductDto JSON)
        OrderAPI->>OrderAPI: Check Exists & StockQuantity >= Quantity
    end

    OrderAPI->>OrderAPI: Compute TotalAmount = SUM(UnitPrice * Quantity)
    OrderAPI->>OrderDB: INSERT INTO Orders & OrderDetails
    OrderDB-->>OrderAPI: Saved Order (Id = 1)
    OrderAPI-->>Client: HTTP 201 Created (OrderDto JSON)
```

### 2: Typed `HttpClient` Lifecycle (`IHttpClientFactory`)

Instantiating `new HttpClient()` per request leads to **socket exhaustion** under heavy traffic. Registering `AddHttpClient<ICatalogClient, CatalogClient>()` lets ASP.NET Core pool underlying `HttpMessageHandler` connections cleanly and inject a pre-configured `HttpClient` via Dependency Injection.

```mermaid
flowchart LR
    DI["ASP.NET Core DI Container<br/>(AddHttpClient)"]
    Pool["HttpMessageHandler Pool<br/>(Prevents Socket Exhaustion)"]
    Typed["CatalogClient : ICatalogClient<br/>(BaseAddress: https://localhost:7001)"]
    Ctrl["OrdersController"]
    Remote["Catalog.API<br/>(/api/products/{id})"]

    DI -- "Manages Lifecycle" --> Pool
    Pool -- "Injects HttpClient" --> Typed
    Ctrl -- "Calls GetProductByIdAsync(id)" --> Typed
    Typed -- "HTTPS GET" --> Remote
```

## 3. Step-by-Step Lab Execution

### Step 1: Configure `CatalogApi` Base URL in `Order.API/appsettings.json`

Never hardcode service URLs in C# code. Open `Order.API/appsettings.json` and add the `ServiceUrls` section:

```json
{
  "ConnectionStrings": {
    "OrderConnection": "Server=(localdb)\\mssqllocaldb;Database=OrderDb;Trusted_Connection=True;TrustServerCertificate=True;"
  },
  "ServiceUrls": {
    "CatalogApi": "https://localhost:7001"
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

### Step 2: Add `ProductCatalogDto` to `Order.API/DTOs/OrderDto.cs`

Open `Order.API/DTOs/OrderDto.cs` and add `ProductCatalogDto` to deserialize responses from `Catalog.API`:

```csharp
namespace Order.API.DTOs;

public class OrderDto
{
    public int Id { get; set; }
    public int UserId { get; set; }
    public decimal TotalAmount { get; set; }
    public string Status { get; set; } = "Pending";
    public string? InvoiceUrl { get; set; }
    public DateTime CreatedAt { get; set; }
    public List<OrderDetailDto> OrderDetails { get; set; } = new();
}

public class OrderDetailDto
{
    public int Id { get; set; }
    public int OrderId { get; set; }
    public int ProductId { get; set; }
    public string ProductName { get; set; } = string.Empty;
    public decimal UnitPrice { get; set; }
    public int Quantity { get; set; }
}

// Mirrors ProductDto returned by Catalog.API (GET /api/products/{id})
public class ProductCatalogDto
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }
    public int StockQuantity { get; set; }
}
```

### Step 3: Create the Typed `HttpClient` Service (`ICatalogClient` & `CatalogClient`)

Inside `Order.API/Services/`, create two files to encapsulate HTTP calls to `Catalog.API`.

**1. `Order.API/Services/ICatalogClient.cs`:**

```csharp
using Order.API.DTOs;

namespace Order.API.Services;

public interface ICatalogClient
{
    Task<ProductCatalogDto?> GetProductByIdAsync(int productId);
}
```

**2. `Order.API/Services/CatalogClient.cs`:**

```csharp
using System.Net;
using System.Net.Http.Json;
using Order.API.DTOs;

namespace Order.API.Services;

public class CatalogClient : ICatalogClient
{
    private readonly HttpClient _httpClient;

    public CatalogClient(HttpClient httpClient)
    {
        _httpClient = httpClient;
    }

    public async Task<ProductCatalogDto?> GetProductByIdAsync(int productId)
    {
        var response = await _httpClient.GetAsync($"/api/products/{productId}");

        if (response.StatusCode == HttpStatusCode.NotFound)
            return null;

        response.EnsureSuccessStatusCode();

        return await response.Content.ReadFromJsonAsync<ProductCatalogDto>();
    }
}
```

### Step 4: Update `Order.API/Validators/OrderDtoValidator.cs`

Because `ProductName` and `UnitPrice` are now fetched directly from `Catalog.API`, update `OrderDtoValidator.cs` so clients only supply `ProductId` and `Quantity`:

```csharp
using FluentValidation;
using Order.API.DTOs;

namespace Order.API.Validators;

public class OrderDtoValidator : AbstractValidator<OrderDto>
{
    public OrderDtoValidator()
    {
        RuleFor(o => o.UserId)
            .GreaterThan(0).WithMessage("A valid UserId is required.");

        RuleFor(o => o.OrderDetails)
            .NotEmpty().WithMessage("An order must contain at least one line item.");

        RuleForEach(o => o.OrderDetails).ChildRules(item =>
        {
            item.RuleFor(i => i.ProductId)
                .GreaterThan(0).WithMessage("ProductId must be greater than zero.");

            item.RuleFor(i => i.Quantity)
                .InclusiveBetween(1, 100).WithMessage("Quantity must be between 1 and 100.");
        });
    }
}
```

### Step 5: Register the Typed `HttpClient` in `Order.API/Program.cs`

Open `Order.API/Program.cs` and register `ICatalogClient` via `AddHttpClient`:

```csharp
...
var builder = WebApplication.CreateBuilder(args);
...
// Register Typed HttpClient for Catalog.API
var catalogBaseUrl = builder.Configuration["ServiceUrls:CatalogApi"]
    ?? throw new InvalidOperationException("CatalogApi URL is missing in configuration.");

builder.Services.AddHttpClient<ICatalogClient, CatalogClient>(client =>
{
    client.BaseAddress = new Uri(catalogBaseUrl);
    client.Timeout = TimeSpan.FromSeconds(10);
});

var app = builder.Build();
...
app.Run();
```

### Step 6: Update `OrdersController.cs` to Validate Items Against `Catalog.API`

Change `Order.API/Controllers/OrdersController.cs` with the following implementation:

```csharp
using FluentValidation;
using Microsoft.AspNetCore.Mvc;
using Microsoft.EntityFrameworkCore;
using Order.API.Data;
using Order.API.DTOs;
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
    public async Task<ActionResult<PagedResponse<OrderDto>>> GetAllOrders()
    {
        //No Changes
    }

    // 2. GET: /api/orders/{id}
    [HttpGet("{id:int}")]
    public async Task<ActionResult<OrderDto>> GetOrderById(int id)
    {
        //No Changes
    }

    // 3. POST: /api/orders **(Fetch real ProductName & UnitPrice from Catalog.API)**
    [HttpPost]
    public async Task<ActionResult<OrderDto>> PlaceOrder([FromBody] OrderDto dto)
    {
        var validationResult = await _validator.ValidateAsync(dto);
        if (!validationResult.IsValid)
            return BadRequest(validationResult.Errors.Select(e => new { e.PropertyName, e.ErrorMessage }));

        var orderDetails = new List<OrderDetail>();

        try
        {
            foreach (var item in dto.OrderDetails)
            {
                // Synchronous HTTP call to Catalog.API
                var catalogProduct = await _catalogClient.GetProductByIdAsync(item.ProductId);

                if (catalogProduct is null)
                {
                    return BadRequest(new
                    {
                        Message = $"Product with ID {item.ProductId} does not exist in Catalog."
                    });
                }

                if (catalogProduct.StockQuantity < item.Quantity)
                {
                    return BadRequest(new
                    {
                        Message = $"Insufficient stock for '{catalogProduct.Name}'. Available: {catalogProduct.StockQuantity}, Requested: {item.Quantity}."
                    });
                }

                // Store authoritative snapshot from Catalog.API into OrderDetails
                orderDetails.Add(new OrderDetail
                {
                    ProductId = catalogProduct.Id,
                    ProductName = catalogProduct.Name,
                    UnitPrice = catalogProduct.Price,
                    Quantity = item.Quantity
                });
            }
        }
        catch (HttpRequestException ex)
        {
            return StatusCode(StatusCodes.Status503ServiceUnavailable, new
            {
                Message = "Catalog service is currently unreachable. Please try again later.",
                Detail = ex.Message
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

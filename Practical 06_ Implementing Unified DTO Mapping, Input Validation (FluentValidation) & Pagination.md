# Practical 6: Implementing Unified DTO Mapping, Input Validation (FluentValidation) & Pagination

## 1. Aim

To decouple internal EF Core database entities from external API contracts across `Catalog.API` and `Order.API` on **.NET 10.0** by implementing:
1. **Single Unified DTOs (`ProductDto`, `OrderDto`, `OrderDetailDto`):** Reusing one clean Data Transfer Object per resource for both incoming HTTP requests and outgoing JSON responses.
2. **Input Validation with FluentValidation:** Enforcing clean, strongly-typed validation rules (`ProductDtoValidator`, `OrderDtoValidator`) without cluttering entity models.
3. **Server-Side Pagination (`PagedResponse<T>`):** Supporting `pageNumber` and `pageSize` query parameters on collection endpoints (`GET /api/products` and `GET /api/orders`).
   
## 2. Conceptual & Architectural Diagrams

### 1: DTO & Validation Request Pipeline

Instead of binding incoming JSON directly to EF Core entities (`Product`, `Order`), controllers accept a unified DTO (`ProductDto` / `OrderDto`), validate it through **FluentValidation**, map it to the database entity, and return the mapped DTO inside a `PagedResponse<T>` or single JSON response.

```mermaid
flowchart LR
    Client["Client / Swagger UI"]
    DTO_In["1. Unified DTO<br/>(ProductDto / OrderDto)"]
    Val["2. FluentValidation<br/>(AbstractValidator<T>)"]
    Ctrl["3. Controller Mapping<br/>(DTO <--> Entity)"]
    DB[("4. EF Core & SQL Server<br/>(CatalogDb / OrderDb)")]
    Resp["5. JSON Response<br/>(ProductDto / PagedResponse<T>)"]

    Client -- "POST / PUT JSON" --> DTO_In
    DTO_In --> Val
    Val -- "❌ Invalid (400 Bad Request)" --> Client
    Val -- "✅ Valid" --> Ctrl
    Ctrl <--> DB
    Ctrl --> Resp
    Resp --> Client
```

### 2: Server-Side Pagination Formula (`Skip` & `Take`)

Fetching 10,000 products in a single `ToListAsync()` call wastes memory and bandwidth. Using LINQ `.Skip((pageNumber - 1) * pageSize).Take(pageSize)` translates directly into SQL Server `OFFSET ... FETCH NEXT` queries.

```mermaid
flowchart LR
    Query["GET /api/products?pageNumber=2&pageSize=5"]
    Calc["Offset Calculation:<br/>Skip = (2 - 1) * 5 = 5 rows<br/>Take = 5 rows"]
    SQL["Generated T-SQL:<br/>SELECT * FROM Products<br/>ORDER BY CreatedAt DESC<br/>OFFSET 5 ROWS FETCH NEXT 5 ROWS ONLY"]
    Envelope["PagedResponse<ProductDto>:<br/>{ pageNumber: 2, pageSize: 5,<br/>totalRecords: 12, totalPages: 3,<br/>data: [ ...5 items... ] }"]

    Query --> Calc --> SQL --> Envelope
```

## 3. Step-by-Step Execution

### Step 1: Install FluentValidation.DependencyInjectionExtensions NuGet Package in Both Services

### PART A: `Catalog.API` — Unified `ProductDto`, Validator & Pagination

### Step 2: Create `PagedResponse.cs` and `ProductDto.cs` in `Catalog.API/DTOs/`

**1. Create `Catalog.API/DTOs/PagedResponse.cs`:**

```csharp
namespace Catalog.API.DTOs;

public class PagedResponse<T>
{
    public int PageNumber { get; set; }
    public int PageSize { get; set; }
    public int TotalRecords { get; set; }
    public int TotalPages { get; set; }
    public IEnumerable<T> Data { get; set; } = Enumerable.Empty<T>();
}
```

**2. Create `Catalog.API/DTOs/ProductDto.cs` (Single DTO for Request & Response):**

```csharp
namespace Catalog.API.DTOs;

public class ProductDto
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public string? Description { get; set; }
    public decimal Price { get; set; }
    public int StockQuantity { get; set; }
    public int CreatedBy { get; set; }
    public DateTime CreatedAt { get; set; }
    public int? UpdatedBy { get; set; }
    public DateTime? UpdatedAt { get; set; }
}
```

### Step 3: Create `ProductDtoValidator.cs` in `Catalog.API/Validators/`

Create a new folder `Catalog.API/Validators/` and add `ProductDtoValidator.cs`:

```csharp
using Catalog.API.DTOs;
using FluentValidation;

namespace Catalog.API.Validators;

public class ProductDtoValidator : AbstractValidator<ProductDto>
{
    public ProductDtoValidator()
    {
        RuleFor(p => p.Name)
            .NotEmpty().WithMessage("Product name is required.")
            .MaximumLength(150).WithMessage("Product name cannot exceed 150 characters.");

        RuleFor(p => p.Description)
            .MaximumLength(500).WithMessage("Description cannot exceed 500 characters.");

        RuleFor(p => p.Price)
            .GreaterThan(0).WithMessage("Price must be greater than zero.");

        RuleFor(p => p.StockQuantity)
            .GreaterThanOrEqualTo(0).WithMessage("Stock quantity cannot be negative.");
    }
}
```

### Step 4: Register FluentValidation & Update `ProductsController.cs`

**1. Open `Catalog.API/Program.cs` and add `AddValidatorsFromAssemblyContaining<Program>()`:**

```csharp
using Catalog.API.Data;
using FluentValidation;
using Microsoft.EntityFrameworkCore;

var builder = WebApplication.CreateBuilder(args);
...
// Register FluentValidation validators automatically
builder.Services.AddValidatorsFromAssemblyContaining<Program>();

builder.Services.AddDbContext<CatalogDbContext>(options =>
    options.UseSqlServer(builder.Configuration.GetConnectionString("CatalogConnection")));

var app = builder.Build();

...

app.Run();
```

**2. Replace `Catalog.API/Controllers/ProductsController.cs`:**

```csharp
using Catalog.API.Data;
using Catalog.API.DTOs;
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
            return NotFound(new { Message = $"Product with ID {id} was not found." });

        return Ok(MapToDto(product));
    }

    // 3. POST: /api/products
    [HttpPost]
    public async Task<ActionResult<ProductDto>> CreateProduct([FromBody] ProductDto dto)
    {
        var validationResult = await _validator.ValidateAsync(dto);
        if (!validationResult.IsValid)
            return BadRequest(validationResult.Errors.Select(e => new { e.PropertyName, e.ErrorMessage }));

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
            return BadRequest(validationResult.Errors.Select(e => new { e.PropertyName, e.ErrorMessage }));

        var product = await _db.Products.FindAsync(id);
        if (product is null)
            return NotFound(new { Message = $"Product with ID {id} was not found." });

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
            return NotFound(new { Message = $"Product with ID {id} was not found." });

        _db.Products.Remove(product);
        await _db.SaveChangesAsync();

        return NoContent();
    }

    private static ProductDto MapToDto(Product p) => new()
    {
        Id = p.Id,
        Name = p.Name,
        Description = p.Description,
        Price = p.Price,
        StockQuantity = p.StockQuantity,
        CreatedBy = p.CreatedBy,
        CreatedAt = p.CreatedAt,
        UpdatedBy = p.UpdatedBy,
        UpdatedAt = p.UpdatedAt
    };
}
```

### PART B: `Order.API` — Unified `OrderDto`, Validator & Pagination

### Step 5: Create `PagedResponse.cs` and `OrderDto.cs` in `Order.API/DTOs/`

**1. Create `Order.API/DTOs/PagedResponse.cs`:**

```csharp
namespace Order.API.DTOs;

public class PagedResponse<T>
{
    public int PageNumber { get; set; }
    public int PageSize { get; set; }
    public int TotalRecords { get; set; }
    public int TotalPages { get; set; }
    public IEnumerable<T> Data { get; set; } = Enumerable.Empty<T>();
}
```

**2. Replace `Order.API/DTOs/OrderDtos.cs` with `Order.API/DTOs/OrderDto.cs`:**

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
```

### Step 6: Create `OrderDtoValidator.cs` in `Order.API/Validators/`

Create `Order.API/Validators/OrderDtoValidator.cs`:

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

            item.RuleFor(i => i.ProductName)
                .NotEmpty().WithMessage("ProductName is required.")
                .MaximumLength(150).WithMessage("ProductName cannot exceed 150 characters.");

            item.RuleFor(i => i.UnitPrice)
                .GreaterThan(0).WithMessage("UnitPrice must be greater than zero.");

            item.RuleFor(i => i.Quantity)
                .InclusiveBetween(1, 100).WithMessage("Quantity must be between 1 and 100.");
        });
    }
}
```

### Step 7: Register FluentValidation & Update `OrdersController.cs`

**1. Open `Order.API/Program.cs` and add `builder.Services.AddValidatorsFromAssemblyContaining<Program>();`:**

```csharp
var builder = WebApplication.CreateBuilder(args);

...
// Register FluentValidation validators automatically
builder.Services.AddValidatorsFromAssemblyContaining<Program>();
...
var app = builder.Build();
...

app.Run();
```

**2. Replace `Order.API/Controllers/OrdersController.cs`:**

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
    private readonly IValidator<OrderDto> _validator;

    public OrdersController(OrderDbContext db, IValidator<OrderDto> validator)
    {
        _db = db;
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
            return NotFound(new { Message = $"Order with ID {id} was not found." });

        return Ok(MapToDto(order));
    }

    // 3. POST: /api/orders
    [HttpPost]
    public async Task<ActionResult<OrderDto>> PlaceOrder([FromBody] OrderDto dto)
    {
        var validationResult = await _validator.ValidateAsync(dto);
        if (!validationResult.IsValid)
            return BadRequest(validationResult.Errors.Select(e => new { e.PropertyName, e.ErrorMessage }));

        var orderDetails = dto.OrderDetails.Select(item => new OrderDetail
        {
            ProductId = item.ProductId,
            ProductName = item.ProductName,
            UnitPrice = item.UnitPrice,
            Quantity = item.Quantity
        }).ToList();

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
        Id = o.Id,
        UserId = o.UserId,
        TotalAmount = o.TotalAmount,
        Status = o.Status,
        InvoiceUrl = o.InvoiceUrl,
        CreatedAt = o.CreatedAt,
        OrderDetails = o.OrderDetails.Select(d => new OrderDetailDto
        {
            Id = d.Id,
            OrderId = d.OrderId,
            ProductId = d.ProductId,
            ProductName = d.ProductName,
            UnitPrice = d.UnitPrice,
            Quantity = d.Quantity
        }).ToList()
    };
}
```

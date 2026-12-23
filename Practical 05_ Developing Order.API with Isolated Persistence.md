# Practical 5: Developing `Order.API` with Isolated Persistence (`Orders` & `OrderDetails`)

## 1. Aim

To build the Order Processing microservice (`Order.API`) with its own dedicated SQL Server database (`OrderDb`) implementing a **Master-Detail relationship** (`Orders` and `OrderDetails`) using Data Annotations, Entity Framework Core Code-First migrations, and RESTful endpoints (`POST`, `GET`), while strictly avoiding cross-database foreign keys.

## 2. Conceptual & Architectural Diagrams

### 1: Database Isolation & Logical vs. Physical Keys

In our **Database-per-Service** architecture, `OrderDb` cannot create physical SQL `FOREIGN KEY` constraints pointing to `CatalogDb.Products` or `IdentityDb.Users`. Instead:

* **Intra-Database Relationship (Physical FK):** `OrderDetails.OrderId` $\rightarrow$ `Orders.Id` (both live inside `OrderDb`).
* **Cross-Database References (Logical `INT`):** `Orders.UserId` and `OrderDetails.ProductId` are stored as plain `INT` values without SQL foreign key constraints.

```mermaid
erDiagram
    ORDERS ||--|{ ORDER_DETAILS : "contains (Physical FK)"
    
    ORDERS {
        int Id PK "IDENTITY(1,1)"
        int UserId "NOT NULL (Logical ref -> IdentityDb.Users)"
        decimal TotalAmount "NOT NULL, decimal(10,2)"
        nvarchar Status "NOT NULL, MAX(20) ('Pending')"
        nvarchar InvoiceUrl "NULL, MAX(250)"
        datetime2 CreatedAt "NOT NULL (UTC)"
    }

    ORDER_DETAILS {
        int Id PK "IDENTITY(1,1)"
        int OrderId FK "NOT NULL -> Orders(Id)"
        int ProductId "NOT NULL (Logical ref -> CatalogDb.Products)"
        nvarchar ProductName "NOT NULL, MAX(150) (Snapshot)"
        decimal UnitPrice "NOT NULL, decimal(10,2) (Snapshot)"
        int Quantity "NOT NULL"
    }
```

### 2: Master-Detail Persistence Flow (`POST /api/orders`)

When a client submits a multi-item order, `Order.API` calculates the grand total, sets the initial status to `"Pending"`, and saves both the parent `Order` and child `OrderDetails` rows inside a single atomic EF Core `SaveChangesAsync()` transaction.

```mermaid
sequenceDiagram
    actor Client as Client / Swagger UI
    participant Ctrl as OrdersController
    participant EF as OrderDbContext
    participant DB as SQL Server (OrderDb)

    Client->>Ctrl: POST /api/orders (UserId + Line Items)
    Ctrl->>Ctrl: Validate items & compute TotalAmount
    Ctrl->>EF: _db.Orders.Add(orderWithDetails)
    EF->>DB: BEGIN TRANSACTION
    EF->>DB: INSERT INTO Orders (...) -> Returns Order.Id
    EF->>DB: INSERT INTO OrderDetails (OrderId, ...)
    EF->>DB: COMMIT TRANSACTION
    DB-->>EF: Saved Entities
    EF-->>Ctrl: Order + OrderDetails
    Ctrl-->>Client: HTTP 201 Created (Location: /api/orders/{id})
```

### 3: Eager Loading Navigation Properties (`.Include()`)

By default, Entity Framework Core does **not** load child collections (`OrderDetails`) when querying `Orders`. Calling `.Include(o => o.OrderDetails)` generates a SQL `LEFT JOIN` so both the order header and all line items are returned together.

```mermaid
flowchart LR
    Query["1. _db.Orders<br/>.Include(o => o.OrderDetails)"]
    SQL["2. Generated T-SQL<br/>SELECT * FROM Orders o<br/>LEFT JOIN OrderDetails d ON o.Id = d.OrderId"]
    JSON["3. JSON Response<br/>Order { Id, TotalAmount, OrderDetails: [...] }"]

    Query --> SQL --> JSON
```

## 3. Step-by-Step Lab Execution

### Step 1: Create the `Order` Entity with Data Annotations

Inside `Order.API/Models/`, create `Order.cs` matching the exact `OrderDb.Orders` schema:

```csharp
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;

namespace Order.API.Models;

[Table("Orders")]
public class Order
{
    [Key]
    [DatabaseGenerated(DatabaseGeneratedOption.Identity)]
    public int Id { get; set; }

    [Required]
    public int UserId { get; set; } // Logical reference to IdentityDb.Users.Id (No cross-DB FK)

    [Required]
    [Column(TypeName = "decimal(10,2)")]
    public decimal TotalAmount { get; set; }

    [Required]
    [MaxLength(20)]
    public string Status { get; set; } = "Pending"; // "Pending", "Confirmed", "Cancelled"

    [MaxLength(250)]
    public string? InvoiceUrl { get; set; }

    [Required]
    public DateTime CreatedAt { get; set; } = DateTime.UtcNow;

    // Navigation property for 1-to-Many Master-Detail relationship
    public ICollection<OrderDetail> OrderDetails { get; set; } = new List<OrderDetail>();
}
```

### Step 2: Create the `OrderDetail` Entity with Data Annotations

Inside `Order.API/Models/`, create `OrderDetail.cs` matching the exact `OrderDb.OrderDetails` schema:

```csharp
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;
using System.Text.Json.Serialization;

namespace Order.API.Models;

[Table("OrderDetails")]
public class OrderDetail
{
    [Key]
    [DatabaseGenerated(DatabaseGeneratedOption.Identity)]
    public int Id { get; set; }

    [Required]
    public int OrderId { get; set; } // Intra-database Foreign Key -> Orders(Id)

    [Required]
    public int ProductId { get; set; } // Logical reference to CatalogDb.Products.Id (No cross-DB FK)

    [Required]
    [MaxLength(150)]
    public string ProductName { get; set; } = string.Empty;

    [Required]
    [Column(TypeName = "decimal(10,2)")]
    public decimal UnitPrice { get; set; }

    [Required]
    public int Quantity { get; set; }

    // Navigation property back to parent Order
    [ForeignKey(nameof(OrderId))]
    [JsonIgnore] // Prevents circular JSON reference during serialization
    public Order? Order { get; set; }
}
```

### Step 3: Create `OrderDbContext`

Inside `Order.API/Data/`, create `OrderDbContext.cs` to register both `Orders` and `OrderDetails` tables:

```csharp
using Microsoft.EntityFrameworkCore;
using Order.API.Models;

namespace Order.API.Data;

public class OrderDbContext : DbContext
{
    public OrderDbContext(DbContextOptions<OrderDbContext> options) : base(options)
    {
    }

    public DbSet<Order> Orders => Set<Order>();
    public DbSet<OrderDetail> OrderDetails => Set<OrderDetail>();
}
```

### Step 4: Register `OrderDbContext` in `Program.cs`

Open `Order.API/Program.cs` and register `OrderDbContext` using the `OrderConnection` string from `appsettings.json`:

```csharp
using Microsoft.EntityFrameworkCore;
using Order.API.Data;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

// Register EF Core with SQL Server (Isolated OrderDb)
builder.Services.AddDbContext<OrderDbContext>(options =>
    options.UseSqlServer(builder.Configuration.GetConnectionString("OrderConnection")));

var app = builder.Build();

if (app.Environment.IsDevelopment())
{
    app.MapOpenApi();
    app.MapScalarApiReference();
}

app.UseHttpsRedirection();
app.UseAuthorization();
app.MapControllers();

app.Run();
```

### Step 5: Create `OrdersController` with Master-Detail Endpoints

Inside `Order.API/Controllers/`, create `OrdersController.cs`:

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.EntityFrameworkCore;
using Order.API.Data;
using Order.API.Models;

namespace Order.API.Controllers;

[ApiController]
[Route("api/[controller]")]
public class OrdersController : ControllerBase
{
    private readonly OrderDbContext _db;

    public OrdersController(OrderDbContext db)
    {
        _db = db;
    }

    // 1. GET: /api/orders (Retrieve all orders with line items)
    [HttpGet]
    public async Task<ActionResult<IEnumerable<Order>>> GetAllOrders()
    {
        var orders = await _db.Orders
            .AsNoTracking()
            .Include(o => o.OrderDetails)
            .OrderByDescending(o => o.CreatedAt)
            .ToListAsync();

        return Ok(orders);
    }

    // 2. GET: /api/orders/{id} (Retrieve specific order with line items)
    [HttpGet("{id:int}")]
    public async Task<ActionResult<Order>> GetOrderById(int id)
    {
        var order = await _db.Orders
            .AsNoTracking()
            .Include(o => o.OrderDetails)
            .FirstOrDefaultAsync(o => o.Id == id);

        if (order is null)
            return NotFound(new { Message = $"Order with ID {id} was not found." });

        return Ok(order);
    }

    // 3. POST: /api/orders (Create new Master-Detail order)
    [HttpPost]
    public async Task<ActionResult<Order>> PlaceOrder([FromBody] Order input)
    {
        if (input.OrderDetails is null || input.OrderDetails.Count == 0)
            return BadRequest(new { Message = "An order must contain at least one line item." });

        var order = new Order
        {
            UserId = input.UserId > 0 ? input.UserId : 1, // Default User ID = 1 until JWT is added
            Status = "Pending",
            InvoiceUrl = null,
            CreatedAt = DateTime.UtcNow,
            OrderDetails = input.OrderDetails.Select(item => new OrderDetail
            {
                ProductId = item.ProductId,
                ProductName = item.ProductName,
                UnitPrice = item.UnitPrice,
                Quantity = item.Quantity
            }).ToList()
        };

        // Calculate Grand Total: SUM(UnitPrice * Quantity)
        order.TotalAmount = order.OrderDetails.Sum(d => d.UnitPrice * d.Quantity);

        _db.Orders.Add(order);
        await _db.SaveChangesAsync();

        return CreatedAtAction(nameof(GetOrderById), new { id = order.Id }, order);
    }
}
```

### Step 6: Generate and Apply EF Core Migrations

Inside Package-Manager-Console write migration commands

```bash
Add-Migration InitialOrderCreate
Update-Database
```

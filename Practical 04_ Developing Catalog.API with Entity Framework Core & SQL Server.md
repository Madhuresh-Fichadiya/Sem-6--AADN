# Practical 4: Developing `Catalog.API` with Entity Framework Core & SQL Server

## 1. Aim

To build the Product Catalog microservice (`Catalog.API`) with its own dedicated SQL Server database (`CatalogDb`) using Entity Framework Core Code-First migrations, Data Annotations, and RESTful CRUD endpoints (`GET`, `POST`, `PUT`, `DELETE`).

## 2. Conceptual & Architectural Diagrams

### 1: Request-to-Database Flow in `Catalog.API`
When a client sends an HTTP request to `/api/products`, `ProductsController` uses `CatalogDbContext` (Entity Framework Core) to translate C# LINQ operations into T-SQL queries executed against `CatalogDb`.

```mermaid
flowchart LR
    Client["Client / Swagger UI<br/>(https://localhost:7001/swagger)"]
    Controller["ProductsController<br/>(/api/products)"]
    DbContext["CatalogDbContext<br/>(EF Core ORM)"]
    SQL[("SQL Server: CatalogDb<br/>Table: dbo.Products")]

    Client -- "1. HTTP Request<br/>(GET / POST / PUT / DELETE)" --> Controller
    Controller -- "2. C# LINQ / Entity Operations" --> DbContext
    DbContext -- "3. Generated T-SQL" --> SQL
    SQL -- "4. Result Rows" --> DbContext
    DbContext -- "5. List<Product> / Product" --> Controller
    Controller -- "6. HTTP JSON Response<br/>(200 / 201 / 204 / 404)" --> Client
```

### 2: `CatalogDb.Products` Entity-Relationship & Schema Diagram
Our `Product` entity uses **Data Annotations** (`[Key]`, `[Required]`, `[MaxLength]`, `[Column]`) to enforce the exact column types and audit columns defined in the system schema:

```mermaid
erDiagram
    PRODUCTS {
        int Id PK "IDENTITY(1,1)"
        nvarchar Name "NOT NULL, MAX(150)"
        nvarchar Description "NULL, MAX(500)"
        decimal Price "NOT NULL, decimal(10,2)"
        int StockQuantity "NOT NULL"
        int CreatedBy "NOT NULL (Logical UserId)"
        datetime2 CreatedAt "NOT NULL (UTC)"
        int UpdatedBy "NULL (Logical UserId)"
        datetime2 UpdatedAt "NULL (UTC)"
    }
```
### 3: EF Core Code-First Migration Workflow
Instead of writing raw `CREATE TABLE` SQL scripts manually, EF Core inspects your `Product.cs` Data Annotations to generate a C# migration class and updates SQL Server automatically.

```mermaid
flowchart LR
    Model["1. Product.cs<br/>(Data Annotations)"] --> MigCmd["2. Add-Migration <br/>InitialCatalogCreate"]
    MigCmd --> MigFile["3. Migrations/*.cs<br/>(Up & Down Schema Code)"]
    MigFile --> DbCmd["4. Update-Database"]
    DbCmd --> DB[("5. SQL Server<br/>CatalogDb Created")]
```

---

## 3. Step-by-Step Lab Execution

### Step 1: Create the `Product` Entity with Data Annotations
Inside `Catalog.API/Models/`, create a new file named `Product.cs` and add the following code matching the `CatalogDb.Products` schema:

```csharp
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;

namespace Catalog.API.Models;

[Table("Products")]
public class Product
{
    [Key]
    [DatabaseGenerated(DatabaseGeneratedOption.Identity)]
    public int Id { get; set; }

    [Required]
    [MaxLength(150)]
    public string Name { get; set; } = string.Empty;

    [MaxLength(500)]
    public string? Description { get; set; }

    [Required]
    [Column(TypeName = "decimal(10,2)")]
    public decimal Price { get; set; }

    [Required]
    public int StockQuantity { get; set; }

    [Required]
    public int CreatedBy { get; set; }

    [Required]
    public DateTime CreatedAt { get; set; } = DateTime.UtcNow;

    public int? UpdatedBy { get; set; }

    public DateTime? UpdatedAt { get; set; }
}
```

### Step 2 Create `CatalogDbContext`
Inside `Catalog.API/Data/`, create `CatalogDbContext.cs` to map the `Product` entity to the `Products` table in SQL Server:

```csharp
using Catalog.API.Models;
using Microsoft.EntityFrameworkCore;

namespace Catalog.API.Data;

public class CatalogDbContext : DbContext
{
    public CatalogDbContext(DbContextOptions<CatalogDbContext> options) : base(options)
    {
    }

    public DbSet<Product> Products => Set<Product>();
}
```

### Step 3: Register `CatalogDbContext` in `Program.cs`
Open `Catalog.API/Program.cs` and register `CatalogDbContext` with SQL Server using the `CatalogConnection` string from `appsettings.json`:

```csharp
using Catalog.API.Data;
using Microsoft.EntityFrameworkCore;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

// Register EF Core with SQL Server (Database-per-Service)
builder.Services.AddDbContext<CatalogDbContext>(options =>
    options.UseSqlServer(builder.Configuration.GetConnectionString("CatalogConnection")));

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

### Step 4: Create `ProductsController` with RESTful CRUD Endpoints
Inside `Catalog.API/Controllers/`, create `ProductsController.cs`:

```csharp
using Catalog.API.Data;
using Catalog.API.Models;
using Microsoft.AspNetCore.Mvc;
using Microsoft.EntityFrameworkCore;

namespace Catalog.API.Controllers;

[ApiController]
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    private readonly CatalogDbContext _db;

    public ProductsController(CatalogDbContext db)
    {
        _db = db;
    }

    // 1. GET: /api/products (Retrieve all products)
    [HttpGet]
    public async Task<ActionResult<IEnumerable<Product>>> GetAllProducts()
    {
        var products = await _db.Products
            .AsNoTracking()
            .OrderByDescending(p => p.CreatedAt)
            .ToListAsync();

        return Ok(products);
    }

    // 2. GET: /api/products/{id} (Retrieve single product by INT ID)
    [HttpGet("{id:int}")]
    public async Task<ActionResult<Product>> GetProductById(int id)
    {
        var product = await _db.Products
            .AsNoTracking()
            .FirstOrDefaultAsync(p => p.Id == id);

        if (product is null)
            return NotFound(new { Message = $"Product with ID {id} was not found." });

        return Ok(product);
    }

    // 3. POST: /api/products (Add new product)
    [HttpPost]
    public async Task<ActionResult<Product>> CreateProduct([FromBody] Product input)
    {
        var product = new Product
        {
            Name = input.Name,
            Description = input.Description,
            Price = input.Price,
            StockQuantity = input.StockQuantity,
            CreatedBy = input.CreatedBy > 0 ? input.CreatedBy : 1, // Default Admin ID = 1 until JWT is added
            CreatedAt = DateTime.UtcNow,
            UpdatedBy = null,
            UpdatedAt = null
        };

        _db.Products.Add(product);
        await _db.SaveChangesAsync();

        return CreatedAtAction(nameof(GetProductById), new { id = product.Id }, product);
    }

    // 4. PUT: /api/products/{id} (Update existing product)
    [HttpPut("{id:int}")]
    public async Task<ActionResult<Product>> UpdateProduct(int id, [FromBody] Product input)
    {
        var product = await _db.Products.FindAsync(id);
        if (product is null)
            return NotFound(new { Message = $"Product with ID {id} was not found." });

        product.Name = input.Name;
        product.Description = input.Description;
        product.Price = input.Price;
        product.StockQuantity = input.StockQuantity;
        product.UpdatedBy = input.UpdatedBy ?? 1; // Default Admin ID = 1 until JWT is added
        product.UpdatedAt = DateTime.UtcNow;

        await _db.SaveChangesAsync();

        return Ok(product);
    }

    // 5. DELETE: /api/products/{id} (Remove product)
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
}
```

### Step 5: Generate and Apply EF Core Migrations
Inside Package-Manager-Console write migration commands
```bash
Add-Migration InitialCatalogCreate
Update-Database
```

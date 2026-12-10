# .NET Core / ASP.NET Core Architecture --- Beginner-Friendly Notes

> **Goal:** Understand the .NET application stack in simple language,
> using one running example: an online shopping application.
>
> Imagine a customer opens a shopping website, views a laptop, adds it
> to a cart, places an order, pays, and receives confirmation. We will
> use this example throughout these notes.
>
> **Technology stack:** C#, .NET 10, ASP.NET Core Web API, Entity
> Framework Core, LINQ, SQL Server, and related production concepts.
> Most concepts also apply to supported earlier .NET versions; check
> version-specific APIs when implementing them.

------------------------------------------------------------------------

## 1. First understand the basic application flow

A typical web application has these parts:

1.  **Client / UI:** React, Angular, mobile app, or browser.
2.  **HTTP API:** The endpoints through which the client sends requests.
3.  **Application / business logic:** The code that decides what should
    happen.
4.  **Data access:** The code that reads and writes application data.
5.  **Database:** The persistent store, such as SQL Server.

### Simple flow

``` text
Customer / Browser
       |
       | HTTP request
       v
ASP.NET Core Web API
       |
       v
Business / Application Logic
       |
       v
Entity Framework Core / LINQ
       |
       v
SQL Server Database
       |
       v
HTTP response (JSON)
       |
       v
Browser displays the result
```

Example: A customer clicks **Place Order**.

-   The browser sends `POST /api/orders`.
-   ASP.NET Core receives and routes the request.
-   The API validates the input and authenticated user.
-   Application logic checks product availability and pricing rules.
-   EF Core translates a LINQ query into SQL.
-   SQL Server reads or writes the required records.
-   ASP.NET Core returns an HTTP status code and JSON response.
-   The UI displays success or an error.

**Important distinction:** ASP.NET Core is the web framework. Web API is
an application style built with it. EF Core is an ORM/data-access
framework. LINQ is a language-integrated query capability. SQL Server is
the database engine. They work together, but they are not the same
thing.

------------------------------------------------------------------------

## 2. What is .NET?

**.NET** is a developer platform for building applications. It includes
a runtime, libraries, SDK tools, language support, and application
frameworks.

You can use .NET to build:

-   Web APIs and web applications
-   Background workers and scheduled jobs
-   Console applications
-   Desktop applications
-   Cloud services and microservices
-   Mobile applications (through supported .NET workloads)
-   Real-time applications using SignalR

### .NET vs C# vs ASP.NET Core

  -----------------------------------------------------------------------
  Term                    Meaning                 Example
  ----------------------- ----------------------- -----------------------
  C#                      Programming language    Classes, interfaces,
                                                  LINQ, async/await

  .NET                    Runtime, libraries, SDK Runs compiled .NET
                          and platform            applications

  ASP.NET Core            Web framework on .NET   HTTP APIs, middleware,
                                                  routing

  EF Core                 Object-relational       Maps C# entities to
                          mapper                  database tables

  LINQ                    Query syntax/API in     Filter and project
                          .NET                    collections or database
                                                  queries

  SQL Server              Relational database     Stores orders and
                          engine                  products
  -----------------------------------------------------------------------

### What happens when a C# application runs?

``` text
C# source code
      |
      v
C# compiler
      |
      v
Intermediate Language (IL) + metadata
      |
      v
.NET runtime (CoreCLR for common .NET deployments)
      |
      v
JIT compilation (when applicable)
      |
      v
Native machine instructions
      |
      v
CPU executes the program
```

-   **Compiler:** Converts C# source into an assembly containing IL and
    metadata.
-   **IL:** Intermediate instructions that are not tied to one CPU
    architecture.
-   **CLR / CoreCLR:** Runtime services such as execution, garbage
    collection, and exception handling.
-   **JIT:** Compiles IL methods into native machine code when needed.
    Some deployments can use ahead-of-time compilation.
-   **BCL:** Base Class Library provides common types and APIs.

### .NET Framework vs modern .NET

-   **.NET Framework:** Original Windows-focused implementation,
    commonly used by older enterprise applications.
-   **Modern .NET:** Cross-platform, actively developed platform used
    with ASP.NET Core.
-   **ASP.NET Core:** Modern web framework designed for modern .NET and
    cross-platform hosting.

**Interview answer:** .NET is the platform/runtime ecosystem; C# is a
language commonly used on it; ASP.NET Core is the web framework used to
build HTTP applications and APIs.

------------------------------------------------------------------------

## 3. Solution, project, and application structure

A **solution** groups one or more projects. A **project** is a buildable
unit such as a class library, Web API, worker, or test project.

A small application might use:

``` text
Shopping.sln
|
+-- Shopping.Api
|    +-- Controllers
|    +-- Middleware
|    +-- Program.cs
|    +-- appsettings.json
|
+-- Shopping.Application
|    +-- Orders
|    +-- Products
|    +-- Interfaces
|
+-- Shopping.Domain
|    +-- Entities
|    +-- ValueObjects
|    +-- Enums
|
+-- Shopping.Infrastructure
|    +-- Persistence
|    +-- Repositories
|    +-- ExternalServices
|
+-- Shopping.Tests
```

### Common project responsibilities

-   **API:** HTTP endpoints, request/response models, authentication
    configuration, and application composition.
-   **Domain:** Core business concepts and rules. Ideally, it does not
    depend on infrastructure.
-   **Application:** Use cases, orchestration, validation, and
    interfaces required by use cases.
-   **Infrastructure:** EF Core, database configuration, external
    integrations, and implementations of interfaces.
-   **Tests:** Unit, integration, and end-to-end tests.

This is one possible structure, not a mandatory template. A small
application can begin with fewer projects. Avoid creating layers that
only forward calls without adding useful separation.

------------------------------------------------------------------------

## 4. ASP.NET Core application startup and hosting

ASP.NET Core starts through the host and a configured request pipeline.
In modern templates, `Program.cs` is the main entry point.

### Minimal API startup example

``` csharp
var builder = WebApplication.CreateBuilder(args);

// Register services in the dependency injection container.
builder.Services.AddControllers();

var app = builder.Build();

// Configure the HTTP request pipeline.
app.UseHttpsRedirection();
app.MapControllers();

app.Run();
```

### What is the WebApplicationBuilder?

`WebApplication.CreateBuilder(args)` prepares application configuration,
logging, dependency injection, and hosting defaults.

Common responsibilities:

-   Load configuration from JSON files, environment variables,
    command-line arguments, and other providers.
-   Configure logging.
-   Register framework and application services.
-   Configure the web server and host.

### What is WebApplication?

`builder.Build()` creates the application. You then configure middleware
and endpoint mappings before calling `Run()`.

### Typical startup sequence

1.  Create the builder.
2.  Read configuration.
3.  Register services in `builder.Services`.
4.  Build the application.
5.  Configure middleware in the correct order.
6.  Map controllers or endpoints.
7.  Start the host.

### Why does middleware order matter?

Middleware is a chain. A component can run code before and after the
next component. Some middleware must run before others.

Example:

``` csharp
app.UseHttpsRedirection();
app.UseRouting();

app.UseAuthentication();
app.UseAuthorization();

app.MapControllers();
```

Authentication should run before authorization because authorization
needs the authenticated user identity.

------------------------------------------------------------------------

## 5. Dependency Injection (DI)

**Dependency Injection** is a technique for supplying a class with the
dependencies it needs rather than making the class construct those
dependencies itself.

### Without DI

``` csharp
public class OrderService
{
    private readonly SqlOrderRepository _repository =
        new SqlOrderRepository();

    public Task<Order?> GetAsync(int id)
        => _repository.GetAsync(id);
}
```

The service is tightly coupled to a concrete repository.

### With DI

``` csharp
public interface IOrderRepository
{
    Task<Order?> GetAsync(int id);
}

public class OrderService
{
    private readonly IOrderRepository _repository;

    public OrderService(IOrderRepository repository)
    {
        _repository = repository;
    }

    public Task<Order?> GetAsync(int id)
        => _repository.GetAsync(id);
}
```

Register implementations:

``` csharp
builder.Services.AddScoped<IOrderRepository, OrderRepository>();
builder.Services.AddScoped<OrderService>();
```

ASP.NET Core creates and supplies the dependency when it creates
`OrderService`.

### Three common service lifetimes

  -----------------------------------------------------------------------
  Lifetime                Meaning                 Typical use
  ----------------------- ----------------------- -----------------------
  Transient               New instance each time  Lightweight stateless
                          it is requested         services

  Scoped                  One instance per scope, EF Core DbContext and
                          usually one HTTP        request-level services
                          request                 

  Singleton               One instance for the    Thread-safe shared
                          application lifetime    services and caches
  -----------------------------------------------------------------------

### Important lifetime rules

-   A singleton should not directly capture a scoped service such as a
    request-scoped `DbContext`.
-   A `DbContext` is normally registered as scoped.
-   Singleton services must be safe for concurrent use.
-   Do not store request-specific user data in a singleton.

**Real-world example:** `OrdersController` receives `IOrderService`;
`OrderService` receives `IOrderRepository`; the repository uses
`ShoppingDbContext`. Each class depends on an abstraction or focused
collaborator.

------------------------------------------------------------------------

## 6. ASP.NET Core Web API

An **API** is a contract that allows another application to interact
with your system. A Web API exposes that contract over HTTP.

### Example endpoint

``` http
GET /api/products/10
```

Possible response:

``` json
{
  "id": 10,
  "name": "Laptop",
  "price": 55000
}
```

### Controller-based API

``` csharp
[ApiController]
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    private readonly IProductService _service;

    public ProductsController(IProductService service)
    {
        _service = service;
    }

    [HttpGet("{id:int}")]
    public async Task<ActionResult<ProductDto>> GetById(int id)
    {
        var product = await _service.GetByIdAsync(id);

        if (product is null)
            return NotFound();

        return Ok(product);
    }
}
```

### What is a controller?

A controller groups related HTTP endpoints. It should coordinate the
HTTP request and response, not contain every business rule or a large
amount of database code.

### Common HTTP methods

  Method   Purpose                             Example
  -------- ----------------------------------- ---------------------------
  GET      Read a resource                     `GET /api/products/10`
  POST     Create or submit an operation       `POST /api/orders`
  PUT      Replace a resource representation   `PUT /api/products/10`
  PATCH    Partially update a resource         `PATCH /api/products/10`
  DELETE   Delete a resource                   `DELETE /api/products/10`

### Common status codes

  -----------------------------------------------------------------------
  Status                  Meaning                 Typical situation
  ----------------------- ----------------------- -----------------------
  200 OK                  Request succeeded       Successful read/update

  201 Created             Resource created        Successful POST

  204 No Content          Succeeded with no       Successful delete
                          response body           

  400 Bad Request         Invalid request         Validation or malformed
                                                  input

  401 Unauthorized        Authentication is       No valid access token
                          missing or invalid      

  403 Forbidden           Authenticated caller    Role/policy denied
                          lacks permission        

  404 Not Found           Resource does not exist Unknown product ID

  409 Conflict            Request conflicts with  Duplicate or
                          current state           concurrency conflict

  500 Internal Server     Unexpected server       Unhandled application
  Error                   failure                 error
  -----------------------------------------------------------------------

### REST API design guidelines

-   Use nouns for resource paths: `/api/orders`, not `/api/getOrders`.
-   Use HTTP methods to express the operation.
-   Return suitable status codes.
-   Validate incoming data.
-   Use pagination for large collections.
-   Keep response contracts stable and version APIs when required.
-   Do not expose database entities as public API contracts by default.

------------------------------------------------------------------------

## 7. Request models, response DTOs, and validation

A **DTO (Data Transfer Object)** is a type designed to transfer data
across a boundary, such as an HTTP API.

Why not return an EF entity directly?

-   The entity may contain internal fields that should not be exposed.
-   Database structure and public API contracts should evolve
    independently.
-   Navigation properties can cause unwanted serialization cycles or
    huge object graphs.
-   Input models should not let clients set server-controlled fields
    such as `CreatedAt` or `IsAdmin`.

### Request DTO

``` csharp
public sealed class CreateProductRequest
{
    [Required]
    [StringLength(120)]
    public string Name { get; init; } = "";

    [Range(0.01, 10000000)]
    public decimal Price { get; init; }
}
```

### Response DTO

``` csharp
public sealed record ProductDto(
    int Id,
    string Name,
    decimal Price);
```

### Mapping

``` csharp
var dto = new ProductDto(
    product.Id,
    product.Name,
    product.Price);
```

For larger systems, mapping can be handled by explicit mapper classes or
a mapping library. Keep mappings understandable and testable.

### Validation

Validation checks whether incoming data meets expected rules.

-   Required fields
-   String length
-   Numeric ranges
-   Email or format rules
-   Business rules such as whether an order can be placed

Data annotations can handle simple input validation. Business validation
belongs in the relevant application/domain logic. Never rely only on
frontend validation.

------------------------------------------------------------------------

## 8. Middleware and the HTTP request pipeline

**Middleware** is software that is assembled into the HTTP request
pipeline. Each middleware can inspect or change the request/response,
call the next component, or short-circuit the pipeline.

### Simple pipeline

``` text
Incoming HTTP request
       |
       v
Exception handling middleware
       |
       v
HTTPS redirection
       |
       v
Routing
       |
       v
Authentication
       |
       v
Authorization
       |
       v
Controller / endpoint
       |
       v
HTTP response travels back
```

### Example custom middleware

``` csharp
public sealed class RequestTimingMiddleware
{
    private readonly RequestDelegate _next;
    private readonly ILogger<RequestTimingMiddleware> _logger;

    public RequestTimingMiddleware(
        RequestDelegate next,
        ILogger<RequestTimingMiddleware> logger)
    {
        _next = next;
        _logger = logger;
    }

    public async Task InvokeAsync(HttpContext context)
    {
        var start = Stopwatch.GetTimestamp();

        await _next(context);

        var elapsed = Stopwatch.GetElapsedTime(start);
        _logger.LogInformation(
            "Request {Path} completed in {ElapsedMs} ms",
            context.Request.Path,
            elapsed.TotalMilliseconds);
    }
}
```

Register it:

``` csharp
app.UseMiddleware<RequestTimingMiddleware>();
```

### Common middleware

-   Exception handling
-   HTTPS redirection
-   Static files
-   Routing
-   CORS
-   Authentication
-   Authorization
-   Rate limiting
-   Response compression
-   Request logging

### Middleware vs filters

-   **Middleware:** Runs in the application-wide HTTP pipeline.
-   **MVC filters:** Run within the MVC action execution pipeline and
    have MVC-specific context.
-   **Endpoint filters:** Apply to endpoint execution, especially
    Minimal APIs.

Use middleware for broad HTTP concerns. Use filters when the concern is
specifically tied to endpoint/action execution.

------------------------------------------------------------------------

## 9. Authentication and Authorization

These concepts are related but different.

-   **Authentication:** Who are you?
-   **Authorization:** What are you allowed to do?

### Example

A customer signs in and receives an access token.

1.  The client sends the token in the `Authorization` header.
2.  Authentication middleware validates the token.
3.  ASP.NET Core creates a `ClaimsPrincipal` representing the user.
4.  Authorization checks roles, claims, or policies.
5.  The endpoint runs only if access is allowed.

``` http
Authorization: Bearer <access-token>
```

### Protect an endpoint

``` csharp
[Authorize]
[HttpGet("my-orders")]
public async Task<IActionResult> GetMyOrders()
{
    // Read orders belonging to the authenticated user.
    return Ok();
}
```

Role-based authorization:

``` csharp
[Authorize(Roles = "Admin")]
[HttpDelete("{id:int}")]
public async Task<IActionResult> Delete(int id)
{
    return NoContent();
}
```

Policy-based authorization:

``` csharp
builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("CanManageProducts",
        policy => policy.RequireClaim("permission", "products.manage"));
});
```

``` csharp
[Authorize(Policy = "CanManageProducts")]
```

**Security reminder:** A valid token does not automatically mean the
user can access every record. Always enforce resource ownership and
business permissions on the server.

------------------------------------------------------------------------

## 10. Entity Framework Core (EF Core)

**Entity Framework Core** is an Object-Relational Mapper (ORM). It lets
.NET code work with database data through C# objects and queries, while
EF Core translates supported operations into database commands.

### Without an ORM

You may write SQL manually, create parameters, execute commands, and map
returned rows to C# objects.

### With EF Core

You work with entity classes and `DbContext`:

``` csharp
var product = await dbContext.Products
    .FirstOrDefaultAsync(p => p.Id == 10);
```

EF Core translates the query into SQL for the configured provider.

### Entity class

``` csharp
public class Product
{
    public int Id { get; set; }
    public string Name { get; set; } = "";
    public decimal Price { get; set; }
    public int StockQuantity { get; set; }
}
```

### DbContext

`DbContext` represents a unit of work with the database. It coordinates
querying, change tracking, and saving changes.

``` csharp
public class ShoppingDbContext : DbContext
{
    public ShoppingDbContext(
        DbContextOptions<ShoppingDbContext> options)
        : base(options)
    {
    }

    public DbSet<Product> Products => Set<Product>();
    public DbSet<Order> Orders => Set<Order>();
}
```

Register the context:

``` csharp
builder.Services.AddDbContext<ShoppingDbContext>(options =>
    options.UseSqlServer(
        builder.Configuration.GetConnectionString("ShoppingDb")));
```

### What is DbSet?

A `DbSet<TEntity>` represents a queryable and writable collection of
entities of a given type. It is commonly mapped to a table or view,
depending on configuration.

### What happens when SaveChangesAsync runs?

1.  EF Core examines tracked entity states.
2.  It determines the required insert, update, or delete commands.
3.  It sends database commands through the provider.
4.  The database executes them.
5.  EF Core updates tracking state based on the result.

A single `SaveChanges` call is transactional by default when the
provider supports transactions, unless configured otherwise.

------------------------------------------------------------------------

## 11. EF Core Change Tracking

**Change tracking** is how EF Core remembers which entities it loaded or
is managing and what has changed.

### Entity states

  State       Meaning
  ----------- -----------------------------------
  Detached    Not tracked by this DbContext
  Unchanged   Tracked, with no detected changes
  Added       Will be inserted
  Modified    Will be updated
  Deleted     Will be deleted

### Example: insert

``` csharp
var product = new Product
{
    Name = "Laptop",
    Price = 55000,
    StockQuantity = 10
};

dbContext.Products.Add(product);
await dbContext.SaveChangesAsync();
```

### Example: update a tracked entity

``` csharp
var product = await dbContext.Products
    .FirstOrDefaultAsync(p => p.Id == 10);

if (product is null)
    return;

product.Price = 52000;

await dbContext.SaveChangesAsync();
```

EF Core detects the changed property and generates an update.

### Tracking vs AsNoTracking

For read-only queries, tracking may be unnecessary.

``` csharp
var products = await dbContext.Products
    .AsNoTracking()
    .Where(p => p.StockQuantity > 0)
    .ToListAsync();
```

-   **Tracking query:** EF Core tracks returned entities and can detect
    changes.
-   **No-tracking query:** EF Core does not track the results, often
    reducing overhead for read-only work.

Use no-tracking for read-only endpoints when you do not need to update
those entity instances. Do not apply it blindly when the same context
must track changes.

### Important production point

A `DbContext` is designed for a short unit of work and is not
thread-safe. Do not run parallel operations on the same context
instance. Await each operation or use separate contexts when genuine
parallel database work is required.

------------------------------------------------------------------------

## 12. LINQ --- Language Integrated Query

**LINQ** provides a consistent query syntax in C# for working with data
sources such as in-memory collections and EF Core query providers.

### LINQ on an in-memory collection

``` csharp
var numbers = new[] { 1, 2, 3, 4, 5 };

var evenNumbers = numbers
    .Where(number => number % 2 == 0)
    .Select(number => number * 10)
    .ToList();
```

Output:

``` text
20, 40
```

### Common LINQ operators

  Operator                      Purpose
  ----------------------------- --------------------------------
  Where                         Filter records
  Select                        Project/transform data
  OrderBy / OrderByDescending   Sort
  ThenBy                        Add another sort key
  First / FirstOrDefault        Get first item
  Single / SingleOrDefault      Expect at most one item
  Any                           Check whether any item matches
  All                           Check whether all items match
  Count                         Count matching items
  Sum / Average / Max / Min     Aggregate values
  GroupBy                       Group records
  Join                          Join data sources
  Skip / Take                   Pagination

### Method syntax vs query syntax

Method syntax:

``` csharp
var result = products
    .Where(p => p.Price > 1000)
    .OrderBy(p => p.Name)
    .Select(p => p.Name);
```

Query syntax:

``` csharp
var result =
    from p in products
    where p.Price > 1000
    orderby p.Name
    select p.Name;
```

Both express LINQ queries. Method syntax is commonly used in application
code.

### IEnumerable vs IQueryable

  -----------------------------------------------------------------------
  IEnumerable                         IQueryable
  ----------------------------------- -----------------------------------
  Represents sequence enumeration     Represents a query that a provider
                                      can translate

  LINQ-to-Objects commonly executes   EF Core can translate supported
  in .NET                             expressions to SQL

  Filtering may happen in memory      Filtering can happen in the
                                      database

  Does not itself provide SQL         Uses an expression tree and query
  translation                         provider
  -----------------------------------------------------------------------

Example:

``` csharp
IQueryable<Product> query = dbContext.Products
    .Where(p => p.Price > 1000);

var result = await query.ToListAsync();
```

The query is composed first. Execution occurs when a terminal operation
such as `ToListAsync`, `FirstAsync`, or `CountAsync` is called.

**Important:** Not every C# method can be translated to SQL. If EF Core
cannot translate an expression in a server-side query, it generally
throws rather than silently evaluating the unsupported filter on the
client. Keep database filters and projections translatable.

------------------------------------------------------------------------

## 13. LINQ execution and EF Core query translation

When using EF Core, LINQ is not necessarily executed like a normal loop.

``` csharp
var query = dbContext.Products
    .Where(p => p.Price > 1000)
    .OrderBy(p => p.Name)
    .Select(p => new ProductDto(p.Id, p.Name, p.Price));
```

At this point, EF Core has a query expression. When you enumerate it or
call a terminal operator, EF Core attempts to translate it to SQL.

Conceptual SQL:

``` sql
SELECT Id, Name, Price
FROM Products
WHERE Price > 1000
ORDER BY Name;
```

### Deferred execution

Many LINQ operators build a query rather than executing it immediately.

``` csharp
var query = dbContext.Products.Where(p => p.Price > 1000);

// Database query executes here:
var products = await query.ToListAsync();
```

### Immediate execution / terminal operators

Examples:

-   `ToList()` / `ToListAsync()`
-   `First()` / `FirstAsync()`
-   `Single()` / `SingleAsync()`
-   `Count()` / `CountAsync()`
-   `Any()` / `AnyAsync()`

### Why projection matters

Avoid loading every column and every entity if the API needs only a few
fields.

Less efficient for a small response:

``` csharp
var products = await dbContext.Products
    .ToListAsync();

var result = products.Select(p =>
    new ProductDto(p.Id, p.Name, p.Price));
```

Prefer projecting in the query:

``` csharp
var result = await dbContext.Products
    .Select(p => new ProductDto(p.Id, p.Name, p.Price))
    .ToListAsync();
```

The second version can select only the required columns from SQL Server.

------------------------------------------------------------------------

## 14. Relationships and navigation properties

Relational databases connect tables through keys. EF Core represents
these relationships through foreign keys and navigation properties.

### One-to-many example

One customer can have many orders.

``` csharp
public class Customer
{
    public int Id { get; set; }
    public string Name { get; set; } = "";
    public ICollection<Order> Orders { get; set; } = new List<Order>();
}

public class Order
{
    public int Id { get; set; }
    public int CustomerId { get; set; }
    public Customer Customer { get; set; } = null!;
}
```

-   `CustomerId` is the foreign key.
-   `Order.Customer` is a reference navigation.
-   `Customer.Orders` is a collection navigation.

### Relationship types

-   **One-to-one:** One record relates to at most one record on the
    other side.
-   **One-to-many:** One parent relates to multiple child records.
-   **Many-to-many:** Multiple records on each side relate to multiple
    records on the other side, usually through a join table.

### Fluent configuration

``` csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    modelBuilder.Entity<Order>()
        .HasOne(o => o.Customer)
        .WithMany(c => c.Orders)
        .HasForeignKey(o => o.CustomerId);
}
```

Use Fluent API for configuration that is complex, centralized, or not
well represented by attributes.

------------------------------------------------------------------------

## 15. Loading related data: Include, explicit, and lazy loading

### Eager loading

Load related data as part of the query:

``` csharp
var orders = await dbContext.Orders
    .Include(o => o.Customer)
    .Include(o => o.Items)
    .ToListAsync();
```

### Explicit loading

Load a relationship later, intentionally:

``` csharp
var order = await dbContext.Orders
    .FirstAsync(o => o.Id == orderId);

await dbContext.Entry(order)
    .Collection(o => o.Items)
    .LoadAsync();
```

### Lazy loading

Related data loads when a navigation property is accessed, if lazy
loading is configured and supported for that entity setup.

### Common performance issue: N+1 queries

Suppose you load 100 orders, then access each order's customer
separately. The application may execute one query for orders and many
more queries for customers.

Prefer a deliberate query shape using projection or eager loading:

``` csharp
var orderSummaries = await dbContext.Orders
    .Select(o => new OrderSummaryDto(
        o.Id,
        o.Customer.Name,
        o.Items.Count))
    .ToListAsync();
```

**Rule:** Load the data the use case needs, not every related entity by
default.

------------------------------------------------------------------------

## 16. Database fundamentals with SQL Server

A **database** stores and organizes application data. SQL Server is a
relational database management system (RDBMS).

### Core relational terms

-   **Database:** Container for schemas and objects.
-   **Table:** Stores rows of a particular structure.
-   **Row:** One record.
-   **Column:** One attribute.
-   **Primary key:** Uniquely identifies a row.
-   **Foreign key:** Enforces a relationship to another table.
-   **Index:** Data structure that can speed up selected lookups and
    sorts.
-   **Constraint:** Enforces a rule, such as uniqueness or non-null
    values.

### Example tables

``` text
Customers
---------
Id (PK)
Name
Email

Orders
------
Id (PK)
CustomerId (FK)
OrderDate
Status

OrderItems
----------
Id (PK)
OrderId (FK)
ProductId (FK)
Quantity
UnitPrice

Products
--------
Id (PK)
Name
Price
StockQuantity
```

### Basic SQL

``` sql
SELECT Id, Name, Price
FROM Products
WHERE Price > 1000
ORDER BY Price DESC;
```

Insert:

``` sql
INSERT INTO Products (Name, Price, StockQuantity)
VALUES ('Laptop', 55000, 10);
```

Update:

``` sql
UPDATE Products
SET Price = 52000
WHERE Id = 10;
```

Delete:

``` sql
DELETE FROM Products
WHERE Id = 10;
```

### Why learn SQL if you use EF Core?

-   Understand the SQL generated by EF Core.
-   Diagnose slow queries.
-   Design indexes and constraints.
-   Write reports or specialized queries.
-   Understand transactions and locking.
-   Avoid assuming ORM code is automatically efficient.

------------------------------------------------------------------------

## 17. EF Core migrations and database schema changes

A **migration** is a versioned description of a schema change managed by
EF Core.

Example workflow using the .NET CLI:

``` bash
dotnet ef migrations add InitialCreate
dotnet ef database update
```

Common commands:

``` bash
dotnet ef migrations list
dotnet ef migrations add AddProductSku
dotnet ef database update
dotnet ef migrations remove
```

### What happens?

1.  You change an entity or model configuration.
2.  EF Core compares the current model with its model snapshot.
3.  It generates migration operations.
4.  The migration can be applied to the database.
5.  The database schema changes.

### Production considerations

-   Review generated migration code and SQL.
-   Back up important data and plan rollback/recovery.
-   Use a controlled deployment process.
-   Avoid automatically applying risky migrations from every application
    instance at startup.
-   Consider backward-compatible expand-and-contract changes for rolling
    deployments.
-   Test migrations against a realistic database.

**Important:** A migration is not a substitute for database change
review. A generated migration can still be destructive or incorrect.

------------------------------------------------------------------------

## 18. Repository pattern and Unit of Work

### Repository pattern

A repository provides an abstraction over data access for a domain
concept or aggregate.

``` csharp
public interface IProductRepository
{
    Task<Product?> GetByIdAsync(int id);
    Task AddAsync(Product product);
}
```

An EF Core implementation can use `DbContext`.

### Unit of Work

A Unit of Work groups changes that should be committed together. EF
Core's `DbContext` already provides unit-of-work behavior through change
tracking and `SaveChanges`.

### Should every EF Core project create repositories?

No. EF Core already exposes query and persistence abstractions through
`DbSet` and `DbContext`. A custom repository can be useful when it
expresses domain-specific operations, hides persistence details
intentionally, or supports a meaningful architectural boundary.

Avoid a generic repository that merely duplicates every EF Core method
without adding value.

### Practical layering

``` text
Controller
   |
   v
Application Service / Use Case
   |
   v
Repository (when useful)
   |
   v
DbContext
   |
   v
SQL Server
```

The important point is to keep HTTP concerns, business rules, and
persistence concerns from becoming one large class.

------------------------------------------------------------------------

## 19. Transactions and data consistency

A **transaction** groups database operations into a unit that should
satisfy ACID properties.

### ACID

-   **Atomicity:** All operations in the transaction succeed or the
    transaction is rolled back.
-   **Consistency:** Constraints and rules remain satisfied.
-   **Isolation:** Concurrent transactions are controlled to avoid
    invalid interference.
-   **Durability:** Committed data persists according to the database's
    guarantees.

### Example: create an order and order items

``` csharp
await using var transaction =
    await dbContext.Database.BeginTransactionAsync();

try
{
    dbContext.Orders.Add(order);
    dbContext.OrderItems.AddRange(orderItems);

    await dbContext.SaveChangesAsync();
    await transaction.CommitAsync();
}
catch
{
    await transaction.RollbackAsync();
    throw;
}
```

A single `SaveChangesAsync` is already transactional for the changes it
sends when supported by the provider. An explicit transaction is useful
when multiple saves or other database operations must be grouped.

### Isolation levels

Isolation levels control how concurrent transactions observe one
another's changes. Higher isolation can reduce some anomalies but may
increase blocking or contention.

Common SQL Server isolation levels include:

-   Read Uncommitted
-   Read Committed
-   Repeatable Read
-   Serializable
-   Snapshot (when enabled/configured)

Choose based on correctness requirements and measured workload behavior.

------------------------------------------------------------------------

## 20. Concurrency and optimistic concurrency

Concurrency occurs when multiple requests attempt to read or change the
same data around the same time.

### Example

Two customers try to buy the last laptop.

-   Request A reads stock = 1.
-   Request B reads stock = 1.
-   Both attempt to reduce stock.
-   Without suitable protection, the result may be incorrect.

### Optimistic concurrency

EF Core can use a concurrency token, such as SQL Server `rowversion`, to
detect whether a row changed since it was read.

``` csharp
public class Product
{
    public int Id { get; set; }
    public string Name { get; set; } = "";
    public int StockQuantity { get; set; }

    [Timestamp]
    public byte[] RowVersion { get; set; } = [];
}
```

If another transaction changes the row first, `SaveChangesAsync` can
throw `DbUpdateConcurrencyException`.

Handle the conflict by reloading, rejecting, or retrying according to
business rules. Do not blindly retry a non-idempotent business
operation.

### Pessimistic concurrency

A database may use locks to prevent conflicting operations while a
transaction is running. This can be appropriate for some workloads but
must be designed carefully to avoid blocking and deadlocks.

------------------------------------------------------------------------

## 21. Async and await in ASP.NET Core

`async` and `await` allow asynchronous operations to be written in a
readable sequential style.

Database and network operations are usually I/O-bound. Asynchronous APIs
allow a request thread to return to the thread pool while the I/O is
pending, improving server scalability under load.

``` csharp
[HttpGet("{id:int}")]
public async Task<ActionResult<ProductDto>> Get(int id)
{
    var product = await dbContext.Products
        .Where(p => p.Id == id)
        .Select(p => new ProductDto(p.Id, p.Name, p.Price))
        .FirstOrDefaultAsync();

    if (product is null)
        return NotFound();

    return Ok(product);
}
```

### Important rules

-   Prefer async database and network APIs in request paths.
-   Await asynchronous operations; do not block with `.Result` or
    `.Wait()`.
-   Do not use `Task.Run` as a wrapper for normal database I/O.
-   Pass cancellation tokens to operations where appropriate.
-   Do not run concurrent queries on one `DbContext`.
-   Async does not automatically make CPU-heavy work faster.

### Cancellation token

``` csharp
public async Task<Product?> GetAsync(
    int id,
    CancellationToken cancellationToken)
{
    return await dbContext.Products
        .FirstOrDefaultAsync(
            p => p.Id == id,
            cancellationToken);
}
```

ASP.NET Core can provide request cancellation through
`HttpContext.RequestAborted` or a bound cancellation token.

------------------------------------------------------------------------

## 22. API error handling and Problem Details

An API should return predictable errors without leaking internal
exception details.

### Central exception handling

Use built-in exception-handling middleware or a custom handler to
translate unexpected exceptions into consistent responses.

Example response shape:

``` json
{
  "type": "https://example.com/problems/validation",
  "title": "One or more validation errors occurred.",
  "status": 400,
  "detail": "The request contains invalid data."
}
```

ASP.NET Core supports Problem Details conventions and services.
Configure them for the application's needs.

### Good practices

-   Return suitable 4xx status codes for client errors.
-   Return 5xx for unexpected server failures.
-   Log exception details on the server.
-   Do not return stack traces, SQL text, secrets, or internal paths to
    clients.
-   Include a trace or correlation identifier where useful.
-   Keep error contracts consistent across endpoints.

------------------------------------------------------------------------

## 23. Configuration, secrets, and environments

Configuration lets an application use different settings in Development,
Testing, Staging, and Production.

Common sources include:

-   `appsettings.json`
-   `appsettings.Development.json`
-   Environment variables
-   Command-line arguments
-   Secret stores / vaults

Example:

``` json
{
  "ConnectionStrings": {
    "ShoppingDb": "Server=...;Database=Shopping;..."
  }
}
```

Read it:

``` csharp
var connectionString =
    builder.Configuration.GetConnectionString("ShoppingDb");
```

### Environment-specific configuration

``` text
Development
   |
   +-- local database
   +-- detailed developer diagnostics

Staging
   |
   +-- staging database
   +-- production-like configuration

Production
   |
   +-- production database
   +-- protected secrets
   +-- restricted diagnostics
```

**Security rule:** Do not commit production passwords, API keys, or
signing secrets to source control. Use development secret storage
locally and an approved secret manager in deployed environments.

------------------------------------------------------------------------

## 24. Logging, monitoring, and observability

-   **Logging:** Records events that happened.
-   **Metrics:** Numeric measurements over time.
-   **Tracing:** Follows a request across components.
-   **Monitoring:** Watches system health and alerts on problems.
-   **Observability:** Helps investigate why a system behaves as it
    does.

ASP.NET Core integrates with `ILogger<T>`.

``` csharp
public class OrderService
{
    private readonly ILogger<OrderService> _logger;

    public OrderService(ILogger<OrderService> logger)
    {
        _logger = logger;
    }

    public void LogOrderCreated(int orderId)
    {
        _logger.LogInformation(
            "Order {OrderId} was created",
            orderId);
    }
}
```

Prefer structured logging with named properties over string
concatenation.

### Useful production metrics

-   Request count
-   Error rate
-   Response latency (including percentiles such as p95)
-   Database query duration
-   Connection pool pressure
-   CPU and memory
-   Queue depth for background processing

Do not log passwords, access tokens, payment card data, or unnecessary
personal information.

------------------------------------------------------------------------

## 25. Caching

Caching stores data temporarily so repeated requests can be served
faster or with less load on the database.

### Common caching levels

-   **In-memory cache:** Stored inside one application process.
-   **Distributed cache:** Shared across multiple application instances,
    commonly using Redis.
-   **HTTP response caching/output caching:** Reuses suitable HTTP
    responses under configured rules.

### Example with IMemoryCache

``` csharp
public class ProductService
{
    private readonly IMemoryCache _cache;

    public ProductService(IMemoryCache cache)
    {
        _cache = cache;
    }

    public ProductDto? GetCached(int id)
    {
        return _cache.Get<ProductDto>($"product:{id}");
    }
}
```

Register:

``` csharp
builder.Services.AddMemoryCache();
```

### Cache design questions

-   What data is safe to cache?
-   How long should it live?
-   How is it invalidated after an update?
-   Can different users see different results?
-   What happens when the cache is unavailable?
-   Is stale data acceptable?

Caching is not automatically correct. Incorrect cache keys or
invalidation can expose one user's data to another or display stale
prices and stock.

------------------------------------------------------------------------

## 26. Background services and hosted workers

Some work should not keep an HTTP request open, such as sending emails,
processing imports, or handling scheduled tasks.

ASP.NET Core supports hosted services such as `BackgroundService`.

``` csharp
public sealed class OrderCleanupWorker : BackgroundService
{
    private readonly ILogger<OrderCleanupWorker> _logger;

    public OrderCleanupWorker(
        ILogger<OrderCleanupWorker> logger)
    {
        _logger = logger;
    }

    protected override async Task ExecuteAsync(
        CancellationToken stoppingToken)
    {
        while (!stoppingToken.IsCancellationRequested)
        {
            _logger.LogInformation("Worker is running");

            await Task.Delay(
                TimeSpan.FromMinutes(5),
                stoppingToken);
        }
    }
}
```

Register:

``` csharp
builder.Services.AddHostedService<OrderCleanupWorker>();
```

### Scoped services inside a background worker

A hosted service is typically long-lived. Create a scope when using
scoped dependencies such as `DbContext`:

``` csharp
using var scope = _scopeFactory.CreateScope();

var dbContext = scope.ServiceProvider
    .GetRequiredService<ShoppingDbContext>();
```

Do not inject a scoped `DbContext` directly into a singleton hosted
service and keep it forever.

For critical distributed jobs, consider durable queues and workers
rather than relying only on an in-process loop. An in-process worker may
stop when the application restarts.

------------------------------------------------------------------------

## 27. API performance and EF Core query optimization

A slow API may be caused by database queries, network calls,
serialization, CPU work, or resource contention. Measure before
optimizing.

### High-value EF Core practices

1.  Select only the columns needed using projection.
2.  Use `AsNoTracking()` for suitable read-only queries.
3.  Filter and paginate in SQL, not after loading all rows.
4.  Avoid N+1 queries.
5.  Add indexes for actual query patterns.
6.  Avoid unnecessary `Include` chains.
7.  Inspect generated SQL and execution plans.
8.  Use async I/O.
9.  Avoid loading huge result sets into memory.
10. Set sensible command timeouts and cancellation behavior.

### Pagination example

``` csharp
var pageNumber = 1;
var pageSize = 20;

var products = await dbContext.Products
    .AsNoTracking()
    .OrderBy(p => p.Id)
    .Skip((pageNumber - 1) * pageSize)
    .Take(pageSize)
    .Select(p => new ProductDto(p.Id, p.Name, p.Price))
    .ToListAsync();
```

Validate page number and page size, and cap the maximum page size.

### Offset vs keyset pagination

-   **Offset pagination:** Uses `Skip` and `Take`. Convenient for
    page-number navigation, but large offsets can become expensive.
-   **Keyset pagination:** Uses the last-seen sort key to fetch the next
    page. Often better for large, sequential result sets.

Example keyset query:

``` csharp
var nextPage = await dbContext.Products
    .Where(p => p.Id > lastSeenId)
    .OrderBy(p => p.Id)
    .Take(20)
    .ToListAsync();
```

The ordering key should be stable and uniquely identify the position in
the result set.

------------------------------------------------------------------------

## 28. SQL indexes and query plans

An **index** is a database structure that can make certain lookups,
joins, and sorts faster. It also adds storage and write overhead.

### Example

If the application frequently searches products by SKU:

``` sql
CREATE UNIQUE INDEX IX_Products_Sku
ON Products(Sku);
```

EF Core configuration:

``` csharp
modelBuilder.Entity<Product>()
    .HasIndex(p => p.Sku)
    .IsUnique();
```

### Index guidelines

-   Index columns used frequently in selective filters and joins.
-   Consider composite indexes for common multi-column query patterns.
-   Column order matters for composite indexes.
-   Avoid adding indexes without evidence.
-   Indexes can slow inserts, updates, and deletes.
-   Review actual execution plans and database statistics.

### Query execution plan

A query plan shows how SQL Server intends to execute a query: scans,
seeks, joins, sorts, and other operations.

A table scan is not always bad; it may be efficient for a small table or
a query returning much of the table. Judge the plan in context.

------------------------------------------------------------------------

## 29. Testing ASP.NET Core applications

Different tests answer different questions.

### Unit tests

Test a small unit of logic in isolation, often without a real database
or HTTP server.

``` csharp
[Fact]
public void CalculateTotal_ReturnsExpectedAmount()
{
    var total = PriceCalculator.Calculate(100m, 2);

    Assert.Equal(200m, total);
}
```

### Integration tests

Test how multiple components work together, such as routing, middleware,
dependency injection, and persistence.

ASP.NET Core provides `WebApplicationFactory<TEntryPoint>` through its
testing packages to host the application in tests.

### Database testing

For relational behavior, prefer testing against the same database engine
or a compatible real database environment where practical. EF Core's
in-memory provider is not a relational database and does not reproduce
SQL constraints, transactions, or query behavior exactly.

### Test pyramid

``` text
          End-to-end tests
         /                \
        Integration tests
       /                    \
             Unit tests
```

Use many focused unit tests, a meaningful set of integration tests, and
a smaller number of end-to-end tests for critical user journeys.

------------------------------------------------------------------------

## 30. Deployment: publish, containers, and hosting

### Publish

The .NET SDK can publish an application:

``` bash
dotnet publish -c Release
```

Publishing creates deployment output. The exact output depends on target
framework, runtime identifier, and publish options.

### Docker

A container packages the application and required runtime/dependencies
into an image.

Conceptual Dockerfile:

``` dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:10.0 AS runtime
WORKDIR /app
EXPOSE 8080

FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /src
COPY . .
RUN dotnet publish -c Release -o /app/publish

FROM runtime AS final
WORKDIR /app
COPY --from=build /app/publish .
ENTRYPOINT ["dotnet", "Shopping.Api.dll"]
```

Verify image tags and target framework against the .NET version used by
the project.

### Common hosting options

-   IIS on Windows
-   Kestrel directly behind a reverse proxy
-   Linux services and containers
-   Azure App Service / Azure Container Apps
-   Kubernetes
-   Other cloud container or application platforms

### Kestrel and reverse proxy

Kestrel is the cross-platform web server used by ASP.NET Core. In many
production setups, it runs behind a reverse proxy or ingress that
handles TLS termination, routing, or other edge concerns.

------------------------------------------------------------------------

## 31. Monolith, modular monolith, and microservices in .NET

### Monolithic application

One application is built and deployed as a unit. It may still have
well-separated internal modules.

### Modular monolith

One deployable application with strong internal module boundaries. This
can provide good maintainability without distributed-system complexity.

### Microservices

Independent services are deployed separately and communicate over
network protocols or messaging.

``` text
Modular monolith:
One ASP.NET Core application
  |-- Users module
  |-- Products module
  |-- Orders module
  |-- Payments module
          |
       Shared deployment

Microservices:
API Gateway
  |-- User API       --> User data store
  |-- Product API    --> Product data store
  |-- Order API      --> Order data store
  |-- Payment API    --> Payment data store
```

### When should you split a service?

Consider independent deployment, scaling needs, team ownership, domain
boundaries, reliability requirements, and operational maturity. Do not
split a system only because microservices are popular.

A well-structured modular monolith is often a strong starting point.

------------------------------------------------------------------------

## 32. Real-world example: Place an order end to end

Now connect ASP.NET Core, API, EF Core, LINQ, and SQL Server in one
flow.

1.  **Frontend:** Customer clicks Place Order.
2.  **HTTP request:** React sends `POST /api/orders` with order items.
3.  **Routing:** ASP.NET Core routes the request to `OrdersController`.
4.  **Authentication:** Middleware identifies the signed-in customer.
5.  **Validation:** The API validates the request DTO.
6.  **Application logic:** `OrderService` checks business rules.
7.  **LINQ query:** EF Core query checks product records and stock.
8.  **SQL translation:** EF Core translates the query into SQL.
9.  **Database:** SQL Server returns the matching product data.
10. **Business operation:** The application calculates totals using
    trusted server-side prices.
11. **Persistence:** EF Core tracks the new order and order items.
12. **Save:** `SaveChangesAsync` sends database commands in a
    transaction.
13. **Response:** The API returns `201 Created` with an order response.
14. **Frontend:** The UI shows the order confirmation.
15. **Observability:** Logs and traces help investigate failures.

### Simplified controller

``` csharp
[ApiController]
[Route("api/orders")]
public class OrdersController : ControllerBase
{
    private readonly IOrderService _orderService;

    public OrdersController(IOrderService orderService)
    {
        _orderService = orderService;
    }

    [HttpPost]
    public async Task<ActionResult<OrderDto>> Create(
        CreateOrderRequest request,
        CancellationToken cancellationToken)
    {
        var order = await _orderService.CreateAsync(
            request,
            cancellationToken);

        return CreatedAtAction(
            nameof(GetById),
            new { id = order.Id },
            order);
    }

    [HttpGet("{id:int}")]
    public async Task<ActionResult<OrderDto>> GetById(
        int id,
        CancellationToken cancellationToken)
    {
        var order = await _orderService.GetByIdAsync(
            id,
            cancellationToken);

        return order is null ? NotFound() : Ok(order);
    }
}
```

This is a simplified teaching example. Production order creation also
needs careful stock concurrency, price validation, payment workflow,
idempotency, and transaction design.

------------------------------------------------------------------------

## 33. Common beginner confusions

### Is .NET the same as ASP.NET Core?

No. .NET is the platform. ASP.NET Core is the web framework built on
.NET.

### Is Web API the same as a database?

No. Web API exposes operations over HTTP. The application may use EF
Core or another data-access approach to communicate with a database.

### Is EF Core the same as LINQ?

No. LINQ is the query capability and syntax. EF Core is an ORM/query
provider that can translate supported LINQ expressions into SQL.

### Does every LINQ query execute in SQL?

No. LINQ can run against in-memory collections, and EF Core translates
only supported expressions when using its query provider.

### Is DbContext a database connection?

No. DbContext is a unit-of-work and change-tracking abstraction. It uses
a provider and underlying connection infrastructure to communicate with
the database.

### Is DbContext thread-safe?

No. Do not use the same DbContext concurrently across multiple
operations or threads.

### Is AddScoped the same as AddSingleton?

No. Scoped is normally one instance per request scope. Singleton is one
instance for the application lifetime.

### Does async create a new thread?

Not necessarily. Async I/O generally allows the current thread to be
used for other work while I/O is pending. It is not the same as creating
a new thread.

### Does EF Core remove the need to learn SQL?

No. Understanding SQL, indexes, transactions, and execution plans is
important for production performance and correctness.

### Is repository pattern mandatory with EF Core?

No. DbContext already provides unit-of-work behavior and DbSet provides
query/persistence access. Add repositories when they create a useful
abstraction.

### Is a DTO the same as an entity?

No. An entity represents domain or persistence data. A DTO represents
data crossing a boundary, such as an API request or response.

### Does Include always improve performance?

No. Include can be useful, but loading large object graphs can create
extra joins, duplicate rows, or excess data. Projection is often better
for read APIs.

### Does AsNoTracking make every query faster?

No. It reduces tracking overhead for suitable read-only queries. It is
not appropriate when you need those instances tracked for updates.

### Is a migration just a SQL backup?

No. A migration describes schema changes. It does not replace backups,
deployment review, or data recovery planning.

------------------------------------------------------------------------

## 34. Important terms --- quick revision

  -----------------------------------------------------------------------
  Term                                Simple meaning
  ----------------------------------- -----------------------------------
  .NET                                Platform, runtime, libraries, and
                                      SDK

  C#                                  Programming language

  CLR / CoreCLR                       Runtime that executes managed .NET
                                      code

  IL                                  Intermediate language produced by
                                      compilation

  JIT                                 Compiles IL methods into native
                                      code when needed

  BCL                                 Base Class Library

  ASP.NET Core                        Framework for web applications and
                                      APIs

  Kestrel                             ASP.NET Core web server

  Web API                             HTTP interface exposed by an
                                      application

  Controller                          Groups HTTP endpoints

  Middleware                          Component in the HTTP request
                                      pipeline

  Dependency Injection                Supplies dependencies to classes

  Transient                           New service instance per resolution

  Scoped                              One instance per scope, commonly
                                      per HTTP request

  Singleton                           One instance for the application
                                      lifetime

  DTO                                 Data Transfer Object

  Authentication                      Establishes caller identity

  Authorization                       Checks what the caller may do

  EF Core                             Object-relational mapper for .NET

  ORM                                 Maps object models to relational
                                      data

  DbContext                           Unit of work and change tracker

  DbSet                               Queryable/writable set of entity
                                      records

  Change Tracking                     Tracks entity states and changes

  Migration                           Versioned database schema change

  LINQ                                Language Integrated Query

  IEnumerable                         Enumerable sequence abstraction

  IQueryable                          Provider-backed query abstraction

  Projection                          Selecting only required output
                                      fields

  AsNoTracking                        Query without change tracking

  Include                             Eager-load related entities

  N+1 Query                           One query plus many additional
                                      per-item queries

  Repository                          Abstraction for data access/domain
                                      queries

  Unit of Work                        Groups changes for a commit

  Transaction                         Atomic group of database operations

  ACID                                Atomicity, Consistency, Isolation,
                                      Durability

  Concurrency Token                   Detects conflicting updates

  RowVersion                          SQL Server version value often used
                                      for concurrency

  Async/Await                         Asynchronous programming model

  CancellationToken                   Signals that work should stop

  Index                               Database structure that can speed
                                      up selected queries

  Execution Plan                      Database's strategy for running a
                                      query

  Cache                               Temporary storage for faster reuse

  Hosted Service                      Background task managed by the host

  Logging                             Records application events

  Metrics                             Numeric measurements over time

  Tracing                             Follows a request through
                                      components

  Container                           Packaged application runtime
                                      environment

  Kestrel                             Cross-platform web server for
                                      ASP.NET Core

  Modular Monolith                    One deployment with strong internal
                                      module boundaries

  Microservices                       Independently deployable business
                                      services
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 35. How to learn these concepts in order

A useful learning sequence:

1.  Learn C# fundamentals: types, classes, interfaces, collections,
    exceptions, generics.
2.  Understand modern .NET, SDK, runtime, compilation, and project
    structure.
3.  Build a small ASP.NET Core Web API with one controller.
4.  Learn HTTP, REST, JSON, status codes, routing, and model binding.
5.  Learn dependency injection and service lifetimes.
6.  Add DTOs, validation, and centralized error handling.
7.  Connect SQL Server and understand tables, keys, joins, and indexes.
8.  Add EF Core entities, DbContext, and migrations.
9.  Learn LINQ, IQueryable, deferred execution, and SQL translation.
10. Learn relationships, Include, projection, and change tracking.
11. Implement create/read/update/delete operations asynchronously.
12. Learn transactions, concurrency, and data consistency.
13. Add authentication, authorization, and secure configuration.
14. Add logging, testing, caching, and background workers.
15. Measure and optimize API and database performance.
16. Learn Docker and deployment.
17. Understand modular monoliths and then microservices when the use
    case justifies them.

### Suggested practical project milestones

-   **Milestone 1:** Product CRUD API using in-memory data.
-   **Milestone 2:** Connect SQL Server using EF Core.
-   **Milestone 3:** Add DTOs, validation, and service layer.
-   **Milestone 4:** Add customers, orders, and order items with
    relationships.
-   **Milestone 5:** Add pagination, filtering, sorting, and optimized
    LINQ.
-   **Milestone 6:** Add authentication and authorization.
-   **Milestone 7:** Add transactions and concurrency protection for
    stock.
-   **Milestone 8:** Add unit and integration tests.
-   **Milestone 9:** Add logging, caching, and background email
    processing.
-   **Milestone 10:** Containerize and deploy the API.

------------------------------------------------------------------------

## 36. Interview-ready mental model

When explaining a .NET Web API request, describe the layers in order:

-   **ASP.NET Core host:** Starts the application and provides hosting
    services.
-   **Middleware pipeline:** Handles cross-cutting HTTP concerns.
-   **Routing:** Selects the endpoint.
-   **Authentication / authorization:** Establishes identity and checks
    permissions.
-   **Controller / endpoint:** Handles HTTP input and output.
-   **Application service:** Executes the use case and business
    workflow.
-   **EF Core / LINQ:** Builds and executes database queries.
-   **SQL Server:** Applies relational constraints and executes SQL.
-   **Response DTO:** Shapes the result returned to the client.
-   **Logging / tracing:** Makes the request diagnosable.

### One concise interview answer

"An ASP.NET Core Web API receives an HTTP request through the
Kestrel-hosted application and middleware pipeline. Routing selects the
endpoint, authentication and authorization are applied, and the
controller delegates the use case to an application service. The service
uses EF Core and LINQ to query or update SQL Server. EF Core translates
supported expressions into SQL and uses DbContext change tracking to
persist changes. The API maps the result to a DTO and returns an
appropriate HTTP status code and JSON response."

------------------------------------------------------------------------

## Final mental model

-   **C#** is the language used to express application logic.
-   **.NET** provides the runtime, libraries, and tools to build and run
    the application.
-   **ASP.NET Core** handles HTTP requests, routing, middleware, and API
    endpoints.
-   **Dependency Injection** wires application components together.
-   **EF Core** maps .NET objects and queries to relational database
    operations.
-   **LINQ** expresses queries in C#.
-   **SQL Server** stores data and enforces relational rules.
-   **Architecture** keeps responsibilities and dependencies organized.
-   **Security, testing, observability, and deployment** make the
    application production-ready.

If you can explain the customer order journey and describe what each
layer does, you have a strong foundation for building and discussing
.NET applications.


# The ASP.NET Core Handbook

Dec 19, 2026 · @Abdul Basit Bhat

## Introduction

ASP.NET Core is Microsoft’s open-source, cross-platform framework for building web APIs, websites and real-time services in C#. It is one of the fastest mainstream web frameworks and runs on Windows, Linux and macOS, in containers or in the cloud. This handbook takes you from your first endpoint to a tested, secured, deployed API, building on the C# Handbook.

Examples target .NET 10 (the current long-term support release). Create a project with `dotnet new webapi -n MyApi` and follow along.

## Learning roadmap

Work through the stages in order. Each one builds on the previous, and the practice projects in Chapter 16 tie them together.

| Stage | Learn | Chapters | You can now |
| --- | --- | --- | --- |
| 1. Foundations | HTTP, REST, JSON, status codes | 1 | Explain what an API request and response contain |
| 2. First API | Project structure, middleware, Minimal APIs, controllers | 2 to 4 | Build in-memory CRUD endpoints |
| 3. Input and settings | DTOs, validation, configuration, DI | 5 to 6 | Accept safe input and configure the app per environment |
| 4. Data | ORMs: EF Core and Dapper, migrations, relationships | 7 | Persist data in a real database |
| 5. Reliability | Error handling, logging, ProblemDetails | 8 | Return consistent errors and diagnose problems |
| 6. Security | Authentication, JWT, authorization policies, CORS | 9 | Protect endpoints and identify users |
| 7. Professional APIs | OpenAPI, versioning, pagination, caching, rate limiting | 10 to 11 | Publish a documented, efficient API |
| 8. Quality | Unit and integration tests | 12 | Change code with confidence |
| 9. Beyond requests | Background services, SignalR | 13 | Run scheduled work and push live updates |
| 10. Production | Docker, health checks, CI/CD, cloud hosting | 14 | Deploy and operate an API |
| 11. Architecture | Layering, clean architecture, vertical slices | 15 | Structure larger codebases |

SQL itself is covered in a separate database handbook; read it alongside Chapter 7. Also keep improving two supporting skills: Git and GitHub, and using an HTTP client such as the `.http` files built into Visual Studio and VS Code, Postman, or curl.

## 1. How the web works: HTTP and REST

A web API is a program that other programs talk to over HTTP. A client (a browser, mobile app or another server) sends a request; the API processes it and sends back a response, usually containing JSON. Understanding the parts of a request and response makes everything in ASP.NET Core easier to follow.

### 1.1 Requests and responses

An HTTP request has a method (what to do), a URL (which resource), headers (metadata) and an optional body (data). The response has a status code (what happened), headers and an optional body.

```http
POST /api/products HTTP/1.1
Host: shop.example.com
Content-Type: application/json
Authorization: Bearer eyJhbGci...

{ "name": "Laptop", "price": 55000 }
```

```http
HTTP/1.1 201 Created
Content-Type: application/json
Location: /api/products/42

{ "id": 42, "name": "Laptop", "price": 55000 }
```

### 1.2 HTTP methods

| Method | Meaning | Has body | Safe to repeat |
| --- | --- | --- | --- |
| `GET` | Read a resource | No | Yes |
| `POST` | Create a resource or trigger an action | Yes | No |
| `PUT` | Replace a resource completely | Yes | Yes |
| `PATCH` | Update part of a resource | Yes | Usually not |
| `DELETE` | Remove a resource | No | Yes |

“Safe to repeat” (idempotent) means sending the same request twice has the same effect as sending it once. This matters when clients retry after a network failure.

### 1.3 Status codes

The status code tells the client what happened. Use the most specific correct code; clients rely on them.

| Code | Name | Use when |
| --- | --- | --- |
| 200 | OK | A request succeeded and returns data |
| 201 | Created | A resource was created (include a `Location` header) |
| 204 | No Content | Success with nothing to return, such as after a delete |
| 400 | Bad Request | The input is invalid |
| 401 | Unauthorized | The client is not authenticated |
| 403 | Forbidden | The client is authenticated but not allowed |
| 404 | Not Found | The resource does not exist |
| 409 | Conflict | The request conflicts with current state, such as a duplicate |
| 422 | Unprocessable Content | Well-formed input that breaks business rules |
| 429 | Too Many Requests | The client hit a rate limit |
| 500 | Internal Server Error | An unexpected server failure |

### 1.4 REST design

REST is a style for designing APIs around resources. Each resource has a URL, and the HTTP method says what to do with it. Use plural nouns for collections, nest URLs for clear parent-child relationships, and keep verbs out of URLs.

| Request | Meaning |
| --- | --- |
| `GET /api/products` | List products |
| `GET /api/products/42` | Get product 42 |
| `POST /api/products` | Create a product |
| `PUT /api/products/42` | Replace product 42 |
| `DELETE /api/products/42` | Delete product 42 |
| `GET /api/customers/7/orders` | List orders for customer 7 |
| `GET /api/products?category=books&page=2` | Filter and page with query strings |

REST APIs are stateless: each request carries everything the server needs, including authentication, so any server instance can handle it. This is what lets APIs scale out across many machines.

### 1.5 JSON

JSON is the standard format for API data. ASP.NET Core converts C# objects to JSON and back automatically using `System.Text.Json`, with camelCase property names by default.

## 2. Your first API

This chapter creates a project, explains every file in it, and introduces the two ideas everything else in ASP.NET Core builds on: the `WebApplication` host, configured in `Program.cs`, and the middleware pipeline that every request passes through.

### 2.1 Creating and running a project

```bash
dotnet new webapi -n ShopApi
cd ShopApi
dotnet run
```

The console shows the URL the app listens on, such as `http://localhost:5123`. Use `dotnet watch run` during development to restart automatically when you save a file.

| File | Purpose |
| --- | --- |
| `Program.cs` | Configures services and the request pipeline, then starts the app |
| `appsettings.json` | Configuration values (Chapter 6) |
| `appsettings.Development.json` | Overrides used only in development |
| `Properties/launchSettings.json` | Local URLs and environment for `dotnet run` |
| `ShopApi.http` | Sample requests you can send from the editor |
| `ShopApi.csproj` | Project settings and package references |

### 2.2 Program.cs

`Program.cs` has two phases. First you register services with the builder (what the app can use). Then you build the app and configure the pipeline (what happens to each request), map endpoints, and run.

```csharp
var builder = WebApplication.CreateBuilder(args);

// Phase 1: register services
builder.Services.AddOpenApi();
builder.Services.AddProblemDetails();

var app = builder.Build();

// Phase 2: configure the pipeline
if (app.Environment.IsDevelopment())
    app.MapOpenApi();

app.UseHttpsRedirection();

// Endpoints
app.MapGet("/hello", () => "Hello, World!");
app.MapGet("/hello/{name}", (string name) => $"Hello, {name}!");

app.Run();
```

`WebApplication.CreateBuilder` sets up configuration, logging, dependency injection and the Kestrel web server with sensible defaults, so a working API needs only a few lines.

### 2.3 The middleware pipeline

Every request passes through a sequence of middleware components before reaching an endpoint, and the response passes back through them in reverse. Each component can inspect or change the request, pass it on by calling the next component, or stop it and respond immediately. Logging, HTTPS redirection, authentication, CORS and error handling are all middleware.

Order matters, because each component only sees what earlier ones allowed through. The usual order is:

1. Exception handling (`UseExceptionHandler`), so it catches errors from everything after it
2. HTTPS redirection and HSTS
3. Static files, if any
4. Routing (added automatically)
5. CORS
6. Authentication, then authorization
7. Rate limiting, output caching
8. Endpoints

You can write middleware inline with `app.Use`. This example measures how long each request takes:

```csharp
app.Use(async (context, next) =>
{
    var sw = Stopwatch.StartNew();
    await next(context);                         // run the rest of the pipeline
    app.Logger.LogInformation("{Method} {Path} took {Ms} ms",
        context.Request.Method, context.Request.Path, sw.ElapsedMilliseconds);
});
```

For reusable middleware, write a class with an `InvokeAsync(HttpContext context)` method and a constructor that takes `RequestDelegate next`, then register it with `app.UseMiddleware<T>()`.

### 2.4 HttpContext

`HttpContext` holds everything about the current request and response. You rarely need it directly, because model binding (Chapter 5) supplies the values you need, but it is useful in middleware.

```csharp
context.Request.Method        // "GET"
context.Request.Path          // "/api/products/42"
context.Request.Query["page"] // query string value
context.Request.Headers["User-Agent"]
context.User                  // the authenticated user (Chapter 9)
context.Response.StatusCode = 404;
await context.Response.WriteAsJsonAsync(new { message = "Not found" });
```

### 2.5 Sending requests while you develop

The `.http` file lets you send requests from Visual Studio or VS Code (with the REST Client extension) and see the responses beside your code.

```http
@baseUrl = http://localhost:5123

GET {{baseUrl}}/hello/Asha

###

POST {{baseUrl}}/api/products
Content-Type: application/json

{ "name": "Laptop", "price": 55000 }
```

## 3. Routing and Minimal APIs

Routing maps an incoming URL and HTTP method to the code that handles it. Minimal APIs define endpoints directly with `MapGet`, `MapPost` and similar methods, using lambdas or methods as handlers. They need very little ceremony and are the recommended starting point for new APIs.

### 3.1 Mapping endpoints

Each `Map` method takes a route pattern and a handler. The handler’s parameters are filled in automatically from the route, query string, body or services, and its return value becomes the response.

```csharp
var products = new List<Product> { new(1, "Laptop", 55000m), new(2, "Mouse", 800m) };

app.MapGet("/api/products", () => products);

app.MapGet("/api/products/{id}", (int id) =>
    products.FirstOrDefault(p => p.Id == id) is { } product
        ? Results.Ok(product)
        : Results.NotFound());

app.MapPost("/api/products", (Product product) =>
{
    products.Add(product);
    return Results.Created($"/api/products/{product.Id}", product);
});

app.MapDelete("/api/products/{id}", (int id) =>
    products.RemoveAll(p => p.Id == id) > 0 ? Results.NoContent() : Results.NotFound());

public record Product(int Id, string Name, decimal Price);
```

### 3.2 Route templates and constraints

Route parameters are written in braces. A constraint after a colon restricts what matches; if it fails, the route does not match and the request falls through to a 404. Constraints are for routing, not validation, so keep them simple.

```csharp
app.MapGet("/api/products/{id:int}", (int id) => ...);           // integers only
app.MapGet("/api/users/{name:alpha:minlength(3)}", (string name) => ...);
app.MapGet("/api/files/{*path}", (string path) => ...);          // catch-all
app.MapGet("/api/reports/{year:int}/{month:int?}", (int year, int? month) => ...);  // optional
```

| Constraint | Matches |
| --- | --- |
| `int`, `long`, `decimal`, `bool`, `guid`, `datetime` | Values of that type |
| `alpha` | Letters only |
| `min(1)`, `max(100)`, `range(1,100)` | Numeric bounds |
| `minlength(3)`, `maxlength(20)`, `length(5)` | String length |
| `regex(^\d{{6}}$)` | A regular expression |

### 3.3 Returning results

A handler can return a plain object (serialised as JSON with status 200), a string (plain text), or an `IResult` from the `Results` or `TypedResults` class to control the status code and headers. `TypedResults` is preferred because the return types appear in the OpenAPI document and are easier to unit test.

```csharp
app.MapGet("/api/products/{id:int}",
    Results<Ok<Product>, NotFound> (int id) =>
        products.FirstOrDefault(p => p.Id == id) is { } p
            ? TypedResults.Ok(p)
            : TypedResults.NotFound());
```

| Method | Status |
| --- | --- |
| `TypedResults.Ok(value)` | 200 |
| `TypedResults.Created(uri, value)` | 201 |
| `TypedResults.NoContent()` | 204 |
| `TypedResults.BadRequest(error)` | 400 |
| `TypedResults.ValidationProblem(errors)` | 400 with validation details |
| `TypedResults.Unauthorized()` / `Forbid()` | 401 / 403 |
| `TypedResults.NotFound()` | 404 |
| `TypedResults.Conflict()` | 409 |
| `TypedResults.Problem(detail, statusCode: 500)` | Any status with ProblemDetails |
| `TypedResults.File(bytes, "application/pdf")` | A file download |

### 3.4 Route groups

A route group shares a URL prefix and settings, such as authorization or tags, across related endpoints. Combined with an extension method, groups keep `Program.cs` short as the API grows.

```csharp
// ProductEndpoints.cs
public static class ProductEndpoints
{
    public static RouteGroupBuilder MapProductEndpoints(this IEndpointRouteBuilder app)
    {
        var group = app.MapGroup("/api/products").WithTags("Products");

        group.MapGet("/", GetAll);
        group.MapGet("/{id:int}", GetById);
        group.MapPost("/", Create).RequireAuthorization();

        return group;
    }

    static Ok<List<Product>> GetAll(IProductService service) => TypedResults.Ok(service.GetAll());

    static Results<Ok<Product>, NotFound> GetById(int id, IProductService service) =>
        service.Find(id) is { } p ? TypedResults.Ok(p) : TypedResults.NotFound();

    static Created<Product> Create(Product product, IProductService service)
    {
        service.Add(product);
        return TypedResults.Created($"/api/products/{product.Id}", product);
    }
}

// Program.cs
app.MapProductEndpoints();
```

### 3.5 Endpoint metadata and filters

Fluent methods attach metadata used by OpenAPI, authorization, CORS and other features. Endpoint filters run code before and after a handler, similar to middleware but for specific endpoints, which is useful for validation and logging.

```csharp
app.MapGet("/api/admin/stats", GetStats)
   .WithName("GetStats")
   .WithSummary("Returns usage statistics")
   .RequireAuthorization("AdminOnly")
   .RequireRateLimiting("fixed")
   .AddEndpointFilter(async (ctx, next) =>
   {
       var result = await next(ctx);
       ctx.HttpContext.Response.Headers["X-Generated"] = DateTime.UtcNow.ToString("o");
       return result;
   });
```

## 4. Controllers

Controllers are the older, class-based way to build APIs in ASP.NET Core and remain widely used, especially in existing enterprise codebases. A controller groups related endpoints (called actions) as methods on a class, with routes and behaviour defined by attributes. Everything else in this handbook works the same with either style.

### 4.1 Setting up controllers

Register controller services and map them in `Program.cs`. Controllers are discovered automatically from classes that inherit `ControllerBase`.

```csharp
builder.Services.AddControllers();

var app = builder.Build();
app.MapControllers();
```

### 4.2 A complete controller

The `[ApiController]` attribute enables API-friendly behaviour: automatic 400 responses for invalid input, binding complex types from the body, and ProblemDetails for errors. `[Route]` sets the base URL, and `[controller]` is replaced by the class name without the `Controller` suffix.

```csharp
[ApiController]
[Route("api/[controller]")]            // api/products
public class ProductsController(IProductService service) : ControllerBase
{
    [HttpGet]
    public ActionResult<IEnumerable<ProductDto>> GetAll() => Ok(service.GetAll());

    [HttpGet("{id:int}")]
    public ActionResult<ProductDto> GetById(int id)
    {
        var product = service.Find(id);
        return product is null ? NotFound() : Ok(product);
    }

    [HttpPost]
    public ActionResult<ProductDto> Create(CreateProductRequest request)
    {
        var created = service.Create(request);
        return CreatedAtAction(nameof(GetById), new { id = created.Id }, created);
    }

    [HttpPut("{id:int}")]
    public IActionResult Update(int id, UpdateProductRequest request)
        => service.Update(id, request) ? NoContent() : NotFound();

    [HttpDelete("{id:int}")]
    public IActionResult Delete(int id)
        => service.Delete(id) ? NoContent() : NotFound();
}
```

`CreatedAtAction` returns 201 with a `Location` header pointing to the new resource, built from the named action.

### 4.3 Action return types

| Return type | Use when |
| --- | --- |
| `ActionResult<T>` | The action returns data of type `T` or an error result; the usual choice |
| `IActionResult` | The action returns only status results, such as `NoContent()` |
| `T` | The action always succeeds with 200 |
| `Task<ActionResult<T>>` | Any of the above, asynchronously |

`ControllerBase` provides helper methods that match the HTTP status codes: `Ok`, `Created`, `CreatedAtAction`, `NoContent`, `BadRequest`, `NotFound`, `Conflict`, `Unauthorized`, `Forbid`, `Problem` and `ValidationProblem`.

### 4.4 Useful attributes

| Attribute | Purpose |
| --- | --- |
| `[HttpGet]`, `[HttpPost]`, `[HttpPut]`, `[HttpPatch]`, `[HttpDelete]` | HTTP method and optional route |
| `[Route("...")]` | Route template for a controller or action |
| `[FromRoute]`, `[FromQuery]`, `[FromBody]`, `[FromHeader]`, `[FromServices]` | Where a parameter comes from (Chapter 5) |
| `[Authorize]`, `[AllowAnonymous]` | Access control (Chapter 9) |
| `[ProducesResponseType(404)]` | Documents a possible response for OpenAPI |
| `[Consumes("application/json")]` | Accepted request content type |

### 4.5 Filters

Filters run code around controller actions. Action filters run before and after an action; exception filters handle errors; authorization filters run first. Register a filter globally, on a controller, or on one action.

```csharp
public class LogActionFilter(ILogger<LogActionFilter> logger) : IActionFilter
{
    public void OnActionExecuting(ActionExecutingContext context)
        => logger.LogInformation("Running {Action}", context.ActionDescriptor.DisplayName);

    public void OnActionExecuted(ActionExecutedContext context) { }
}

builder.Services.AddControllers(o => o.Filters.Add<LogActionFilter>());
```

### 4.6 Minimal APIs or controllers?

Both are fully supported and perform well. Minimal APIs are the default for new projects and have less ceremony; controllers suit teams that prefer class-based organisation or work in existing codebases that already use them. You can mix both in one application.

|  | Minimal APIs | Controllers |
| --- | --- | --- |
| Code style | Lambdas or static methods, grouped with route groups | Classes and methods with attributes |
| Boilerplate | Very little | More |
| Cross-cutting logic | Endpoint filters, middleware | Action filters, middleware |
| Native AOT support | Yes | No |
| Common in | New projects, microservices | Existing and enterprise projects |

## 5. Model binding, DTOs and validation

An API must turn raw HTTP input into C# objects, check that the input is valid, and avoid exposing its internal data model. Model binding does the first job automatically, data transfer objects (DTOs) define the shape of input and output, and validation rejects bad input before it reaches your business logic.

### 5.1 Where parameters come from

ASP.NET Core fills handler parameters from different parts of the request. It infers the source in most cases: route values for names in the route template, the body for complex types, services for registered interfaces, and the query string for everything else. Attributes make the source explicit.

```csharp
app.MapGet("/api/products/{id:int}", (
    int id,                                   // route
    [FromQuery] bool includeReviews,          // ?includeReviews=true
    [FromHeader(Name = "X-Client")] string? client,
    IProductService service,                  // dependency injection
    CancellationToken ct) => ...);            // request cancellation, supplied automatically

app.MapPost("/api/products", (CreateProductRequest request) => ...);   // JSON body
```

| Source | Attribute | Example |
| --- | --- | --- |
| Route | `[FromRoute]` | `/products/{id}` |
| Query string | `[FromQuery]` | `?page=2&size=20` |
| Body (JSON) | `[FromBody]` | Request content |
| Header | `[FromHeader]` | `X-Request-Id: abc` |
| Form | `[FromForm]` | HTML forms and file uploads |
| Services | `[FromServices]` | Registered dependencies |

`[AsParameters]` binds several parameters from one class, which keeps handlers tidy when there are many query values:

```csharp
public record ProductQuery(string? Search, string? Category, int Page = 1, int PageSize = 20);

app.MapGet("/api/products", ([AsParameters] ProductQuery query, IProductService s) => s.Search(query));
```

### 5.2 DTOs: separate input, output and storage

A DTO is a simple class or record that defines exactly what an endpoint accepts or returns. Never accept or return your database entities directly. Doing so lets clients set fields they should not (such as `IsAdmin` or `Id`), leaks internal details, and ties your public API to your database schema.

```csharp
// Database entity: internal
public class Product
{
    public int Id { get; set; }
    public string Name { get; set; } = "";
    public decimal Price { get; set; }
    public decimal CostPrice { get; set; }       // must never be exposed
    public DateTime CreatedAt { get; set; }
}

// Request DTOs: what clients may send
public record CreateProductRequest(string Name, decimal Price);
public record UpdateProductRequest(string Name, decimal Price);

// Response DTO: what clients receive
public record ProductResponse(int Id, string Name, decimal Price);
```

Map between entities and DTOs with small methods. Manual mapping is explicit and fast; libraries such as Mapster or Mapperly can generate it if there are many types.

```csharp
public static class ProductMappings
{
    public static ProductResponse ToResponse(this Product p) => new(p.Id, p.Name, p.Price);

    public static Product ToEntity(this CreateProductRequest r) => new()
    {
        Name = r.Name,
        Price = r.Price,
        CreatedAt = DateTime.UtcNow
    };
}
```

### 5.3 Validation with data annotations

Data annotation attributes declare rules on DTO properties. Controllers with `[ApiController]` validate automatically and return 400 with details. In .NET 10, Minimal APIs gain the same built-in validation after you call `AddValidation()`.

```csharp
builder.Services.AddValidation();   // Minimal API validation (.NET 10)

public record CreateProductRequest(
    [Required, StringLength(100, MinimumLength = 2)] string Name,
    [Range(1, 1_000_000)] decimal Price,
    [EmailAddress] string? SupplierEmail);
```

An invalid request receives a standard validation response:

```json
{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.1",
  "title": "One or more validation errors occurred.",
  "status": 400,
  "errors": {
    "Name": ["The Name field is required."],
    "Price": ["The field Price must be between 1 and 1000000."]
  }
}
```

| Attribute | Rule |
| --- | --- |
| `[Required]` | Must be present and not empty |
| `[StringLength(max, MinimumLength = n)]` | Length limits |
| `[Range(min, max)]` | Numeric range |
| `[RegularExpression(pattern)]` | Matches a pattern |
| `[EmailAddress]`, `[Phone]`, `[Url]` | Format checks |
| `[Compare("Other")]` | Must equal another property |
| `[MinLength(n)]`, `[MaxLength(n)]` | Collection or string length |

### 5.4 Validation with FluentValidation

For complex rules, such as conditions that depend on other fields or checks against the database, the FluentValidation library expresses validation in code. Install `FluentValidation.DependencyInjectionExtensions`, write a validator, and call it from the endpoint or an endpoint filter.

```csharp
public class CreateOrderValidator : AbstractValidator<CreateOrderRequest>
{
    public CreateOrderValidator()
    {
        RuleFor(x => x.CustomerId).GreaterThan(0);
        RuleFor(x => x.Items).NotEmpty().WithMessage("An order needs at least one item.");
        RuleForEach(x => x.Items).ChildRules(item =>
        {
            item.RuleFor(i => i.Quantity).InclusiveBetween(1, 100);
        });
        RuleFor(x => x.DeliveryDate).GreaterThan(DateTime.Today).When(x => x.DeliveryDate.HasValue);
    }
}

builder.Services.AddValidatorsFromAssemblyContaining<Program>();

app.MapPost("/api/orders", async (CreateOrderRequest req, IValidator<CreateOrderRequest> validator) =>
{
    var result = await validator.ValidateAsync(req);
    if (!result.IsValid)
        return Results.ValidationProblem(result.ToDictionary());
    // ... create the order
    return Results.Created();
});
```

### 5.5 File uploads

Uploaded files arrive as `IFormFile`. Always check the size and type, never trust the client-supplied file name, and store files outside the web root or in blob storage.

```csharp
app.MapPost("/api/uploads", async (IFormFile file) =>
{
    if (file.Length > 5 * 1024 * 1024)
        return Results.BadRequest("Maximum size is 5 MB.");

    var safeName = $"{Guid.NewGuid()}{Path.GetExtension(file.FileName)}";
    await using var stream = File.Create(Path.Combine("uploads", safeName));
    await file.CopyToAsync(stream);
    return Results.Ok(new { safeName });
}).DisableAntiforgery();
```

## 6. Configuration, environments and dependency injection

A real API needs settings that differ between your laptop, a test server and production: connection strings, API keys, feature switches. It also needs a clean way to create and share services. ASP.NET Core handles both through its configuration system and built-in dependency injection container.

### 6.1 Configuration sources

Configuration is a set of key-value pairs merged from several sources. Later sources override earlier ones, so a value in an environment variable beats the same value in `appsettings.json`.

1. `appsettings.json`
2. `appsettings.{Environment}.json`, such as `appsettings.Development.json`
3. User secrets (development only)
4. Environment variables
5. Command-line arguments

```json
{
  "ConnectionStrings": {
    "Default": "Data Source=shop.db"
  },
  "Email": {
    "SmtpHost": "smtp.example.com",
    "Port": 587,
    "From": "noreply@example.com"
  },
  "Features": { "EnableReviews": true }
}
```

Read values with the indexer or helper methods. Nested keys are joined with `:`; in environment variables use a double underscore instead (`Email__SmtpHost`).

```csharp
string? cs = builder.Configuration.GetConnectionString("Default");
string? host = builder.Configuration["Email:SmtpHost"];
int port = builder.Configuration.GetValue<int>("Email:Port");
```

### 6.2 The options pattern

Rather than reading strings throughout your code, bind a configuration section to a class and inject it. This gives you strong typing, a single place to validate settings, and easy testing.

```csharp
public class EmailOptions
{
    public const string Section = "Email";

    [Required] public string SmtpHost { get; set; } = "";
    [Range(1, 65535)] public int Port { get; set; }
    [Required, EmailAddress] public string From { get; set; } = "";
}

builder.Services.AddOptions<EmailOptions>()
    .BindConfiguration(EmailOptions.Section)
    .ValidateDataAnnotations()
    .ValidateOnStart();                 // fail at startup, not on first use

public class EmailSender(IOptions<EmailOptions> options)
{
    private readonly EmailOptions _settings = options.Value;
}
```

Use `IOptions<T>` for settings read once, `IOptionsSnapshot<T>` to re-read per request, and `IOptionsMonitor<T>` to react to changes while the app runs.

### 6.3 Environments

The `ASPNETCORE_ENVIRONMENT` variable sets the environment name: usually `Development`, `Staging` or `Production` (the default if unset). Use it to enable development-only features such as detailed errors and the OpenAPI document.

```csharp
if (app.Environment.IsDevelopment())
{
    app.MapOpenApi();
}
else
{
    app.UseExceptionHandler();
    app.UseHsts();
}
```

### 6.4 Secrets

Never commit passwords, keys or connection strings with credentials to source control. In development, use the Secret Manager, which stores values outside the project folder. In production, use environment variables or a secret store such as Azure Key Vault or AWS Secrets Manager.

```bash
dotnet user-secrets init
dotnet user-secrets set "Jwt:Key" "a-long-random-development-key"
dotnet user-secrets list
```

### 6.5 Dependency injection in web apps

Register services in `Program.cs` and ASP.NET Core supplies them to endpoints, controllers, middleware and other services. Service lifetimes matter more in web apps because a scope corresponds to one HTTP request.

```csharp
builder.Services.AddSingleton<IClock, SystemClock>();          // one for the whole app
builder.Services.AddScoped<IProductService, ProductService>(); // one per HTTP request
builder.Services.AddTransient<IPriceCalculator, PriceCalculator>(); // new each time

builder.Services.AddHttpClient<IWeatherClient, WeatherClient>(c =>
    c.BaseAddress = new Uri("https://api.weather.example/"));
```

| Lifetime | Created | Typical services |
| --- | --- | --- |
| Singleton | Once, on first use | Caches, configuration wrappers, `HttpClient` factories |
| Scoped | Once per HTTP request | `DbContext`, repositories, unit of work, current-user services |
| Transient | Every time it is requested | Lightweight stateless helpers |

A service must not depend on another service with a shorter lifetime. Injecting a scoped `DbContext` into a singleton, for example, keeps one context alive for the whole app and breaks under concurrent requests. Development mode detects many of these mistakes at startup.

Keyed services let you register several implementations of one interface and choose by key:

```csharp
builder.Services.AddKeyedScoped<IPaymentGateway, RazorpayGateway>("razorpay");
builder.Services.AddKeyedScoped<IPaymentGateway, StripeGateway>("stripe");

app.MapPost("/api/pay", ([FromKeyedServices("razorpay")] IPaymentGateway gateway) => ...);
```

## 7. Data access with ORMs: EF Core and Dapper

An object-relational mapper (ORM) connects C# objects to database tables so you can store and query data without writing most of the database code yourself. Entity Framework Core (EF Core) is the full-featured ORM from Microsoft and the default choice for ASP.NET Core. Dapper is a lightweight “micro-ORM” that maps the results of queries you write to objects. This chapter focuses on EF Core and finishes with Dapper. The SQL language itself is covered in the separate database handbook.

Examples use SQLite because it needs no server; switching to SQL Server or PostgreSQL changes only the provider package and connection string.

### 7.1 Setting up EF Core

Install a provider package and the design-time tools, then define entities and a `DbContext`. The context represents a session with the database; each `DbSet<T>` property represents a table.

```bash
dotnet add package Microsoft.EntityFrameworkCore.Sqlite
dotnet add package Microsoft.EntityFrameworkCore.Design
dotnet tool install --global dotnet-ef
```

```csharp
public class Product
{
    public int Id { get; set; }                       // primary key by convention
    public string Name { get; set; } = "";
    public decimal Price { get; set; }
    public int CategoryId { get; set; }               // foreign key
    public Category Category { get; set; } = null!;   // navigation property
}

public class Category
{
    public int Id { get; set; }
    public string Name { get; set; } = "";
    public List<Product> Products { get; set; } = [];
}

public class ShopDbContext(DbContextOptions<ShopDbContext> options) : DbContext(options)
{
    public DbSet<Product> Products => Set<Product>();
    public DbSet<Category> Categories => Set<Category>();
}
```

Register the context with dependency injection. It is registered as scoped, so each HTTP request gets its own instance.

```csharp
builder.Services.AddDbContext<ShopDbContext>(options =>
    options.UseSqlite(builder.Configuration.GetConnectionString("Default")));
```

| Database | Provider package | Configure with |
| --- | --- | --- |
| SQLite | `Microsoft.EntityFrameworkCore.Sqlite` | `UseSqlite` |
| SQL Server / Azure SQL | `Microsoft.EntityFrameworkCore.SqlServer` | `UseSqlServer` |
| PostgreSQL | `Npgsql.EntityFrameworkCore.PostgreSQL` | `UseNpgsql` |
| MySQL | `Pomelo.EntityFrameworkCore.MySql` | `UseMySql` |
| In-memory (tests only) | `Microsoft.EntityFrameworkCore.InMemory` | `UseInMemoryDatabase` |

### 7.2 Configuring the model

EF Core follows conventions: a property named `Id` is the key, `CategoryId` plus a `Category` navigation forms a relationship. Override conventions with the fluent API in `OnModelCreating`, or with attributes. The fluent API keeps entities clean and is more powerful.

```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    modelBuilder.Entity<Product>(e =>
    {
        e.Property(p => p.Name).HasMaxLength(200).IsRequired();
        e.Property(p => p.Price).HasPrecision(18, 2);
        e.HasIndex(p => p.Name);
        e.HasOne(p => p.Category)
         .WithMany(c => c.Products)
         .HasForeignKey(p => p.CategoryId)
         .OnDelete(DeleteBehavior.Restrict);
    });

    modelBuilder.ApplyConfigurationsFromAssembly(typeof(ShopDbContext).Assembly);
}
```

For larger models, move each entity’s configuration into its own `IEntityTypeConfiguration<T>` class; the last line above picks them all up.

### 7.3 Migrations

Migrations keep the database schema in step with your model. Each time you change entities, add a migration, which records the change as C# code, then apply it to the database.

```bash
dotnet ef migrations add InitialCreate     # generate a migration from model changes
dotnet ef database update                  # apply pending migrations
dotnet ef migrations remove                # undo the last unapplied migration
dotnet ef migrations script --idempotent   # SQL script for production deployment
```

Commit migrations to source control. In production, prefer applying them with a generated script or a migration bundle (`dotnet ef migrations bundle`) as a deployment step, rather than calling `Database.Migrate()` at startup.

### 7.4 Create, read, update and delete

The context tracks entities it loads. You change objects in C#, then `SaveChangesAsync` works out what changed and writes everything in one transaction.

```csharp
public class ProductService(ShopDbContext db)
{
    public async Task<List<ProductResponse>> GetAllAsync(CancellationToken ct) =>
        await db.Products
            .AsNoTracking()
            .OrderBy(p => p.Name)
            .Select(p => new ProductResponse(p.Id, p.Name, p.Price))
            .ToListAsync(ct);

    public async Task<Product?> FindAsync(int id, CancellationToken ct) =>
        await db.Products.FindAsync([id], ct);

    public async Task<Product> CreateAsync(CreateProductRequest req, CancellationToken ct)
    {
        var product = new Product { Name = req.Name, Price = req.Price, CategoryId = req.CategoryId };
        db.Products.Add(product);
        await db.SaveChangesAsync(ct);      // product.Id is set after saving
        return product;
    }

    public async Task<bool> UpdatePriceAsync(int id, decimal price, CancellationToken ct)
    {
        var product = await db.Products.FindAsync([id], ct);
        if (product is null) return false;
        product.Price = price;              // change tracking notices this
        await db.SaveChangesAsync(ct);
        return true;
    }

    public async Task<bool> DeleteAsync(int id, CancellationToken ct) =>
        await db.Products.Where(p => p.Id == id).ExecuteDeleteAsync(ct) > 0;
}
```

`ExecuteUpdateAsync` and `ExecuteDeleteAsync` change many rows in one database command without loading them first:

```csharp
await db.Products
    .Where(p => p.CategoryId == 3)
    .ExecuteUpdateAsync(s => s.SetProperty(p => p.Price, p => p.Price * 1.1m), ct);
```

### 7.5 Querying with LINQ

LINQ queries on a `DbSet` are translated into SQL and run in the database. Everything from Chapter 14 of the C# Handbook applies; the difference is that the query runs when you call an async terminal method such as `ToListAsync`, `FirstOrDefaultAsync`, `CountAsync` or `AnyAsync`.

```csharp
var page = await db.Products
    .Where(p => p.Price < 10_000 && p.Name.Contains(search))
    .OrderByDescending(p => p.Price)
    .Skip((pageNumber - 1) * pageSize)
    .Take(pageSize)
    .Select(p => new { p.Name, p.Price, Category = p.Category.Name })
    .ToListAsync(ct);

var countsByCategory = await db.Categories
    .Select(c => new { c.Name, Count = c.Products.Count })
    .ToListAsync(ct);
```

If EF Core cannot translate part of a query, it throws an exception rather than silently loading the whole table. Rewrite the expression, or call `AsEnumerable()` deliberately once the remaining data is small.

### 7.6 Loading related data

Navigation properties are not loaded automatically. Choose how to load them:

- **Projection** with `Select` loads exactly the fields you need from several tables. It is usually the best choice for API responses.
- **Eager loading** with `Include` and `ThenInclude` loads whole related entities.
- **Explicit loading** loads a navigation later with `Entry(...).Collection(...).LoadAsync()`.

```csharp
var categories = await db.Categories
    .Include(c => c.Products)
    .AsSplitQuery()                 // avoids duplicated rows when including collections
    .ToListAsync(ct);
```

Avoid the “N+1” problem: loading a list and then querying related data separately for each item. Use projection or `Include` so it happens in one query.

### 7.7 Relationships

| Relationship | Entities | Configuration |
| --- | --- | --- |
| One-to-many | `Category` has many `Product` | `HasOne(p => p.Category).WithMany(c => c.Products)` |
| One-to-one | `User` has one `Profile` | `HasOne(u => u.Profile).WithOne(p => p.User).HasForeignKey<Profile>(p => p.UserId)` |
| Many-to-many | `Student` and `Course` | Collections on both sides; EF Core creates the join table automatically |

```csharp
public class Student { public int Id { get; set; } public List<Course> Courses { get; set; } = []; }
public class Course  { public int Id { get; set; } public List<Student> Students { get; set; } = []; }
```

### 7.8 Tracking, transactions and concurrency

By default, queries return tracked entities so changes can be saved. For read-only queries, `AsNoTracking()` is faster and uses less memory.

`SaveChangesAsync` wraps its work in a transaction. When several saves must succeed or fail together, start an explicit transaction:

```csharp
await using var tx = await db.Database.BeginTransactionAsync(ct);
// ... several operations and SaveChangesAsync calls
await tx.CommitAsync(ct);
```

Optimistic concurrency prevents two users from silently overwriting each other’s changes. Add a concurrency token; if the row changed since it was loaded, `SaveChangesAsync` throws `DbUpdateConcurrencyException`, which you can turn into a 409 Conflict.

```csharp
public class Product
{
    // ...
    [Timestamp] public byte[] RowVersion { get; set; } = [];   // SQL Server rowversion
}
```

### 7.9 Useful EF Core features

- **Global query filters** apply a condition to every query, for example soft delete or multi-tenancy: `e.HasQueryFilter(p => !p.IsDeleted)`.
- **Interceptors** run code around saves, for example to set `CreatedAt` and `UpdatedAt` automatically.
- **Seeding** with `UseSeeding` / `UseAsyncSeeding` inserts starting data.
- **Raw SQL** with `FromSql($"...")` and `SqlQuery<T>` runs hand-written queries safely; interpolated values become parameters.
- **Logging**: `options.LogTo(Console.WriteLine)` in development shows the SQL each query generates, which is the best way to spot slow queries.

### 7.10 Dapper

Dapper extends a database connection with methods that run a SQL query and map each row to an object. It has no change tracking, migrations or LINQ translation, which makes it very fast and fully predictable. Many teams use EF Core for most work and Dapper for complex reports or performance-critical reads.

```bash
dotnet add package Dapper
dotnet add package Microsoft.Data.Sqlite
```

```csharp
using Dapper;
using Microsoft.Data.Sqlite;

public class ProductReadRepository(IConfiguration config)
{
    private SqliteConnection Open() => new(config.GetConnectionString("Default"));

    public async Task<IEnumerable<ProductResponse>> GetCheapAsync(decimal maxPrice)
    {
        await using var conn = Open();
        return await conn.QueryAsync<ProductResponse>(
            "SELECT Id, Name, Price FROM Products WHERE Price <= @maxPrice ORDER BY Price",
            new { maxPrice });                       // parameters prevent SQL injection
    }

    public async Task<int> RenameAsync(int id, string name)
    {
        await using var conn = Open();
        return await conn.ExecuteAsync(
            "UPDATE Products SET Name = @name WHERE Id = @id", new { id, name });
    }
}
```

| Method | Returns |
| --- | --- |
| `QueryAsync<T>` | All rows as `IEnumerable<T>` |
| `QueryFirstOrDefaultAsync<T>` | The first row or `default` |
| `QuerySingleAsync<T>` | Exactly one row (throws otherwise) |
| `ExecuteAsync` | Number of rows affected |
| `ExecuteScalarAsync<T>` | A single value, such as a count |
| `QueryMultipleAsync` | Several result sets from one command |

Always pass values as parameters (an anonymous object, as above). Never build SQL by concatenating user input, which opens the door to SQL injection.

### 7.11 EF Core or Dapper?

|  | EF Core | Dapper |
| --- | --- | --- |
| You write SQL | Rarely (LINQ is translated) | Always |
| Change tracking and saving object graphs | Yes | No |
| Migrations | Yes | No (use a separate tool) |
| Performance | Very good | Excellent |
| Best for | Most application CRUD and business logic | Reports, complex queries, hot read paths |

## 8. Error handling and logging

Things will go wrong in production: invalid input, missing records, database outages, bugs. A professional API handles every failure the same way, returning a consistent error format without leaking internal details, and records enough information to diagnose the problem later.

### 8.1 ProblemDetails

ProblemDetails (RFC 9457) is the standard JSON format for HTTP API errors. ASP.NET Core uses it for validation errors and can use it for every error once you register the service.

```csharp
builder.Services.AddProblemDetails();
```

```json
{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.5",
  "title": "Not Found",
  "status": 404,
  "detail": "Product 42 does not exist.",
  "instance": "/api/products/42",
  "traceId": "00-4bf92f3577b34da6..."
}
```

Return ProblemDetails for expected failures from your endpoints:

```csharp
return TypedResults.Problem(
    title: "Insufficient stock",
    detail: $"Only {stock} units of product {id} are available.",
    statusCode: StatusCodes.Status409Conflict);
```

### 8.2 Handling unexpected exceptions globally

Unhandled exceptions should never reach the client as a stack trace. Register exception-handling middleware first in the pipeline so it catches everything after it. In production it returns a generic 500 ProblemDetails; in development the developer exception page shows full details.

```csharp
builder.Services.AddProblemDetails();
builder.Services.AddExceptionHandler<GlobalExceptionHandler>();

var app = builder.Build();
app.UseExceptionHandler();
app.UseStatusCodePages();    // ProblemDetails for empty error responses such as 404
```

An `IExceptionHandler` lets you map your own exception types to specific status codes:

```csharp
public class GlobalExceptionHandler(ILogger<GlobalExceptionHandler> logger,
                                    IProblemDetailsService problemDetails) : IExceptionHandler
{
    public async ValueTask<bool> TryHandleAsync(HttpContext context, Exception ex, CancellationToken ct)
    {
        var (status, title) = ex switch
        {
            NotFoundException       => (404, "Resource not found"),
            ValidationException     => (400, "Validation failed"),
            ConflictException       => (409, "Conflict"),
            _                       => (500, "An unexpected error occurred")
        };

        if (status == 500)
            logger.LogError(ex, "Unhandled exception");

        context.Response.StatusCode = status;
        return await problemDetails.TryWriteAsync(new ProblemDetailsContext
        {
            HttpContext = context,
            Exception = ex,
            ProblemDetails = { Title = title, Status = status,
                               Detail = status == 500 ? null : ex.Message }
        });
    }
}
```

Never include exception messages or stack traces in 500 responses in production; they can reveal file paths, SQL or other sensitive information.

### 8.3 Exceptions or result objects?

Throwing exceptions for expected outcomes, such as “not found” or “email already taken”, is common but makes control flow harder to follow. An alternative is to return a result object from services and translate it to an HTTP response at the endpoint. Libraries such as ErrorOr, FluentResults and OneOf provide ready-made result types. Either approach works; be consistent across the codebase.

```csharp
public async Task<Result<Product>> CreateAsync(CreateProductRequest req)
{
    if (await db.Products.AnyAsync(p => p.Name == req.Name))
        return Result<Product>.Fail("A product with this name already exists.");
    // ...
    return Result<Product>.Ok(product);
}
```

### 8.4 Logging

ASP.NET Core includes logging through `ILogger<T>`, which you inject into any class. Log at the right level, and always use message templates with named placeholders: logging providers store the values as separate fields, so you can search for all requests for product 42 rather than parsing text.

```csharp
public class OrderService(ILogger<OrderService> logger)
{
    public async Task PlaceAsync(Order order)
    {
        logger.LogInformation("Placing order {OrderId} for customer {CustomerId}", order.Id, order.CustomerId);
        try
        {
            // ...
        }
        catch (Exception ex)
        {
            logger.LogError(ex, "Failed to place order {OrderId}", order.Id);
            throw;
        }
    }
}
```

| Level | Use for |
| --- | --- |
| `Trace` / `Debug` | Detailed diagnostic information during development |
| `Information` | Normal significant events: request handled, order placed |
| `Warning` | Unusual but handled situations: retry needed, slow query |
| `Error` | Failures of the current operation |
| `Critical` | Failures that need immediate attention: database unavailable |

Set minimum levels per category in `appsettings.json` to reduce noise:

```json
"Logging": {
  "LogLevel": {
    "Default": "Information",
    "Microsoft.AspNetCore": "Warning",
    "Microsoft.EntityFrameworkCore.Database.Command": "Warning"
  }
}
```

### 8.5 Structured logging with Serilog

Serilog is a popular logging library that writes structured logs to many destinations (sinks): the console, files, Seq, Elasticsearch, Application Insights and more. Request logging middleware writes one concise line per request instead of several.

```csharp
// dotnet add package Serilog.AspNetCore
builder.Host.UseSerilog((context, config) => config
    .ReadFrom.Configuration(context.Configuration)
    .Enrich.FromLogContext()
    .WriteTo.Console()
    .WriteTo.File("logs/app-.log", rollingInterval: RollingInterval.Day));

var app = builder.Build();
app.UseSerilogRequestLogging();
```

### 8.6 Observability

Logs show what happened; metrics show trends (requests per second, error rate, latency); traces follow one request across several services. OpenTelemetry is the standard for collecting all three, and .NET supports it natively. The .NET Aspire dashboard is a convenient local viewer during development.

```csharp
// dotnet add package OpenTelemetry.Extensions.Hosting
// dotnet add package OpenTelemetry.Instrumentation.AspNetCore
builder.Services.AddOpenTelemetry()
    .WithMetrics(m => m.AddAspNetCoreInstrumentation())
    .WithTracing(t => t.AddAspNetCoreInstrumentation().AddHttpClientInstrumentation())
    .UseOtlpExporter();
```

## 9. Authentication and authorization

Authentication answers “who are you?”; authorization answers “what are you allowed to do?”. In ASP.NET Core, authentication middleware reads credentials from the request (usually a token) and builds a `ClaimsPrincipal` describing the user. Authorization then checks that user against the rules attached to each endpoint. Security mistakes are costly, so prefer built-in, well-tested components over hand-written schemes.

### 9.1 Claims, identities and principals

A claim is a statement about a user, such as their ID, email or role. Claims are collected into a `ClaimsIdentity`, and identities into a `ClaimsPrincipal`, which is available as `HttpContext.User` or as a `ClaimsPrincipal` endpoint parameter.

```csharp
app.MapGet("/api/me", (ClaimsPrincipal user) => new
{
    Id = user.FindFirstValue(ClaimTypes.NameIdentifier),
    Email = user.FindFirstValue(ClaimTypes.Email),
    IsAdmin = user.IsInRole("Admin")
}).RequireAuthorization();
```

### 9.2 JWT bearer authentication

A JSON Web Token (JWT) is a signed token containing claims. The client sends it in the `Authorization: Bearer <token>` header on each request, and the API verifies the signature and expiry without needing a session or database lookup. Tokens are usually issued by an identity provider (Microsoft Entra ID, Auth0, Keycloak, Duende IdentityServer) or by your own login endpoint.

```csharp
// dotnet add package Microsoft.AspNetCore.Authentication.JwtBearer
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidIssuer = builder.Configuration["Jwt:Issuer"],
            ValidateAudience = true,
            ValidAudience = builder.Configuration["Jwt:Audience"],
            ValidateLifetime = true,
            ValidateIssuerSigningKey = true,
            IssuerSigningKey = new SymmetricSecurityKey(
                Encoding.UTF8.GetBytes(builder.Configuration["Jwt:Key"]!))
        };
    });

builder.Services.AddAuthorization();

var app = builder.Build();
app.UseAuthentication();
app.UseAuthorization();
```

When using an external identity provider, you usually set only `options.Authority` and `options.Audience`; the middleware downloads the signing keys automatically.

### 9.3 Issuing your own tokens

For a simple self-contained API, a login endpoint can verify credentials and issue a token. Keep access tokens short-lived (5 to 60 minutes) and store the signing key as a secret, never in source code.

```csharp
public class TokenService(IConfiguration config)
{
    public string CreateToken(User user)
    {
        var claims = new List<Claim>
        {
            new(JwtRegisteredClaimNames.Sub, user.Id.ToString()),
            new(JwtRegisteredClaimNames.Email, user.Email),
            new(ClaimTypes.Role, user.Role)
        };

        var key = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(config["Jwt:Key"]!));
        var token = new JwtSecurityToken(
            issuer: config["Jwt:Issuer"],
            audience: config["Jwt:Audience"],
            claims: claims,
            expires: DateTime.UtcNow.AddMinutes(30),
            signingCredentials: new SigningCredentials(key, SecurityAlgorithms.HmacSha256));

        return new JwtSecurityTokenHandler().WriteToken(token);
    }
}
```

Store passwords only as salted hashes, using `PasswordHasher<T>` from ASP.NET Core Identity or a vetted library. Never store or log plain-text passwords.

### 9.4 ASP.NET Core Identity

ASP.NET Core Identity is a complete membership system: user and role storage in EF Core, password hashing, lockout, email confirmation and two-factor authentication. The Identity API endpoints add ready-made register, login and refresh-token endpoints for APIs and single-page apps.

```csharp
builder.Services.AddDbContext<AppDbContext>(o => o.UseSqlite(cs));
builder.Services.AddAuthorization();
builder.Services.AddIdentityApiEndpoints<IdentityUser>()
    .AddEntityFrameworkStores<AppDbContext>();

var app = builder.Build();
app.MapGroup("/account").MapIdentityApi<IdentityUser>();   // /register, /login, /refresh ...

public class AppDbContext(DbContextOptions<AppDbContext> o) : IdentityDbContext<IdentityUser>(o) { }
```

### 9.5 Protecting endpoints

```csharp
// Minimal APIs
app.MapGet("/api/orders", GetOrders).RequireAuthorization();
app.MapDelete("/api/products/{id}", Delete).RequireAuthorization("AdminOnly");
app.MapGet("/api/health", () => "OK").AllowAnonymous();

var admin = app.MapGroup("/api/admin").RequireAuthorization("AdminOnly");

// Controllers
[Authorize]
public class OrdersController : ControllerBase
{
    [Authorize(Roles = "Admin")]
    [HttpDelete("{id}")] public IActionResult Delete(int id) => NoContent();

    [AllowAnonymous]
    [HttpGet("public")] public IActionResult Public() => Ok();
}
```

To require authentication everywhere by default, set a fallback policy and mark public endpoints with `AllowAnonymous`:

```csharp
builder.Services.AddAuthorizationBuilder()
    .SetFallbackPolicy(new AuthorizationPolicyBuilder().RequireAuthenticatedUser().Build());
```

### 9.6 Roles and policies

Role checks are simple but coarse. Policies name a set of requirements in one place, so endpoints say what they need (“AdminOnly”, “CanEditProducts”) rather than how it is checked.

```csharp
builder.Services.AddAuthorizationBuilder()
    .AddPolicy("AdminOnly", p => p.RequireRole("Admin"))
    .AddPolicy("CanEditProducts", p => p.RequireClaim("permission", "products.edit"))
    .AddPolicy("Adult", p => p.RequireAssertion(ctx =>
        int.TryParse(ctx.User.FindFirstValue("age"), out int age) && age >= 18));
```

For rules that depend on the resource itself, such as “users may edit only their own orders”, use resource-based authorization: inject `IAuthorizationService` and call `AuthorizeAsync(user, order, "OwnsOrder")` after loading the order.

### 9.7 CORS

Browsers block JavaScript on one origin (for example `https://app.example.com`) from calling an API on another unless the API allows it. Cross-Origin Resource Sharing (CORS) configuration tells browsers which origins may call your API. List specific origins; never combine “allow any origin” with credentials.

```csharp
builder.Services.AddCors(o => o.AddPolicy("Frontend", p => p
    .WithOrigins("https://app.example.com", "http://localhost:5173")
    .AllowAnyHeader()
    .AllowAnyMethod()));

app.UseCors("Frontend");     // before authentication and authorization
```

### 9.8 Security checklist

- Always use HTTPS, and enable HSTS in production.
- Validate every input and use DTOs so clients cannot set protected fields (over-posting).
- Use parameterised queries or an ORM; never concatenate input into SQL.
- Check authorization on every endpoint, including that the user owns the resource they request.
- Keep secrets out of source control; rotate keys.
- Apply rate limiting to login and other sensitive endpoints (Chapter 11).
- Return generic error messages; log details server-side only.
- Keep packages updated (`dotnet list package --vulnerable`).

## 10. OpenAPI documentation and versioning

An API is only as useful as its documentation. OpenAPI is the standard, machine-readable description of an HTTP API: its endpoints, parameters, request and response shapes, and security. Tools use it to render interactive documentation, generate client code and run contract tests. Versioning lets the API evolve without breaking existing clients.

### 10.1 Generating an OpenAPI document

ASP.NET Core generates OpenAPI documents with the built-in `Microsoft.AspNetCore.OpenApi` package, included in the `webapi` template. The document is served as JSON, by default at `/openapi/v1.json`.

```csharp
builder.Services.AddOpenApi();

var app = builder.Build();
if (app.Environment.IsDevelopment())
    app.MapOpenApi();            // /openapi/v1.json
```

### 10.2 Interactive documentation UI

The template no longer includes a UI, so add one. Scalar and Swagger UI both render the OpenAPI document as a page where you can read about and try each endpoint.

```csharp
// dotnet add package Scalar.AspNetCore
using Scalar.AspNetCore;

if (app.Environment.IsDevelopment())
{
    app.MapOpenApi();
    app.MapScalarApiReference();     // /scalar
}
```

```csharp
// Alternative: dotnet add package Swashbuckle.AspNetCore.SwaggerUI
app.UseSwaggerUI(o => o.SwaggerEndpoint("/openapi/v1.json", "Shop API v1"));   // /swagger
```

### 10.3 Describing endpoints well

The generated document is only as good as the information you give it. Use `TypedResults` (Chapter 3) so response types are detected automatically, and add names, summaries and tags.

```csharp
app.MapGet("/api/products/{id:int}", GetById)
   .WithName("GetProductById")
   .WithSummary("Get a product")
   .WithDescription("Returns a single product by its ID.")
   .WithTags("Products")
   .Produces<ProductResponse>(StatusCodes.Status200OK)
   .ProducesProblem(StatusCodes.Status404NotFound);
```

For controllers, XML documentation comments become descriptions when `<GenerateDocumentationFile>true</GenerateDocumentationFile>` is set in the project file. `[ProducesResponseType]` documents each possible response.

### 10.4 Documenting authentication

Document transformers modify the generated document. This one adds a bearer token scheme so the UI can send authenticated requests:

```csharp
builder.Services.AddOpenApi(o => o.AddDocumentTransformer((doc, ctx, ct) =>
{
    doc.Components ??= new();
    doc.Components.SecuritySchemes ??= new Dictionary<string, IOpenApiSecurityScheme>();
    doc.Components.SecuritySchemes["Bearer"] = new OpenApiSecurityScheme
    {
        Type = SecuritySchemeType.Http,
        Scheme = "bearer",
        BearerFormat = "JWT"
    };
    return Task.CompletedTask;
}));
```

### 10.5 Versioning

Once clients depend on your API, changing a response shape or removing a field breaks them. Additive changes (new endpoints, new optional fields) are safe; breaking changes need a new version that runs alongside the old one until clients migrate.

| Strategy | Example | Notes |
| --- | --- | --- |
| URL segment | `/api/v1/products` | Most common; visible and easy to test |
| Query string | `/api/products?api-version=1.0` | Keeps URLs stable |
| Header | `X-Api-Version: 1.0` | Clean URLs, less discoverable |
| Media type | `Accept: application/json;v=1` | Most RESTful, most complex |

The `Asp.Versioning.Http` package (for controllers, `Asp.Versioning.Mvc`) implements all of these:

```csharp
// dotnet add package Asp.Versioning.Http
builder.Services.AddApiVersioning(o =>
{
    o.DefaultApiVersion = new ApiVersion(1, 0);
    o.AssumeDefaultVersionWhenUnspecified = true;
    o.ReportApiVersions = true;                       // adds api-supported-versions header
    o.ApiVersionReader = new UrlSegmentApiVersionReader();
});

var versions = app.NewApiVersionSet()
    .HasApiVersion(new ApiVersion(1, 0))
    .HasApiVersion(new ApiVersion(2, 0))
    .Build();

var v1 = app.MapGroup("/api/v{version:apiVersion}/products")
            .WithApiVersionSet(versions).MapToApiVersion(1, 0);
v1.MapGet("/", GetProductsV1);

var v2 = app.MapGroup("/api/v{version:apiVersion}/products")
            .WithApiVersionSet(versions).MapToApiVersion(2, 0);
v2.MapGet("/", GetProductsV2);
```

Mark old versions as deprecated (`HasDeprecatedApiVersion`), announce a retirement date, and remove them only after clients have moved.

## 11. Performance: pagination, caching and rate limiting

A fast API returns only the data a client needs, avoids repeating expensive work, and protects itself from overload. This chapter covers the techniques that matter most in practice, in roughly the order you should apply them.

### 11.1 Async all the way

Every I/O operation (database, HTTP, files) should use the async API and accept the request’s `CancellationToken`. A thread blocked waiting on I/O cannot serve other requests; under load, blocking calls such as `.Result` exhaust the thread pool and the whole API slows down.

```csharp
app.MapGet("/api/products", async (ShopDbContext db, CancellationToken ct) =>
    await db.Products.AsNoTracking().ToListAsync(ct));
```

### 11.2 Pagination

Never return an unbounded list. Offset pagination (`page` and `pageSize`) is simple and lets clients jump to any page. Keyset (cursor) pagination continues from the last item seen; it stays fast on very large tables and does not skip or repeat items when data changes.

```csharp
public record PagedResponse<T>(IReadOnlyList<T> Items, int Page, int PageSize, int TotalCount)
{
    public int TotalPages => (int)Math.Ceiling(TotalCount / (double)PageSize);
}

app.MapGet("/api/products", async (ShopDbContext db, int page = 1, int pageSize = 20, CancellationToken ct = default) =>
{
    pageSize = Math.Clamp(pageSize, 1, 100);          // never trust the client's size
    var query = db.Products.AsNoTracking().OrderBy(p => p.Id);

    var total = await query.CountAsync(ct);
    var items = await query.Skip((page - 1) * pageSize).Take(pageSize)
                           .Select(p => new ProductResponse(p.Id, p.Name, p.Price))
                           .ToListAsync(ct);

    return new PagedResponse<ProductResponse>(items, page, pageSize, total);
});

// Keyset pagination: ?afterId=120&pageSize=20
var next = await db.Products.Where(p => p.Id > afterId).OrderBy(p => p.Id).Take(pageSize).ToListAsync(ct);
```

Combine pagination with filtering and sorting parameters, and always order results so pages are stable.

### 11.3 Caching

Caching stores the result of expensive work so later requests can reuse it. ASP.NET Core offers several layers; choose based on what you cache and how many servers you run.

| Cache | Stores | Best for |
| --- | --- | --- |
| `HybridCache` | Values in memory, optionally backed by Redis | The default choice for caching data in services |
| `IMemoryCache` | Values in this server’s memory | Single-server apps, simple cases |
| `IDistributedCache` (Redis) | Values shared by all servers | Multi-server deployments |
| Output caching | Whole HTTP responses | Public GET endpoints with the same response for everyone |
| HTTP caching headers | Responses in browsers and CDNs | Static or rarely changing data |

`HybridCache` combines fast in-memory caching with an optional distributed cache, and protects against many requests recomputing the same missing value at once (cache stampede).

```csharp
// dotnet add package Microsoft.Extensions.Caching.Hybrid
builder.Services.AddHybridCache();

public class ProductService(ShopDbContext db, HybridCache cache)
{
    public async Task<ProductResponse?> GetAsync(int id, CancellationToken ct) =>
        await cache.GetOrCreateAsync(
            $"product:{id}",
            async token => await db.Products.Where(p => p.Id == id)
                .Select(p => new ProductResponse(p.Id, p.Name, p.Price))
                .FirstOrDefaultAsync(token),
            new HybridCacheEntryOptions { Expiration = TimeSpan.FromMinutes(5) },
            tags: ["products"],
            cancellationToken: ct);

    public async Task InvalidateAsync(int id) => await cache.RemoveAsync($"product:{id}");
}
```

Output caching stores whole responses on the server:

```csharp
builder.Services.AddOutputCache(o => o.AddPolicy("Short", p => p.Expire(TimeSpan.FromSeconds(30))));
app.UseOutputCache();

app.MapGet("/api/categories", GetCategories).CacheOutput("Short");
```

The hard part of caching is invalidation. Prefer short expirations, remove entries when the underlying data changes, and never cache responses that differ per user unless the cache key includes the user.

### 11.4 Rate limiting

Rate limiting caps how many requests a client can make in a period, protecting the API from abuse and accidental overload. Rejected requests receive 429 Too Many Requests.

```csharp
using System.Threading.RateLimiting;

builder.Services.AddRateLimiter(o =>
{
    o.RejectionStatusCode = StatusCodes.Status429TooManyRequests;

    o.AddFixedWindowLimiter("fixed", l =>
    {
        l.PermitLimit = 100;
        l.Window = TimeSpan.FromMinutes(1);
    });

    // Per-client limit, keyed by IP address
    o.AddPolicy("per-ip", ctx => RateLimitPartition.GetSlidingWindowLimiter(
        ctx.Connection.RemoteIpAddress?.ToString() ?? "unknown",
        _ => new SlidingWindowRateLimiterOptions
        {
            PermitLimit = 10, Window = TimeSpan.FromSeconds(10), SegmentsPerWindow = 5
        }));
});

app.UseRateLimiter();
app.MapPost("/account/login", Login).RequireRateLimiting("per-ip");
```

| Algorithm | Behaviour |
| --- | --- |
| Fixed window | N requests per fixed period; simple, allows bursts at window edges |
| Sliding window | Smooths bursts by dividing the window into segments |
| Token bucket | Allows short bursts while enforcing an average rate |
| Concurrency | Limits simultaneous in-flight requests |

### 11.5 Response compression and payload size

Compression shrinks JSON responses considerably. Enable it in the app if no reverse proxy or CDN in front of the API already does so. Also keep payloads small: return DTOs with only the fields clients need, and offer filtering instead of returning everything.

```csharp
builder.Services.AddResponseCompression(o => o.EnableForHttps = true);
app.UseResponseCompression();
```

### 11.6 Database performance

Most slow APIs are slow because of the database. Project to DTOs with `Select`, use `AsNoTracking` for reads, avoid N+1 queries, add indexes for columns you filter and sort on (see the database handbook), and log the generated SQL in development to see what each query actually does.

### 11.7 Measure first

Optimise based on measurements, not guesses. Use the OpenTelemetry metrics from Chapter 8, `dotnet-counters` and `dotnet-trace` for live diagnostics, and load-testing tools such as k6, NBomber or Bombardier to find limits before your users do.

## 12. Testing APIs

Tests let you change code without fear. An API benefits from two kinds: fast unit tests for business logic in isolation, and integration tests that send real HTTP requests to the whole application, including routing, validation, serialisation and the database. Integration tests catch the bugs that matter most in APIs, so do not skip them.

### 12.1 Setting up a test project

```bash
dotnet new xunit -n ShopApi.Tests
dotnet add ShopApi.Tests reference ShopApi
dotnet add ShopApi.Tests package Microsoft.AspNetCore.Mvc.Testing
dotnet add ShopApi.Tests package NSubstitute
dotnet test
```

Integration tests need access to the `Program` class. With top-level statements, add this line at the bottom of `Program.cs`:

```csharp
public partial class Program { }
```

### 12.2 Unit tests

Unit tests target one class with its dependencies replaced by fakes. Arrange the inputs, act by calling the method, and assert on the result. A mocking library such as NSubstitute or Moq creates fake implementations of interfaces.

```csharp
public class PriceCalculatorTests
{
    [Theory]
    [InlineData(1000, 0, 1000)]
    [InlineData(1000, 10, 900)]
    public void Apply_Discount_ReturnsReducedPrice(decimal price, int percent, decimal expected)
    {
        var calc = new PriceCalculator();
        Assert.Equal(expected, calc.ApplyDiscount(price, percent));
    }
}

public class OrderServiceTests
{
    [Fact]
    public async Task Place_WhenOutOfStock_ReturnsFailure()
    {
        var inventory = Substitute.For<IInventory>();
        inventory.GetStockAsync(42).Returns(0);
        var service = new OrderService(inventory);

        var result = await service.PlaceAsync(productId: 42, quantity: 1);

        Assert.False(result.IsSuccess);
        await inventory.DidNotReceive().ReserveAsync(Arg.Any<int>(), Arg.Any<int>());
    }
}
```

Minimal API handlers written as static methods returning `TypedResults` can be unit tested directly:

```csharp
var result = ProductEndpoints.GetById(99, fakeService);
Assert.IsType<NotFound>(result.Result);
```

### 12.3 Integration tests with WebApplicationFactory

`WebApplicationFactory<Program>` starts the real application in memory and provides an `HttpClient` that talks to it without network overhead. You can replace services, such as swapping the database for a test one.

```csharp
public class ProductApiTests(WebApplicationFactory<Program> factory)
    : IClassFixture<WebApplicationFactory<Program>>
{
    [Fact]
    public async Task GetProducts_ReturnsOk()
    {
        var client = factory.CreateClient();

        var response = await client.GetAsync("/api/products");

        response.EnsureSuccessStatusCode();
        var products = await response.Content.ReadFromJsonAsync<List<ProductResponse>>();
        Assert.NotNull(products);
    }

    [Fact]
    public async Task CreateProduct_WithInvalidPrice_Returns400()
    {
        var client = factory.CreateClient();

        var response = await client.PostAsJsonAsync("/api/products", new { Name = "X", Price = -5 });

        Assert.Equal(HttpStatusCode.BadRequest, response.StatusCode);
    }
}
```

### 12.4 Customising the test application

Subclass the factory to change configuration and services for tests, for example to use a separate database and a fake email sender.

```csharp
public class ShopApiFactory : WebApplicationFactory<Program>
{
    protected override void ConfigureWebHost(IWebHostBuilder builder)
    {
        builder.UseEnvironment("Testing");
        builder.ConfigureTestServices(services =>
        {
            services.RemoveAll<DbContextOptions<ShopDbContext>>();
            services.AddDbContext<ShopDbContext>(o => o.UseSqlite("Data Source=test.db"));

            services.RemoveAll<IEmailSender>();
            services.AddSingleton<IEmailSender, FakeEmailSender>();
        });
    }
}
```

To test authenticated endpoints, register a test authentication handler in `ConfigureTestServices` that signs in a fixed user, or generate a valid JWT in the test.

### 12.5 Real databases with Testcontainers

The EF Core in-memory provider behaves differently from a real database, so tests can pass while production fails. Testcontainers starts a real database in a Docker container for the test run and removes it afterwards.

```csharp
// dotnet add package Testcontainers.PostgreSql
public class DatabaseFixture : IAsyncLifetime
{
    public PostgreSqlContainer Db { get; } = new PostgreSqlBuilder().WithImage("postgres:17").Build();

    public Task InitializeAsync() => Db.StartAsync();
    public Task DisposeAsync() => Db.DisposeAsync().AsTask();
}
```

Pass `Db.GetConnectionString()` to the factory’s `AddDbContext` call, apply migrations once, and reset data between tests (the Respawn library helps).

### 12.6 What to test

| Test type | Covers | Speed | How many |
| --- | --- | --- | --- |
| Unit | Business rules, calculations, mapping, validators | Milliseconds | Many |
| Integration | Endpoints end to end: status codes, validation, auth, database | Tens of milliseconds | One or more per endpoint |
| End-to-end | Deployed system with real dependencies | Seconds | A few critical paths |

Test behaviour that clients rely on: status codes, response shapes, validation errors, authorization (a user cannot read another user’s data), and edge cases such as empty lists and missing records.

## 13. Background work and real-time communication

Not all work fits inside a request. Sending emails, processing uploads, generating reports and cleaning up old data should happen in the background so requests return quickly. And some applications need to push updates to clients the moment something changes, rather than waiting for the client to ask.

### 13.1 Hosted services

A hosted service runs alongside the web server for the lifetime of the application. Derive from `BackgroundService` and implement `ExecuteAsync`, which should loop until the stopping token is cancelled.

```csharp
public class CleanupService(IServiceScopeFactory scopes, ILogger<CleanupService> logger) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        using var timer = new PeriodicTimer(TimeSpan.FromHours(1));
        while (await timer.WaitForNextTickAsync(stoppingToken))
        {
            try
            {
                using var scope = scopes.CreateScope();          // scoped services need a scope
                var db = scope.ServiceProvider.GetRequiredService<ShopDbContext>();
                int removed = await db.Sessions
                    .Where(s => s.ExpiresAt < DateTime.UtcNow)
                    .ExecuteDeleteAsync(stoppingToken);
                logger.LogInformation("Removed {Count} expired sessions", removed);
            }
            catch (Exception ex) when (ex is not OperationCanceledException)
            {
                logger.LogError(ex, "Cleanup failed");               // keep the loop alive
            }
        }
    }
}

builder.Services.AddHostedService<CleanupService>();
```

Hosted services are singletons, so they cannot inject scoped services such as `DbContext` directly. Create a scope for each unit of work, as above. Catch exceptions inside the loop; an unhandled exception stops the service.

### 13.2 Background queues

To move work out of a request, put a job on an in-process queue and let a hosted service process it. `Channel<T>` provides a fast, thread-safe queue.

```csharp
public class EmailQueue
{
    private readonly Channel<EmailMessage> _channel = Channel.CreateBounded<EmailMessage>(1000);
    public ValueTask EnqueueAsync(EmailMessage m) => _channel.Writer.WriteAsync(m);
    public IAsyncEnumerable<EmailMessage> ReadAllAsync(CancellationToken ct) => _channel.Reader.ReadAllAsync(ct);
}

public class EmailWorker(EmailQueue queue, IEmailSender sender) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken ct)
    {
        await foreach (var message in queue.ReadAllAsync(ct))
            await sender.SendAsync(message, ct);
    }
}

builder.Services.AddSingleton<EmailQueue>();
builder.Services.AddHostedService<EmailWorker>();

app.MapPost("/api/orders", async (CreateOrderRequest req, EmailQueue emails) =>
{
    // ... save the order
    await emails.EnqueueAsync(new EmailMessage(req.Email, "Order received"));
    return Results.Accepted();
});
```

An in-process queue loses its jobs if the application restarts. For work that must not be lost, use a durable job library or a message broker.

### 13.3 Durable jobs and scheduling

| Tool | Use for |
| --- | --- |
| Hangfire | Persistent background and scheduled jobs with a dashboard, stored in a database |
| Quartz.NET | Advanced scheduling with cron expressions and clustering |
| RabbitMQ, Azure Service Bus, Amazon SQS | Reliable messaging between services; often used with MassTransit or Wolverine |

```csharp
// Hangfire example
BackgroundJob.Enqueue<IReportService>(s => s.GenerateMonthlyAsync());
RecurringJob.AddOrUpdate<ICleanupJob>("nightly-cleanup", j => j.RunAsync(), Cron.Daily(2));
```

### 13.4 Long-running requests

When a client starts work that takes more than a few seconds, return 202 Accepted with a URL where the client can check progress, instead of keeping the connection open.

```csharp
app.MapPost("/api/reports", async (ReportRequest req, ReportQueue queue) =>
{
    var jobId = Guid.NewGuid();
    await queue.EnqueueAsync(jobId, req);
    return Results.Accepted($"/api/reports/{jobId}", new { jobId, status = "Queued" });
});

app.MapGet("/api/reports/{id:guid}", (Guid id, ReportStore store) =>
    store.Get(id) is { } status ? Results.Ok(status) : Results.NotFound());
```

### 13.5 Real-time updates with SignalR

SignalR pushes messages from server to clients over WebSockets, falling back to other transports when needed. Use it for chat, live dashboards, notifications and collaborative editing. A hub defines methods clients can call; the server calls methods on clients.

```csharp
public class NotificationHub : Hub
{
    public async Task JoinGroup(string group) =>
        await Groups.AddToGroupAsync(Context.ConnectionId, group);

    public async Task SendMessage(string user, string message) =>
        await Clients.All.SendAsync("ReceiveMessage", user, message);
}

builder.Services.AddSignalR();
app.MapHub<NotificationHub>("/hubs/notifications");
```

Send messages from anywhere in the application by injecting `IHubContext<THub>`:

```csharp
public class OrderService(IHubContext<NotificationHub> hub)
{
    public async Task MarkShippedAsync(Order order) =>
        await hub.Clients.Group($"customer-{order.CustomerId}")
                 .SendAsync("OrderShipped", order.Id);
}
```

Clients connect with the SignalR client library for JavaScript, .NET, Java or Swift. For a single direction of updates, server-sent events (`TypedResults.ServerSentEvents` in .NET 10) are a simpler alternative.

### 13.6 Calling other APIs

Backend services often call external APIs. Register typed clients with `AddHttpClient` and add resilience (retries with backoff, timeouts, circuit breakers) using `Microsoft.Extensions.Http.Resilience`.

```csharp
// dotnet add package Microsoft.Extensions.Http.Resilience
builder.Services.AddHttpClient<PaymentClient>(c => c.BaseAddress = new Uri("https://api.payments.example/"))
    .AddStandardResilienceHandler();
```

## 14. Deployment: Docker, health checks and production

Deployment turns your project into a running service that others can reach. Modern ASP.NET Core apps are usually packaged as Docker containers and run on a cloud platform, with configuration supplied by the environment and an automated pipeline that builds, tests and releases every change.

### 14.1 Publishing

`dotnet publish` compiles the app in Release mode and gathers everything needed to run it into one folder.

```bash
dotnet publish -c Release -o ./publish
dotnet ./publish/ShopApi.dll                  # run the published app

dotnet publish -c Release -r linux-x64 --self-contained   # include the runtime
```

### 14.2 Docker

A container image packages the app with its runtime and operating system libraries, so it runs identically everywhere. A multi-stage Dockerfile builds with the full SDK image and runs on the much smaller runtime image.

```dockerfile
# Build stage
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /src
COPY *.csproj ./
RUN dotnet restore
COPY . .
RUN dotnet publish -c Release -o /app/publish

# Runtime stage
FROM mcr.microsoft.com/dotnet/aspnet:10.0
WORKDIR /app
COPY --from=build /app/publish .
USER $APP_UID
EXPOSE 8080
ENTRYPOINT ["dotnet", "ShopApi.dll"]
```

```bash
docker build -t shopapi .
docker run -p 8080:8080 -e ConnectionStrings__Default="..." shopapi
```

The .NET SDK can also build an image without a Dockerfile: `dotnet publish -t:PublishContainer`.

Docker Compose runs the API together with its dependencies for local development:

```yaml
services:
  api:
    build: .
    ports: ["8080:8080"]
    environment:
      ConnectionStrings__Default: "Host=db;Database=shop;Username=app;Password=secret"
    depends_on: [db]
  db:
    image: postgres:17
    environment:
      POSTGRES_DB: shop
      POSTGRES_USER: app
      POSTGRES_PASSWORD: secret
```

### 14.3 Health checks

Health endpoints tell load balancers and orchestrators whether an instance can receive traffic. Separate liveness (the process is running) from readiness (dependencies such as the database are reachable).

```csharp
builder.Services.AddHealthChecks()
    .AddDbContextCheck<ShopDbContext>(tags: ["ready"]);

app.MapHealthChecks("/health/live", new() { Predicate = _ => false });
app.MapHealthChecks("/health/ready", new() { Predicate = c => c.Tags.Contains("ready") });
```

### 14.4 Production configuration

- Set `ASPNETCORE_ENVIRONMENT=Production` (the default) so development features are off.
- Supply connection strings and secrets through environment variables or a secret store, never in images or source control.
- Run behind a reverse proxy or load balancer that terminates TLS, and enable forwarded headers so the app sees the original scheme and client IP:

```csharp
builder.Services.Configure<ForwardedHeadersOptions>(o =>
    o.ForwardedHeaders = ForwardedHeaders.XForwardedFor | ForwardedHeaders.XForwardedProto);
app.UseForwardedHeaders();
```

- Apply database migrations as a deployment step before the new version starts.
- Send logs, metrics and traces to a monitoring system (Chapter 8) and set alerts on error rate and latency.

### 14.5 Hosting options

| Platform | Type | Good for |
| --- | --- | --- |
| Azure App Service | Managed web hosting | Simplest path for .NET; deploy code or containers |
| Azure Container Apps | Managed containers | Containerised APIs and microservices with autoscaling |
| AWS App Runner / ECS / Elastic Beanstalk | Managed containers or apps | Teams on AWS |
| Google Cloud Run | Serverless containers | Pay-per-use container hosting |
| Kubernetes (AKS, EKS, GKE) | Container orchestration | Large systems with many services |
| Linux VM with Nginx | Self-managed | Full control, lowest cost at small scale |
| Railway, Render, Fly.io | Developer platforms | Hobby projects and quick demos |

### 14.6 Continuous integration and deployment

Automate the path from commit to production. A CI workflow builds and tests every push; a CD workflow publishes an image and deploys it when the main branch changes.

```yaml
# .github/workflows/ci.yml
name: CI
on: [push, pull_request]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-dotnet@v4
        with:
          dotnet-version: '10.0.x'
      - run: dotnet restore
      - run: dotnet build --no-restore -c Release
      - run: dotnet test --no-build -c Release
```

### 14.7 .NET Aspire

.NET Aspire is a set of tools for building and running distributed applications. An AppHost project describes the API, its database, cache and other services in C#, starts them all locally with one command, wires up connection strings automatically, and provides a dashboard for logs, metrics and traces. It can also generate deployment configuration for Azure or Kubernetes.

```csharp
// AppHost/Program.cs
var builder = DistributedApplication.CreateBuilder(args);

var db = builder.AddPostgres("postgres").AddDatabase("shop");
var cache = builder.AddRedis("cache");

builder.AddProject<Projects.ShopApi>("api")
       .WithReference(db)
       .WithReference(cache);

builder.Build().Run();
```

## 15. Project structure and architecture

A small API can live in a few files. As it grows, structure decides whether new features are easy to add or every change breaks something else. The goal of every architecture below is the same: keep business rules independent of web and database details, and keep related code together.

### 15.1 Start simple

For small APIs, a single project organised by feature folders is enough. Do not add layers or patterns until a real problem calls for them.

```text
ShopApi/
  Features/
    Products/
      ProductEndpoints.cs
      ProductService.cs
      ProductDtos.cs
    Orders/
      OrderEndpoints.cs
      OrderService.cs
      OrderDtos.cs
  Data/
    ShopDbContext.cs
    Entities/
    Migrations/
  Common/
    Errors/
    Extensions/
  Program.cs
```

### 15.2 Layered architecture

The classic approach splits code into horizontal layers, where each layer depends only on the one below it.

| Layer | Contains | Depends on |
| --- | --- | --- |
| API (presentation) | Endpoints or controllers, DTOs, middleware | Business layer |
| Business (application) | Services, validation, business rules | Data layer |
| Data (persistence) | DbContext, repositories, entities | Database |

Layering is easy to understand, but business logic ends up depending on the data layer, which makes it harder to test and to change databases.

### 15.3 Clean architecture

Clean architecture (also called onion or hexagonal architecture) reverses that dependency. The domain and application logic sit at the centre and define interfaces; outer layers implement them. Business rules then depend on nothing external.

| Project | Contains | References |
| --- | --- | --- |
| `Shop.Domain` | Entities, value objects, domain rules and events | Nothing |
| `Shop.Application` | Use cases, interfaces such as `IOrderRepository` and `IEmailSender`, DTOs, validators | Domain |
| `Shop.Infrastructure` | EF Core DbContext, repository implementations, email, file storage, external APIs | Application |
| `Shop.Api` | Endpoints, middleware, dependency injection setup | Application, Infrastructure |

```csharp
// Shop.Application: defines what it needs
public interface IOrderRepository
{
    Task<Order?> GetAsync(int id, CancellationToken ct);
    Task AddAsync(Order order, CancellationToken ct);
}

public class PlaceOrderHandler(IOrderRepository orders, IEmailSender email)
{
    public async Task<int> HandleAsync(PlaceOrderCommand cmd, CancellationToken ct)
    {
        var order = Order.Create(cmd.CustomerId, cmd.Items);   // domain rules live in the entity
        await orders.AddAsync(order, ct);
        await email.SendAsync(cmd.Email, "Order received", ct);
        return order.Id;
    }
}

// Shop.Infrastructure: implements it with EF Core
public class OrderRepository(ShopDbContext db) : IOrderRepository { ... }
```

Clean architecture pays off in large, long-lived systems with complex business rules. For simple CRUD APIs it adds many files and indirection for little benefit.

### 15.4 Vertical slice architecture

Vertical slices organise code by feature instead of by layer. Each slice contains everything for one operation, such as “place order”: the endpoint, request and response types, validation and data access. Slices change independently, and each can be as simple or as complex as it needs to be.

```csharp
// Features/Orders/PlaceOrder.cs
public static class PlaceOrder
{
    public record Request(int CustomerId, List<OrderItem> Items);
    public record Response(int OrderId);

    public class Validator : AbstractValidator<Request>
    {
        public Validator() => RuleFor(x => x.Items).NotEmpty();
    }

    public static void Map(IEndpointRouteBuilder app) =>
        app.MapPost("/api/orders", Handle).WithTags("Orders");

    static async Task<Created<Response>> Handle(Request req, ShopDbContext db, CancellationToken ct)
    {
        var order = new Order { CustomerId = req.CustomerId, Items = req.Items };
        db.Orders.Add(order);
        await db.SaveChangesAsync(ct);
        return TypedResults.Created($"/api/orders/{order.Id}", new Response(order.Id));
    }
}
```

### 15.5 Patterns you will meet

| Pattern | What it is | Use when |
| --- | --- | --- |
| Repository | An interface hiding data access behind collection-like methods | You need to swap data sources or isolate EF Core; often unnecessary since `DbContext` is already a repository |
| Unit of work | Groups changes into one transaction | Already provided by `DbContext.SaveChanges` |
| CQRS | Separates commands (writes) from queries (reads) | Reads and writes have very different needs |
| Mediator | Sends requests to handlers through a central dispatcher (MediatR, Wolverine) | You want pipeline behaviours such as logging and validation around every handler |
| Result pattern | Returns success or failure values instead of throwing | Expected failures are common (Chapter 8) |
| Domain events | Entities raise events that other code handles | Side effects should be decoupled from the main action |
| Outbox | Saves outgoing messages in the same transaction as the data | Messages to other services must never be lost |

### 15.6 Choosing

- Small API or prototype: a single project with feature folders.
- Medium API with growing business logic: vertical slices, or a light separation of domain and infrastructure.
- Large, long-lived system with complex rules and several teams: clean architecture or modular monolith, possibly with CQRS.
- Split into microservices only when independent deployment or scaling is a proven need; a well-structured monolith is simpler to build, test and run.

## 16. Practice projects

Reading teaches concepts; building makes them stick. These three projects increase in difficulty and together cover every chapter. Build each one from scratch, put it on GitHub with a clear README, and you will have a portfolio that shows employers you can deliver real APIs.

### 16.1 Project 1: Task manager API (beginner)

A to-do API where each task has a title, description, due date, priority and completion status.

1. Create the project and CRUD endpoints with Minimal APIs and an in-memory list (Chapters 2 to 3).
2. Add request and response DTOs and validation (Chapter 5).
3. Replace the list with EF Core and SQLite, and create migrations (Chapter 7).
4. Add filtering by status and priority, sorting by due date, and pagination (Chapter 11).
5. Add ProblemDetails error handling and an OpenAPI UI (Chapters 8 and 10).
6. Write integration tests for every endpoint (Chapter 12).

### 16.2 Project 2: Blog platform API (intermediate)

A multi-user blog with posts, comments, tags and categories.

1. Model users, posts, comments and a many-to-many relationship between posts and tags (Chapter 7).
2. Add registration and login with ASP.NET Core Identity and JWT (Chapter 9).
3. Authorise so that only authors edit their own posts and admins can delete anything (Chapter 9).
4. Rewrite the endpoints as controllers in a branch to compare the two styles (Chapter 4).
5. Cache the list of popular posts with HybridCache and rate-limit comment creation (Chapter 11).
6. Version the API and introduce a v2 response shape for posts (Chapter 10).
7. Run it with PostgreSQL in Docker Compose (Chapter 14).

### 16.3 Project 3: E-commerce backend (advanced)

An online shop backend with products, carts, orders, payments and notifications.

1. Structure it with vertical slices or clean architecture (Chapter 15).
2. Implement catalogue search with Dapper for fast reads and EF Core for writes (Chapter 7).
3. Handle stock with optimistic concurrency so two customers cannot buy the last item (Chapter 7).
4. Integrate a payment provider in sandbox mode through a typed `HttpClient` with resilience (Chapter 13).
5. Send order emails through a background queue, and expire abandoned carts with a scheduled job (Chapter 13).
6. Push order-status updates to customers in real time with SignalR (Chapter 13).
7. Add structured logging, OpenTelemetry and health checks (Chapters 8 and 14).
8. Test with Testcontainers, build with GitHub Actions, and deploy to a cloud platform (Chapters 12 and 14).

### 16.4 Ideas for further practice

- A URL shortener with click analytics and expiring links.
- A booking system for appointments that prevents double booking.
- An expense-sharing API that calculates who owes whom.
- A webhook relay that receives events, stores them and retries delivery.
- A public API wrapper that combines two external APIs and caches the results.

### 16.5 What to learn next

With these projects done, you are ready for a junior backend role. Strong next steps are the database handbook (SQL, indexing and query tuning), messaging and microservices with RabbitMQ and MassTransit, cloud certifications such as Azure Developer Associate (AZ-204), and frontend basics so you can build full-stack applications.

# Program.cs with Custom Middleware


// Program.cs

using System.Diagnostics;

var builder = WebApplication.CreateBuilder(args);

var app = builder.Build();

// 1. Simple Logging Middleware
app.Use(async (context, next) =>
{
    var stopwatch = Stopwatch.StartNew();

    Console.WriteLine($"[{DateTime.Now:HH:mm:ss}] Request started: {context.Request.Method} {context.Request.Path}");
    
    await next(); // Call the next middleware
    
    stopwatch.Stop();

    Console.WriteLine($"[{DateTime.Now:HH:mm:ss}] Request completed: {context.Response.StatusCode} in {stopwatch.ElapsedMilliseconds}ms");
});

// 2. Custom Header Middleware

app.Use(async (context, next) =>
{
    context.Response.Headers.Append("X-Custom-Header", "Middleware-Demo");

    context.Response.Headers.Append("X-Application-Name", "SimpleMiddleware");
    
    await next();
});

// 3. Request Modification Middleware

app.Use(async (context, next) =>
{
    // Add a property to the HttpContext for downstream use

    context.Items["RequestStartTime"] = DateTime.UtcNow;
    
    await next();
});

// 4. Short-circuiting Middleware (e.g., for maintenance mode)

app.Use(async (context, next) =>
{
    if (context.Request.Path.StartsWithSegments("/maintenance"))
    {
        context.Response.StatusCode = 503;

        await context.Response.WriteAsync("Service is under maintenance. Please try again later.");

        return; // Short-circuit the pipeline
    }
    
    await next();
});

// 5. Authentication-like Middleware

app.Use(async (context, next) =>
{
    if (context.Request.Headers.TryGetValue("X-API-Key", out var apiKey) && apiKey == "secret-key-123")
    {
        context.Items["IsAuthenticated"] = true;

        await next();
    }
    else if (!context.Request.Path.StartsWithSegments("/public"))
    {
        context.Response.StatusCode = 401;

        await context.Response.WriteAsync("Unauthorized: Valid X-API-Key header required");
        return;
    }
    else
    {
        await next();
    }
});

// Routes

app.MapGet("/", () => "Hello from ASP.NET Core Middleware!");

app.MapGet("/public", () => "This is a public endpoint");

app.MapGet("/private", (HttpContext context) => 

{
    if (context.Items.TryGetValue("IsAuthenticated", out var isAuth) && (bool)isAuth!)
    {
        return "This is a private endpoint - You are authenticated!";
    }
    return "Access denied";
});
app.MapGet("/time", (HttpContext context) => 
{
    if (context.Items.TryGetValue("RequestStartTime", out var startTime))
    {
        return $"Request started at: {startTime}";
    }
    return "Start time not available";
});

app.Run();


# 3. Class-based Middleware

// Middleware/RequestLoggingMiddleware.cs

namespace SimpleMiddleware.Middleware;

public class RequestLoggingMiddleware
{
    private readonly RequestDelegate _next;

    private readonly ILogger<RequestLoggingMiddleware> _logger;

    public RequestLoggingMiddleware(RequestDelegate next, ILogger<RequestLoggingMiddleware> logger)
    {
        _next = next;
        _logger = logger;
    }

    public async Task InvokeAsync(HttpContext context)
    {
        var request = context.Request;

        _logger.LogInformation("Incoming request: {Method} {Path}", request.Method, request.Path);

        // Copy original response body stream

        var originalBodyStream = context.Response.Body;
        
        using var responseBody = new MemoryStream();

        context.Response.Body = responseBody;

        try
        {
            await _next(context);
            
            _logger.LogInformation("Request completed: {StatusCode}", context.Response.StatusCode);
            
            // Log response body (for debugging)

            responseBody.Seek(0, SeekOrigin.Begin);

            var responseText = await new StreamReader(responseBody).ReadToEndAsync();

            _logger.LogDebug("Response: {ResponseBody}", responseText);
            
            responseBody.Seek(0, SeekOrigin.Begin);

            await responseBody.CopyToAsync(originalBodyStream);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "An unhandled exception occurred");

            throw;
        }
    }
}

// Extension method for easy registration

public static class RequestLoggingMiddlewareExtensions

{
    public static IApplicationBuilder UseRequestLogging(this IApplicationBuilder builder)
    {
        return builder.UseMiddleware<RequestLoggingMiddleware>();
    }
}

# 4. Error Handling Middleware

// Middleware/ExceptionHandlingMiddleware.cs

namespace SimpleMiddleware.Middleware;

public class ExceptionHandlingMiddleware
{
    private readonly RequestDelegate _next;

    private readonly ILogger<ExceptionHandlingMiddleware> _logger;

    public ExceptionHandlingMiddleware(RequestDelegate next, ILogger<ExceptionHandlingMiddleware> logger)
    {
        _next = next;

        _logger = logger;
    }

    public async Task InvokeAsync(HttpContext context)
    {
        try
        {
            await _next(context);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "An unhandled exception occurred");
            
            context.Response.StatusCode = StatusCodes.Status500InternalServerError;

            context.Response.ContentType = "application/json";
            
            var errorResponse = new
            {
                Error = "An unexpected error occurred",

                Message = ex.Message,

                DateTime = DateTime.UtcNow
            };
            
            await context.Response.WriteAsJsonAsync(errorResponse);
        }
    }
}

public static class ExceptionHandlingMiddlewareExtensions
{
    public static IApplicationBuilder UseExceptionHandling(this IApplicationBuilder builder)
    {
        return builder.UseMiddleware<ExceptionHandlingMiddleware>();
    }
}

// Updated Program.cs

using SimpleMiddleware.Middleware;

var builder = WebApplication.CreateBuilder(args);

// Add services

builder.Services.AddControllers();

builder.Services.AddEndpointsApiExplorer();

builder.Services.AddSwaggerGen();

// Add logging

builder.Services.AddLogging(config =>
{
    config.AddConsole();

    config.AddDebug();
});

var app = builder.Build();

// Configure middleware pipeline

// Exception handling should come first

app.UseExceptionHandling();

// Swagger for API documentation

if (app.Environment.IsDevelopment())
{
    app.UseSwagger();

    app.UseSwaggerUI();
}

// Class-based middleware

app.UseRequestLogging();

// Built-in middleware

app.UseHttpsRedirection();

app.UseRouting();

// Custom inline middleware

app.Use(async (context, next) =>
{
    Console.WriteLine($"Processing request: {context.Request.Method} {context.Request.Path}");

    await next();

    Console.WriteLine($"Response status: {context.Response.StatusCode}");
});

// Authorization middleware

app.Use(async (context, next) =>
{
    if (context.Request.Path.StartsWithSegments("/admin") && !context.Request.Headers.ContainsKey("X-Admin-Key"))
    {
        context.Response.StatusCode = 403;

        await context.Response.WriteAsync("Admin access required");
        return;
    }
    
    await next();
});

// Endpoints
app.MapGet("/", () => "Hello from ASP.NET Core with Class-based Middleware!");

app.MapGet("/admin", () => "Welcome to Admin Area!");

app.MapGet("/api/users", () => new[] { "User1", "User2", "User3" });

app.MapGet("/api/error", () => throw new Exception("Test exception!"));

app.Run();

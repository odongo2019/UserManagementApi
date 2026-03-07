Activity 1 → CRUD endpoints.
• 	Activity 2 → Debugging and validation.
• 	Activity 3 → Middleware integration

UserManagementAPI/
 ├── Program.cs
 ├── Models/
 │    └── User.cs
 ├── Controllers/
 │    └── UsersController.cs
 └── Middleware/
      ├── LoggingMiddleware.cs
      ├── ErrorHandlingMiddleware.cs
      └── AuthenticationMiddleware.cs

      var builder = WebApplication.CreateBuilder(args);

// Add services
builder.Services.AddControllers();
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

var app = builder.Build();

// Swagger setup
app.UseSwagger();
app.UseSwaggerUI();

// Middleware pipeline order
app.UseMiddleware<ErrorHandlingMiddleware>();
app.UseMiddleware<AuthenticationMiddleware>();
app.UseMiddleware<LoggingMiddleware>();

// Map controllers
app.MapControllers();

app.Run();

public class User
{
    public int Id { get; set; }
    public string FirstName { get; set; } = string.Empty;
    public string LastName { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;
}

using Microsoft.AspNetCore.Mvc;
using System.Text.RegularExpressions;

[ApiController]
[Route("api/[controller]")]
public class UsersController : ControllerBase
{
    private static Dictionary<int, User> users = new();
    private static int nextId = 1;

    [HttpGet]
    public ActionResult<IEnumerable<User>> GetUsers() => Ok(users.Values);

    [HttpGet("{id}")]
    public ActionResult<User> GetUser(int id)
    {
        try
        {
            if (!users.ContainsKey(id)) return NotFound($"User with ID {id} not found.");
            return Ok(users[id]);
        }
        catch (Exception ex)
        {
            return StatusCode(500, $"Internal server error: {ex.Message}");
        }
    }

    [HttpPost]
    public ActionResult<User> CreateUser(User user)
    {
        if (string.IsNullOrWhiteSpace(user.FirstName) || string.IsNullOrWhiteSpace(user.LastName))
            return BadRequest("Name fields cannot be empty.");

        if (!Regex.IsMatch(user.Email, @"^[^@\s]+@[^@\s]+\.[^@\s]+$"))
            return BadRequest("Invalid email format.");

        user.Id = nextId++;
        users[user.Id] = user;
        return CreatedAtAction(nameof(GetUser), new { id = user.Id }, user);
    }

    [HttpPut("{id}")]
    public IActionResult UpdateUser(int id, User updatedUser)
    {
        if (!users.ContainsKey(id)) return NotFound();

        var user = users[id];
        user.FirstName = updatedUser.FirstName;
        user.LastName = updatedUser.LastName;
        user.Email = updatedUser.Email;
        return NoContent();
    }

    [HttpDelete("{id}")]
    public IActionResult DeleteUser(int id)
    {
        if (!users.ContainsKey(id)) return NotFound();
        users.Remove(id);
        return NoContent();
    }
}

public class LoggingMiddleware
{
    private readonly RequestDelegate _next;
    private readonly ILogger<LoggingMiddleware> _logger;

    public LoggingMiddleware(RequestDelegate next, ILogger<LoggingMiddleware> logger)
    {
        _next = next;
        _logger = logger;
    }

    public async Task InvokeAsync(HttpContext context)
    {
        _logger.LogInformation("Incoming Request: {method} {path}", context.Request.Method, context.Request.Path);
        await _next(context);
        _logger.LogInformation("Outgoing Response: {statusCode}", context.Response.StatusCode);
    }
}

public class ErrorHandlingMiddleware
{
    private readonly RequestDelegate _next;
    private readonly ILogger<ErrorHandlingMiddleware> _logger;

    public ErrorHandlingMiddleware(RequestDelegate next, ILogger<ErrorHandlingMiddleware> logger)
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
            _logger.LogError(ex, "Unhandled exception occurred.");
            context.Response.StatusCode = StatusCodes.Status500InternalServerError;
            context.Response.ContentType = "application/json";
            await context.Response.WriteAsync(JsonSerializer.Serialize(new { error = "Internal server error." }));
        }
    }
}

public class AuthenticationMiddleware
{
    private readonly RequestDelegate _next;

    public AuthenticationMiddleware(RequestDelegate next)
    {
        _next = next;
    }

    public async Task InvokeAsync(HttpContext context)
    {
        var token = context.Request.Headers["Authorization"].FirstOrDefault()?.Replace("Bearer ", "");
        if (string.IsNullOrEmpty(token) || token != "valid-token-example")
        {
            context.Response.StatusCode = StatusCodes.Status401Unauthorized;
            await context.Response.WriteAsync(JsonSerializer.Serialize(new { error = "Unauthorized" }));
            return;
        }
        await _next(context);
    }
}

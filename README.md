# Forge.Security.Jwt.Client.Storage.Browser

**Store. Refresh. Authenticate. — JWT token management for Blazor applications.**

[![NuGet](https://img.shields.io/nuget/v/Forge.Security.Jwt.Client.Storage.Browser?logo=nuget)](https://www.nuget.org/packages/Forge.Security.Jwt.Client.Storage.Browser/)
[![NuGet Downloads](https://img.shields.io/nuget/dt/Forge.Security.Jwt.Client.Storage.Browser?logo=nuget)](https://www.nuget.org/packages/Forge.Security.Jwt.Client.Storage.Browser/)
[![License](https://img.shields.io/github/license/JZO001/Forge.Security.Jwt.Client.Storage.Browser)](https://github.com/JZO001/Forge.Security.Jwt.Client.Storage.Browser)
[![GitHub Stars](https://img.shields.io/github/stars/JZO001/Forge.Security.Jwt.Client.Storage.Browser?style=flat&logo=github)](https://github.com/JZO001/Forge.Security.Jwt.Client.Storage.Browser/stargazers)
![.NET](https://img.shields.io/badge/.NET-8%20%7C%209%20%7C%2010%20%7C%2011-512BD4?logo=dotnet&logoColor=white)
![.NET Standard](https://img.shields.io/badge/.NET%20Standard-2.0-512BD4)
![Blazor](https://img.shields.io/badge/Blazor-Server%20%7C%20WebAssembly-512BD4?logo=blazor&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-Authentication-333333?logo=jsonwebtokens)
![Storage](https://img.shields.io/badge/Storage-Local%20%7C%20Session-0078BD)

**Forge.Security.Jwt.Client.Storage.Browser** extends the [Forge.Security.Jwt.Client](https://github.com/JZO001/Forge.Security.Jwt.Client) authentication library with browser-based JWT access and refresh token storage for Blazor Server and Blazor WebAssembly applications. It integrates browser storage, JavaScript interoperability, automatic token renewal, and dependency injection into the Forge JWT authentication ecosystem.

## Features

- Browser-based JWT access token and refresh token storage.
- LocalStorage and SessionStorage providers.
- Blazor Server and Blazor WebAssembly support.
- Browser-side automatic token refresh support as part of the Forge JWT authentication flow.
- JavaScript interoperability (JS interop).
- Dependency injection with scoped or optional singleton storage provider registration.
- Multi-targeted library: .NET Standard 2.0 and .NET 8, 9, 10 and 11. Application compatibility also depends on the target framework and dependencies.

## Choosing a storage provider

| Provider | Lifetime | Typical use case |
| --- | --- | --- |
| LocalStorage | Persists across browser sessions until cleared | Authentication state that can survive closing and reopening the browser. |
| SessionStorage | Limited to the browser tab's page session; survives reloads | Authentication state intended to be limited to a tab session. |

Neither storage mechanism is inherently secure against malicious JavaScript. See [Security considerations](#security-considerations) before choosing a provider.

## Installing

Install the package via the .NET CLI:

```bash
dotnet add package Forge.Security.Jwt.Client.Storage.Browser
```

Alternatively, add the following package reference to your `.csproj` file, replacing `x.x.x` with the desired package version:

```xml
<PackageReference Include="Forge.Security.Jwt.Client.Storage.Browser" Version="x.x.x" />
```

You can also install the package using the built-in NuGet Package Manager in Visual Studio.

Latest release: [Forge.Security.Jwt.Client.Storage.Browser on NuGet](https://www.nuget.org/packages/Forge.Security.Jwt.Client.Storage.Browser/).

## Setup

Initialize `Forge.Security.Jwt.Client` before registering the browser storage provider. Choose **either LocalStorage or SessionStorage**, not both: the registration methods replace the same service registrations, so the last registration takes precedence.

### Blazor Server

Register the storage provider in `Startup.cs` (or in `Program.cs` when using the modern hosting model):

```csharp
public void ConfigureServices(IServiceCollection services)
{
    // Initialize Forge.Security.Jwt.Client first.

    services.AddForgeJwtClientAuthenticationCoreWithLocalStorage();

    // Alternatively, use SessionStorage instead:
    // services.AddForgeJwtClientAuthenticationCoreWithSessionStorage();
}
```

Browser storage requires an interactive browser connection. Do not access it during static server-side prerendering, when JavaScript interoperability is unavailable.

### Blazor WebAssembly

Register the storage provider in `Program.cs`:

```csharp
public static async Task Main(string[] args)
{
    var builder = WebAssemblyHostBuilder.CreateDefault(args);
    builder.RootComponents.Add<App>("app");

    // Initialize Forge.Security.Jwt.Client first.

    builder.Services.AddForgeJwtClientAuthenticationCoreWithLocalStorage();

    // Alternatively, use SessionStorage instead:
    // builder.Services.AddForgeJwtClientAuthenticationCoreWithSessionStorage();

    await builder.Build().RunAsync();
}
```

For the underlying authentication setup and configuration, see the [Forge.Security.Jwt.Client documentation](https://github.com/JZO001/Forge.Security.Jwt.Client).

### Registering services as singletons

If your application specifically requires singleton storage provider registration, the following alternatives are available:

```csharp
builder.Services.AddForgeJwtClientAuthenticationCoreAsSingletonWithLocalStorage();

// Alternatively, use SessionStorage instead:
// builder.Services.AddForgeJwtClientAuthenticationCoreAsSingletonWithSessionStorage();
```

Singleton registration is not recommended for most applications. Prefer scoped registration, particularly in Blazor Server, where authentication state and browser interoperability must remain isolated between users and circuits. Do not use singleton registration for per-user state unless you have verified that the entire dependency graph and implementation provide appropriate isolation.

## Token lifecycle management

The browser storage extension participates in the Forge JWT client authentication flow and provides browser-side token refresh support. Token renewal still depends on correct configuration of the underlying client and a compatible authentication service. This package is not a standalone identity provider or token issuer.

## Security considerations

- LocalStorage and SessionStorage are accessible to JavaScript running in the application's origin. Both can expose tokens if an attacker successfully exploits a cross-site scripting (XSS) vulnerability.
- SessionStorage limits persistence but does not eliminate XSS risk. LocalStorage can retain sensitive tokens after the browser is closed.
- Use HTTPS, appropriate Content Security Policy (CSP), short-lived access tokens, and refresh token rotation or revocation where supported by your authentication service.
- Clear authentication tokens on logout and avoid logging token values.
- For applications with stricter security requirements, consider a backend-for-frontend (BFF) architecture or appropriately configured HttpOnly, Secure cookies with CSRF protection rather than storing sensitive tokens in JavaScript-accessible storage.

## Related Forge projects

- [Forge.Yoda](https://github.com/JZO001/Forge.Yoda)
- [Forge.Security.Jwt.Service](https://github.com/JZO001/Forge.Security.Jwt.Service)
- [Forge.Security.Jwt.Service.Storage.SqlServer](https://github.com/JZO001/Forge.Security.Jwt.Service.Storage.SqlServer)
- [Forge.Security.Jwt.Client](https://github.com/JZO001/Forge.Security.Jwt.Client)
- [Forge.Wasm.BrowserStorages](https://github.com/JZO001/Forge.Wasm.BrowserStorages)
- [Forge.Wasm.BrowserStorages.NewtonSoft.Json](https://github.com/JZO001/Forge.Wasm.BrowserStorages.NewtonSoft.Json)

## Keywords

Blazor JWT authentication, Blazor WebAssembly authentication, Blazor Server authentication, JWT token storage, browser token storage, LocalStorage, SessionStorage, access token management, refresh token management, automatic token renewal, JWT token lifecycle management, JavaScript interop, ASP.NET Core authentication, dependency injection, C#, .NET 8, .NET 9, .NET 10, .NET 11, .NET Standard 2.0, Forge Framework, NuGet package.

## Support the Project

**Forge.Security.Jwt.Client.Storage.Browser** is developed and maintained independently and provided free of charge.

If this library saves you development time, helps your business, or makes your daily work easier, please consider giving the repository a ⭐ on GitHub.

- ⭐ [Star the repository on GitHub](https://github.com/JZO001/Forge.Security.Jwt.Client.Storage.Browser)
- 💬 Share your feedback and experiences
- 🐛 [Report bugs and suggest improvements](https://github.com/JZO001/Forge.Security.Jwt.Client.Storage.Browser/issues)
- 📢 Recommend the library to other developers
- ☕ Consider sponsoring its continued development

Even a simple GitHub star is a meaningful way to say thank you.

**Open source is free to use, but it is not free to create and maintain.**

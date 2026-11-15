# Design

## The parts

| File / folder | Namespace | Role |
| --- | --- | --- |
| `Abstraction/StorageBase.cs` | `….Abstraction` | `IStorage<ParsedTokenData>` over a browser storage |
| `Abstraction/JwtTokenRefreshHostedServiceBase.cs` | `….Abstraction` | The token refresh in the browser, with the embedded `refresh_token_service.js` |
| `LocalStorage/`, `SessionStorage/` | `….LocalStorage`, `….SessionStorage` | `Storage` and `JwtTokenRefreshHostedService` for each storage |
| `Models/` | `….Models` | `BrowserStorageOptions`, `ReceiveAuthenticationResult`, `StorageModeEnum` |
| `ServiceCollectionExtensions.cs` | `Forge.Security.Jwt.Client.Storage.Browser` | The registration methods |
| `refresh_token_service.js` | – | The embedded JavaScript helper |

## The targets

| Target | Package references |
| --- | --- |
| `netstandard2.0` | none of its own |
| `net8.0` | none of its own |
| `net9.0` | none of its own |
| `net10.0` | none of its own |
| `net11.0` | none of its own |

`Forge.Security.Jwt.Shared` and `Forge.Wasm.BrowserStorages` (project references) on every target.

## The build and the package

- SDK: `Microsoft.NET.Sdk.Razor`. `SignAssembly` with `..\.Documents\Forge.snk`.
- `GenerateDocumentationFile`: each target writes its own `Forge.Security.Jwt.Client.Storage.Browser.xml` under
  `obj/<configuration>/<target>/`, and the build copies it next to the assembly (since 2026-11-15; before, one
  `DocumentationFile` in the project folder served every target).
- `GeneratePackageOnBuild` for Release; `PackageOutputPath` is `..\.Documents\`.
- The package holds `lib/<target>/Forge.Security.Jwt.Client.Storage.Browser.dll` and `.xml` for every target, and at its
  root `LICENSE` (the license is stated as `PackageLicenseExpression` `MIT` since 2026-11-15; the file is still packed),
  `README.md` (`PackageReadmeFile`) and `logo.png` (`PackageIcon`, from 2026-11-15).
- `refresh_token_service.js` is an `EmbeddedResource` (not packed as a file).
- `NoWarn` BL0016: the analyzer of the 11.0 ASP.NET Core packages asks for a `try`/`catch` around each JS interop call;
  the library lets these exceptions reach its caller, as on the earlier targets (2026-11-15).
- The post-build copy (`xcopy` of the `.dll`, `.pdb`, `.xml` to `$(SolutionDir).Output\<target>\`) is commented out in
  the project file (Zoltán, 2026-11-15).
- The `Scc*` properties (`SAK`) and the `.vspscc` file belong to the TFS binding of the solution.

## Why each choice was made

- **One package version of the framework libraries per target:** the same pattern as in `Forge.Next.Shared`, where the
  reason is recorded: the package does not force a newer framework package on a consumer than its framework's own.
- **Strong naming:** the seven packages of the solution are signed with the same key, so the assemblies have a stable
  identity. Until 2026-11-15 the projects named the password-protected `Forge.pfx`, which only Visual Studio's MSBuild
  can sign with; since then its key pair as `Forge.snk`, which `dotnet build` can use too.
- **Razor SDK:** the project uses `Microsoft.NET.Sdk.Razor`, though it has no `.razor` file and no `wwwroot`; the
  JavaScript helper is an embedded resource, not a static web asset.

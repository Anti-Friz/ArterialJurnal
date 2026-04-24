---
applyTo: "**/*.cs,**/*.xaml,**/*.csproj,**/*.props,**/*.targets"
---

# C# / .NET MAUI coding instructions

These instructions apply to all C#, XAML, and MSBuild files in this
repository. They codify the project-wide conventions that Copilot and other
AI assistants must follow when generating or modifying code.

## Language and project settings

- Target framework: **.NET 9** (MAUI head uses `net9.0-android`).
- Language: **C# 12** or newer. Do not use preview-only features.
- Every project must have: `Nullable=enable`, `ImplicitUsings=enable`,
  `TreatWarningsAsErrors=true`, `LangVersion=latest`.
- Prefer `Directory.Build.props` for shared settings; do not duplicate them
  per-project.
- Central Package Management is enabled via `Directory.Packages.props`.
  Never add a `Version=` attribute on a `<PackageReference>` in a `.csproj`.

## Style

- **File-scoped namespaces** only.
- One public type per file; file name matches the type.
- `using` directives sorted, `System.*` first, then others, then project
  namespaces. Run `dotnet format` before committing.
- 4 spaces, LF line endings, UTF-8 without BOM (enforced by `.editorconfig`).
- Braces on new lines (Allman). No single-line `if` bodies without braces.
- Prefer `var` when the type is obvious from the right-hand side; use the
  explicit type when it improves readability.
- Use **primary constructors** for DI-heavy classes where it reduces noise.
- Use **collection expressions** (`[]`, `[x, y]`) where supported.

## Immutability and data types

- Prefer `record` or `record struct` for immutable data carriers.
- Prefer `readonly struct` for small value types.
- Domain models in `ArterialJournal.Domain` must be immutable and have no
  dependencies on other projects.
- Avoid mutable public properties on shared models. Use `init;` accessors.

## Async

- Async methods are suffixed with `Async` and return `Task`, `Task<T>`,
  `ValueTask`, `ValueTask<T>`, or `IAsyncEnumerable<T>`.
- **No `async void`** except for framework event handlers.
- Propagate `CancellationToken` through every async API that crosses a
  logical boundary (I/O, database, BLE, HTTP).
- Use `ConfigureAwait(false)` in non-UI library code. UI code in the MAUI
  head may omit it.

## MVVM (CommunityToolkit.Mvvm)

- ViewModels derive from `ObservableObject`.
- Use `[ObservableProperty]` for bindable fields; do not write boilerplate
  `PropertyChanged` by hand.
- Use `[RelayCommand]` for commands; prefer `CanExecute` methods over
  manual `ICommand.CanExecuteChanged` plumbing.
- Keep ViewModels free of platform types. Wrap platform APIs behind
  interfaces registered in DI.

## XAML

- One view per file. File name matches the page / control name.
- Use `x:DataType` on every `ContentPage` and `DataTemplate` — compiled
  bindings are mandatory.
- Do not use `DynamicResource` unless a theme actually changes at runtime.
- **No hard-coded user-facing strings.** Bind to `.resx` entries via the
  localisation service. The `UseResourceStrings` analyzer will fail the
  build on violations.
- Styles go into per-feature `ResourceDictionary` files; merge them through
  `App.xaml` only when shared.

## Dependency Injection

- Use the built-in `Microsoft.Extensions.DependencyInjection`. No third-party
  containers.
- Register services in the project that owns them via an
  `AddArterialJournalX(this IServiceCollection)` extension method.
- `MauiProgram.CreateMauiApp` composes those extensions; keep it thin.
- Prefer **constructor injection**. Avoid service-locator patterns except in
  tightly scoped platform bootstrap code.
- Default lifetime: **Singleton** for stateless services, **Scoped** for
  per-page/per-operation, **Transient** only when instances are cheap and
  must not be shared.

## Error handling

- Throw specific exception types (`ArgumentNullException`,
  `InvalidOperationException`, domain-specific types). Never throw bare
  `Exception`.
- Validate arguments at public API boundaries with
  `ArgumentNullException.ThrowIfNull` and helpers.
- Do not catch `Exception` broadly except at top-level UI handlers to show
  a localised error message.
- Never swallow exceptions silently. Log at `Warning` or higher and rethrow
  when the operation cannot complete.

## Logging

- Use `Microsoft.Extensions.Logging`. Inject `ILogger<T>`.
- **Do not log PII** or medical data (measurements, notes, user identifiers).
  Log structural events only: lifecycle, errors, durations.
- Use structured logging placeholders: `logger.LogInformation("Saved {Count}
  measurements", count);`.

## Testing

- xUnit for all test projects. `FluentAssertions` where expressive, plain
  `Assert.*` otherwise.
- Test naming: `MethodName_Scenario_ExpectedResult` or behaviour-oriented
  `Should...When...`.
- No calls to real Android APIs from Domain/Crypto/Data tests. Use
  in-memory SQLite for `Data` integration tests.
- Aim for meaningful coverage, not percentage targets. `Crypto` and
  security-sensitive code must have high coverage including negative paths.

## Forbidden

- `dynamic`, `object`-typed collections, reflection-based property access
  in hot paths.
- `DateTime.Now`. Use `DateTimeOffset.UtcNow` or a `TimeProvider` dependency.
- `Thread.Sleep`. Use `await Task.Delay` with cancellation.
- `lock (this)`, `lock (typeof(X))`. Use a private `readonly object`.
- Regex without a timeout.
- `async void` outside event handlers.

## When in doubt

Prefer the simpler, well-documented .NET pattern over a clever one.
Optimise for review clarity and future maintainability.

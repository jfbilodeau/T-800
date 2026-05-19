# T-800

T-800 is a .NET 10 solution composed of three projects:

- T800: a console application host
- T800.Core: a shared class library for domain/business logic
- T800.Web: an ASP.NET Core Razor Pages web application

The current codebase is a clean starter structure designed to grow into a multi-host application where shared logic lives in T800.Core and is consumed by console and web front ends.

## Solution Structure

- T800.slnx
- T800/
  - Program.cs
  - T800.csproj
- T800.Core/
  - Class1.cs
  - T800.Core.csproj
- T800.Web/
  - Program.cs
  - T800.Web.csproj
  - Pages/
  - wwwroot/

## Prerequisites

- .NET 10 SDK

Check your SDK installation:

```bash
dotnet --version
```

## Build

From the repository root:

```bash
dotnet build T800.slnx
```

## Run

### Console app

```bash
dotnet run --project T800/T800.csproj
```

### Web app

```bash
dotnet run --project T800.Web/T800.Web.csproj
```

Then open one of the local URLs shown in the terminal (for example, from launch settings: https://localhost:7152 or http://localhost:5016).

## Project Roles

- T800.Core
  - Intended home for reusable models, services, and business rules.
- T800
  - Simple executable entry point, useful for scripts, batch jobs, or diagnostics.
- T800.Web
  - User-facing Razor Pages host for HTTP endpoints and UI.

## Development Notes

- Nullable reference types are enabled.
- Implicit using directives are enabled.
- Both application hosts reference T800.Core.

## License

This project is licensed under the MIT License. See LICENSE for details.

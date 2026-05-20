---
name: microsoft-abstractions
description: Auto-triggers when users create or modify .NET foundational class libraries, shared capability modules, infrastructure NuGet packages, or shared libraries. Enforces separation into Abstractions contract package and implementation package following Microsoft's official Abstractions layering pattern, automatically excludes API, Web, Host, and Application layers
---

# Microsoft Official .NET Abstractions Architecture Standard

## Applicability Check

Before applying this standard, determine whether the current project falls within scope.

**Applicable** (must apply this standard):
- Reusable foundational class libraries, shared capability modules, infrastructure NuGet packages
- Utility libraries, Shared Kernel
- Projects that do not reference Web/API/Host/Application frameworks

**Not applicable** (skip this standard, do not suggest splitting):
- API layer, web entry points, host projects, application aggregation layer, gateways, presentation layer
- Executable programs or web applications
- Background job hosts, message consumer hosts

How to identify: check whether the `.csproj` contains framework references such as `Microsoft.AspNetCore.*` or `Microsoft.Extensions.Hosting.*`. If so, this standard does not apply.

## Execution Flow

Once the project is confirmed to be in scope, proceed with the following steps:

1. **Diagnose**: confirm the project type and verify it qualifies as a foundational class library
2. **Recommend**: explain the split plan to the user — create `{Company}.{Module}.Abstractions` and `{Company}.{Module}` as two separate projects
3. **Execute** (after user confirmation):
   - Create the Abstractions project, populating it strictly according to the "Abstractions Package Content Rules" below
   - Create the implementation project, referencing only the Abstractions project, without introducing additional third-party SDK dependencies into the Abstractions layer
   - Distribute existing code into the two projects according to the rules
4. **Verify**: cross-check the Abstractions package against the prohibited content checklist below to confirm no violations

## Fixed Package Naming Convention

1. Abstraction contract package: `{Company}.{Module}.Abstractions`
2. Native implementation package: `{Company}.{Module}`
3. Third-party extension implementation: `{Company}.{Module}.{Middleware}`

## Abstractions Package Content Rules

### Allowed

- Public interfaces (`interface`)
- Abstract base classes (`abstract class`)
- Global enums (`enum`), constant definitions
- Common base entities, DTO base classes
- Custom attributes (`Attribute`)
- Static extension methods with no business logic

### Prohibited

- Any concrete business execution logic
- Database, Redis, MQ, file, or network I/O operations
- Third-party SDK dependencies, service registration (except `IServiceCollection` extension method signatures limited to interface definitions only), configuration reading
- Instantiable utility classes with execution capabilities

## Implementation Package Rules

1. Depends only on the corresponding Abstractions package; no additional external dependencies
2. Contains interface implementations and complete business logic
3. Contains third-party integration adapters, DI extension methods (`AddXxx`/`UseXxx`), configuration implementations
4. The same abstraction interface supports seamless switching between multiple underlying implementations

## Coding Constraints

1. Upstream callers reference only the Abstractions layer and never depend directly on implementation packages
2. Program to interfaces throughout, following the Dependency Inversion Principle (DIP)
3. All cross-module dependencies go through the abstraction layer; circular project references are forbidden
4. Unit tests depend only on abstraction interfaces, natively supporting mock-based testing
5. Development order: define the Abstractions contract first, then write the implementation layer code

## Standard Project Directory Example

```
src/
├── Project.Cache.Abstractions
├── Project.Cache
├── Project.Cache.Redis
├── Project.Config.Abstractions
├── Project.Data.Abstractions
```

## Reference: Microsoft Official Package Style

- Microsoft.Extensions.Logging.Abstractions
- Microsoft.Extensions.Configuration.Abstractions
- Microsoft.AspNetCore.Http.Abstractions

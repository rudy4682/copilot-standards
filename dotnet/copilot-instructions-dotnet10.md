# .NET 10 COPILOT INSTRUCTIONS
Version: 1.0
Status: Active
Scope: All .NET 10 projects

---

## TARGET FRAMEWORK

- **Target Framework:** `net10.0` or `net10.0-windows`
- **Language Version:** C# 13.0 (latest supported by .NET 10)

---

## LANGUAGE FEATURES

### REQUIRED:
- Use C# 13.0 features where appropriate
- Use `record` types for immutable data models
- Use `init` accessors for properties that should be set once
- Use pattern matching where it improves readability

### ENCOURAGED:
- Use `required` keyword for mandatory properties
- Use `file`-scoped types where appropriate
- Use raw string literals for complex strings
- Use collection expressions

---

## PROJECT TYPE REQUIREMENTS

### Console Applications:
```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net10.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>disable</ImplicitUsings>
  </PropertyGroup>
</Project>
```

### Windows Forms Applications:
```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>WinExe</OutputType>
    <TargetFramework>net10.0-windows</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>disable</ImplicitUsings>
    <UseWindowsForms>true</UseWindowsForms>
  </PropertyGroup>
</Project>
```

---

## PACKAGE VERSIONS

Use .NET 10-compatible package versions:
- `Microsoft.Data.SqlClient` 6.0.0 or later
- `System.Text.Json` 10.0.0 or later
- `CsvHelper` latest stable

---

## END OF .NET 10 COPILOT INSTRUCTIONS

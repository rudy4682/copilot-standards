# .NET COPILOT INSTRUCTIONS
Version: 1.0
Status: Active
Scope: All .NET projects

---

## LANGUAGE + FRAMEWORK REQUIREMENTS

### REQUIRED:
- Use the latest stable version of C# for the target framework
- **Nullable:** enabled
- **Implicit usings:** disabled (explicit usings only)

### PROHIBITED:
- Do NOT use `System.Data.SqlClient` (use `Microsoft.Data.SqlClient` instead)
- Do NOT use implicit usings unless explicitly requested
- Do NOT use global usings unless explicitly requested

---

## NAMESPACE + USING RULES

### REQUIRED:
All namespaces must follow this pattern:
```
CompanyName.ProjectName.<Folder>.<Subfolder>
```

Example:
- `Contoso.InventorySystem.Models`
- `Contoso.InventorySystem.Database`

- All files must include **explicit using statements**
- No wildcard usings
- No unused usings
- No ambiguous namespaces

---

## DATA ACCESS RULES

### REQUIRED:
- Use **Microsoft.Data.SqlClient** for all SQL Server access
- Use parameterized SQL only
- Use `using` statements or `await using` for all connections and commands
- Ensure all database operations are exception-safe and deterministic

### PROHIBITED:
- Do NOT use `System.Data.SqlClient`
- Do NOT build SQL strings via concatenation
- Do NOT generate code that triggers compiler warnings

---

## NUGET PACKAGE RULES

### REQUIRED:
Always prefer the **latest stable versions** of:
- `Microsoft.Data.SqlClient`
- `CsvHelper`
- `ClosedXML` or `EPPlus` (for XLSX)
- `Newtonsoft.Json` or `System.Text.Json` (explicitly chosen per file)

### PROHIBITED:
- Do NOT reference deprecated or legacy packages
- Do NOT reference packages that cause build warnings

---

## CODE QUALITY RULES

### REQUIRED:
- All generated code must compile **without warnings**
- All classes must be fully implemented — no placeholders, no stubs
- All methods must include:
  - XML documentation comments
  - Explicit return types
  - Explicit access modifiers
- Prefer `async`/`await` where appropriate
- Prefer strongly typed models over dynamic objects
- Prefer LINQ only when it does not reduce clarity

### PROHIBITED:
- No partial implementations
- No TODO comments unless explicitly requested
- No obsolete APIs
- No dynamic typing unless explicitly required

---

## AUDIT HEADERS (.NET FILES)

All `.cs` files MUST include:
```csharp
// ????????????????????????????????????????????????????????????????????????????
// FILE: {FileName}.cs
// DIRECTORY: {RelativeDirectory}
// NAMESPACE: {Namespace}
// FILE TYPE: {FileType} (.cs)
// CREATED_UTC: {CreatedUtcTimestamp}
// UPDATED_UTC: {UpdatedUtcTimestamp}
// PURPOSE: {BriefDescription}
// ????????????????????????????????????????????????????????????????????????????
```

---

## END OF .NET COPILOT INSTRUCTIONS

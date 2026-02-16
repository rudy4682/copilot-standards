# NAMESPACE CONVENTIONS

## C# / .NET

### Root Namespace Pattern
```
CompanyName.ProjectName.<Folder>.<Subfolder>
```

### Examples
```
Contoso.InventorySystem.Models
Contoso.InventorySystem.Database
Contoso.InventorySystem.Services.Email
Contoso.InventorySystem.Utilities.Logging
```

### Rules
1. **Root:** Always starts with CompanyName.ProjectName
2. **Folders:** Each folder becomes a namespace segment
3. **Nesting:** Nested folders create nested namespaces
4. **PascalCase:** All segments use PascalCase
5. **No Acronyms:** Avoid acronyms unless universally understood

---

## Python

### Module Pattern
```
company_name.project_name.<package>.<module>
```

### Examples
```
contoso.inventory_system.models
contoso.inventory_system.database
contoso.inventory_system.services.email
```

### Rules
1. **Root:** Always starts with company_name.project_name
2. **snake_case:** All segments use snake_case
3. **Folders:** Each folder with `__init__.py` becomes a package
4. **No Dashes:** Use underscores, not dashes

---

## JavaScript / TypeScript

### Module Pattern
```
@company-name/project-name/<folder>/<module>
```

### Examples
```
@contoso/inventory-system/models
@contoso/inventory-system/database
@contoso/inventory-system/services/email
```

### Rules
1. **Scoped:** Use @company-name scope
2. **kebab-case:** All segments use kebab-case
3. **Folders:** Each folder becomes a path segment

---

## Cross-Language Consistency

When working across languages, maintain consistent structure:

**C#:** `Contoso.InventorySystem.Models.Product`
**Python:** `contoso.inventory_system.models.product`
**TypeScript:** `@contoso/inventory-system/models/product`

This ensures developers can navigate codebases intuitively regardless of language.

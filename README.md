# Copilot Standards Repository

**Version:** 1.0  
**Status:** Active  
**Purpose:** Universal and language-specific GitHub Copilot instruction standards for all projects

---

## ?? Overview

This repository contains reusable GitHub Copilot instruction files that enforce consistent code quality, style, and behavior across all your projects.

**Key Benefits:**
- ? Enforce the **NO FABRICATION RULE** across all projects
- ? Maintain consistent code style (CRLF, UTF-8, PascalCase, etc.)
- ? Prevent common mistakes (hardcoded credentials, implicit usings, etc.)
- ? Language-specific best practices (.NET, Python, etc.)
- ? Reusable templates for audit headers and namespace conventions

---

## ?? Repository Structure

```
copilot-standards/
??? .github/
?   ??? copilot-instructions.md          # Universal standards (all languages)
??? dotnet/
?   ??? copilot-instructions-dotnet.md   # .NET-specific standards
?   ??? copilot-instructions-dotnet10.md # .NET 10-specific standards
??? python/
?   ??? copilot-instructions-python.md   # Python-specific standards
??? templates/
?   ??? audit-header-template.md         # Audit header examples
?   ??? namespace-conventions.md         # Namespace/module conventions
??? README.md
```

---

## ?? How to Use

### Option 1: Copy to New Projects (Recommended)

When starting a new project, copy the relevant instruction files:

**For a .NET 10 project:**
```powershell
# Create .github folder
New-Item -ItemType Directory ".github"

# Copy universal standards
Copy-Item "C:\VS_Repos\copilot-standards\.github\copilot-instructions.md" ".github\copilot-instructions.md"

# Copy .NET 10 specific instructions (optional)
Copy-Item "C:\VS_Repos\copilot-standards\dotnet\copilot-instructions-dotnet10.md" "Docs\copilot-instructions-dotnet10.md"
```

**For a Python project:**
```bash
# Create .github folder
mkdir -p .github

# Copy universal standards
cp ~/copilot-standards/.github/copilot-instructions.md .github/copilot-instructions.md

# Copy Python specific instructions (optional)
cp ~/copilot-standards/python/copilot-instructions-python.md docs/copilot-instructions-python.md
```

---

### Option 2: Git Submodule (Advanced)

Add this repository as a submodule:

```bash
git submodule add https://github.com/rudy4682/copilot-standards .copilot-standards
```

Then symlink or reference the instruction files in your project.

---

### Option 3: Template Repository

Use this repository as a template when creating new projects:

1. Click "Use this template" on GitHub
2. Create your new project from the template
3. Customize project-specific sections

---

## ?? File Descriptions

### Universal Standards (`.github/copilot-instructions.md`)

**Applies to:** ALL projects, regardless of language

**Contains:**
- ?? NO FABRICATION RULE (mandatory)
- Deterministic behavior requirements
- File system rules (CRLF, UTF-8, no hardcoded paths)
- General code quality rules
- Documentation standards

**When to use:** Copy this file to EVERY new project's `.github/` folder.

---

### .NET Standards (`dotnet/copilot-instructions-dotnet.md`)

**Applies to:** All .NET projects (.NET Framework, .NET Core, .NET 5+)

**Contains:**
- Namespace conventions
- `Microsoft.Data.SqlClient` (not `System.Data.SqlClient`)
- Explicit usings (no implicit usings)
- NuGet package rules
- XML documentation requirements

**When to use:** Copy this file to any .NET project.

---

### .NET 10 Standards (`dotnet/copilot-instructions-dotnet10.md`)

**Applies to:** .NET 10 projects only

**Contains:**
- C# 13.0 language features
- .NET 10-specific package versions
- Target framework settings
- Project file configurations

**When to use:** Copy this file to .NET 10 projects for framework-specific guidance.

---

### Python Standards (`python/copilot-instructions-python.md`)

**Applies to:** All Python projects

**Contains:**
- PEP 8 compliance
- Type hints requirements
- Docstring standards
- Error handling patterns

**When to use:** Copy this file to any Python project.

---

### Templates

**Audit Header Template (`templates/audit-header-template.md`):**
- Provides audit header formats for C#, Python, JavaScript, TypeScript
- Ensures consistent file metadata across all codebases

**Namespace Conventions (`templates/namespace-conventions.md`):**
- Defines namespace/module naming patterns for each language
- Ensures cross-language consistency

---

## ?? The NO FABRICATION RULE

**The most important rule in this repository:**

> The agent MUST NOT invent, assume, or fabricate information. If required information is missing, the agent must STOP and ask for clarification.

This prevents GitHub Copilot from:
- ? Inventing database connection strings
- ? Guessing server addresses
- ? Fabricating file paths
- ? Assuming configuration values

Instead, Copilot will:
- ? Ask where to read the database connection string
- ? Request clarification on server addresses
- ? Prompt for configuration file locations

---

## ??? Customization

### For Your Organization

1. Fork this repository
2. Replace "CompanyName" with your organization name
3. Update namespace conventions to match your standards
4. Add organization-specific rules to language files

### For Personal Use

1. Clone this repository locally
2. Customize universal standards as needed
3. Add language-specific files for languages you use

---

## ?? References

- [GitHub Copilot Documentation](https://docs.github.com/en/copilot)
- [.NET Coding Conventions](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions)
- [PEP 8 – Style Guide for Python Code](https://peps.python.org/pep-0008/)

---

## ?? License

This repository is provided as-is for use in your projects. Modify as needed.

---

## ?? Contributing

To suggest improvements:
1. Fork this repository
2. Create a feature branch
3. Submit a pull request

---

**Version:** 1.0  
**Last Updated:** 2026-02-14  
**Maintainer:** Rudy Wright

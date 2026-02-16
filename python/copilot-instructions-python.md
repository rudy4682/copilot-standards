# PYTHON COPILOT INSTRUCTIONS
Version: 1.0
Status: Active
Scope: All Python projects

---

## PYTHON VERSION

- **Minimum Version:** Python 3.10
- **Recommended:** Python 3.12 or later

---

## CODE STYLE

### REQUIRED:
- Follow PEP 8 style guide
- Use type hints for all function signatures
- Use docstrings for all public functions and classes
- Maximum line length: 100 characters

### PROHIBITED:
- Do NOT use `import *`
- Do NOT use mutable default arguments
- Do NOT use bare `except:` clauses

---

## TYPE HINTS

### REQUIRED:
```python
from typing import List, Dict, Optional

def process_data(items: List[str], config: Dict[str, str]) -> Optional[str]:
    """Process data and return result.
    
    Args:
        items: List of items to process
        config: Configuration dictionary
        
    Returns:
        Processed result or None if processing failed
    """
    pass
```

---

## ERROR HANDLING

### REQUIRED:
- Use specific exception types
- Log exceptions with context
- Use `try/except/finally` appropriately

### EXAMPLE:
```python
import logging

try:
    result = risky_operation()
except ValueError as e:
    logging.error(f"Invalid value: {e}")
    raise
except Exception as e:
    logging.exception("Unexpected error occurred")
    raise
```

---

## DEPENDENCIES

### REQUIRED:
- Use `requirements.txt` or `pyproject.toml`
- Pin major versions
- Document why each dependency is needed

---

## AUDIT HEADERS (PYTHON FILES)

All `.py` files MUST include:
```python
"""
FILE: {filename}.py
DIRECTORY: {relative_directory}
MODULE: {module_name}
CREATED_UTC: {created_utc_timestamp}
UPDATED_UTC: {updated_utc_timestamp}
PURPOSE: {brief_description}
"""
```

---

## END OF PYTHON COPILOT INSTRUCTIONS

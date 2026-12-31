# opsalanatrujillo-kit

Validate JSON files and print a normalized form.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m opsalanatrujillo_kit.cli --help
```

```python
from opsalanatrujillo_kit.core import OpsalanatrujilloTool

tool = OpsalanatrujilloTool()
print(tool)
```

## Layout

```
opsalanatrujillo_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 opsalanatrujillo

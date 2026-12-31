# xu-ruimne-kit

Count lines, words and characters, with totals.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m xu_ruimne_kit.cli --help
```

```python
from xu_ruimne_kit.core import XuRuimneTool

tool = XuRuimneTool()
print(tool)
```

## Layout

```
xu_ruimne_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 xu-ruimne

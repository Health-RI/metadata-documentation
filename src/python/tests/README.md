# Documentation utility tests

- [test_linkml_to_html.py](test_linkml_to_html.py): Reference-only semantic checks, pinned-source provenance, deterministic regeneration, HTML parity, and read-only drift rejection.
- [test_version_consistency.py](test_version_consistency.py): release version and UML diagram consistency.

Run from the repository root with the dependencies in [requirements.txt](../requirements.txt):

```bash
python -B -m pytest -v src/python/tests
```

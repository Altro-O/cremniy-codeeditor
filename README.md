# cremniy-codeeditor

Standalone code editor module extracted from `cremniy`.

It includes:
- `CustomCodeEditor` with buffer-backed rendering
- line cache, line index and UTF-8 decoding helpers
- bundled `QCodeEditor` syntax/style support and resources

## Build

```bash
cmake -S . -B build
cmake --build build
```

## Integration

The repository can be added back into `cremniy` or another Qt project as:
- a git submodule
- a git subtree
- a regular source dependency via `add_subdirectory`

Then link against `cremniy-codeeditor`.

> *This page is auto-generated from the plugin's README.*
> *Do not edit directly — changes will be overwritten on the next sync.*

# Qt Suite

Complete Qt development and testing toolkit: proactive specialist agents, 16 domain skills, scaffolding commands, and headless GUI testing via the bundled Qt Pilot MCP server. Covers PySide6, PyQt6, and C++/Qt.

## Summary

`qt-suite` handles both development and testing for Qt applications. Domain skills load at the right moment; specialist agents activate proactively during development and after code changes. Six commands cover project scaffolding, component generation, test generation, test execution, coverage analysis, and headless visual verification.

## Principles

**[P1] Right knowledge at the right moment**: Skills load contextually; agents trigger proactively.

**[P2] Testability is a first-class concern**: Every generated component includes `setObjectName()` calls for `gui-tester` compatibility.

**[P3] Complete implementations over pseudocode**: All generated code is runnable as-is. Stubs are clearly marked `# TODO`.

**[P4] Binding-agnostic where possible**: Skills and agents work with PySide6, PyQt6, and C++/Qt.

**[P5] Coverage-driven test generation**: Tests are generated from identified coverage gaps, not arbitrary files.

**[P6] Headless-first GUI testing**: Visual tests launch via Xvfb with no display server configuration required.

## Requirements

| Requirement | Purpose |
|-------------|---------|
| Python 3.11+ | Qt development + Qt Pilot MCP |
| PySide6 6.6+ or PyQt6 6.6+ | Qt bindings |
| Xvfb | Virtual display for headless GUI testing |
| lcov | C++ coverage HTML reports (optional) |
| cmake | C++ build/test (optional) |

## Installation

```
/plugin marketplace add L3DigitalNet/Claude-Code-Plugins
/plugin install qt-suite@l3digitalnet-plugins
```

Run `bash <plugin-root>/scripts/check-prerequisites.sh` to verify your setup.

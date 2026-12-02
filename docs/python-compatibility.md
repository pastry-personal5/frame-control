# Python compatibility findings

Reviewed on 2026-12-02 against commit `9b38812` on Apple Silicon macOS. Framecontrol declares Python 3.12 as its minimum and selects 3.12 by default. The locked dependencies installed and `fc --help` ran on CPython 3.13, 3.14, and 3.15. [Project metadata](../pyproject.toml) · [Default interpreter](../.python-version)

## What requires Python 3.12

Framecontrol set its Python 3.12 minimum in the initial commit `c11b4fd`, when the project had no dependencies.

- **NumPy 2.5.3** is the only direct dependency that requires Python 3.12 or newer. Framecontrol uses it for image processing, color analysis and correction, and timing forecasts. NumPy dropped Python 3.11 support in the 2.5 series. [NumPy release notes](https://numpy.org/devdocs/release/2.5.0-notes.html)
- **`httpx2-jsfetch` 1.0** also requires Python 3.12 or newer. It comes through `mcp` and `httpx2`, and the lockfile selects it only on Emscripten. [Lockfile](../uv.lock) · [PyPI release metadata](https://pypi.org/project/httpx2-jsfetch/1.0/)

## Results on newer interpreters

| CPython | Installation and startup | Test results |
| --- | --- | --- |
| 3.13.13 | Frozen sync and `fc --help` passed. | The focused YAML validation test passed. |
| 3.14.10 | Frozen sync and `fc --help` passed. Watchdog built from source. | The focused YAML validation test failed on the invalid-month error wording. |
| 3.15.1 | Frozen dependency sync, application imports, and `fc --help` passed. | A direct parser check reproduced the 3.14 error wording. |

The YAML parser rejects `!!timestamp 2026-99-99` and reports line 2 on both 3.14 and 3.15. Starting in 3.14, `datetime` reports `month must be in 1..12, not 99`. The test expects the earlier message with a closing parenthesis immediately after `1..12`. [Parser](../src/framecontrol/core/yaml_files.py) · [YAML validation test](../tests/core/test_draw_things_config.py) · [CPython 3.14 source](https://github.com/python/cpython/blob/v3.14.0/Modules/_datetimemodule.c)

`make check` ran on 3.13 and 3.14 in isolated copies that omitted local user parameter and configuration files. Both runs hit the Apple Vision failure previously reproduced on 3.12. The 3.15 run was limited to installation, imports, CLI startup, and the YAML parser check.

## Python 3.15 wheels

The lockfile lacks macOS ARM64 wheels for CPython 3.15 for `pydantic-core` 2.46.5, Watchdog 6.0.0, and PyYAML 6.0.3. All three built from source on this host. The Pydantic build used Rust. Pydantic 2.14.0 adds official Python 3.15 support, and newer Watchdog and PyYAML releases publish 3.15 wheels. [Locked Pydantic Core release](https://pypi.org/project/pydantic-core/2.46.5/) · [Pydantic 2.14.0](https://github.com/pydantic/pydantic/releases/tag/v2.14.0) · [Watchdog 7.1.1](https://pypi.org/project/watchdog/7.1.1/) · [PyYAML 6.0.4](https://pypi.org/project/PyYAML/6.0.4/)

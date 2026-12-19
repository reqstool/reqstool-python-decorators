# reqstool-python-decorators

[![Commit Activity](https://img.shields.io/github/commit-activity/m/reqstool/reqstool-python-decorators?label=commits&style=for-the-badge)](https://github.com/reqstool/reqstool-python-decorators/pulse)
[![GitHub Issues](https://img.shields.io/github/issues/reqstool/reqstool-python-decorators?style=for-the-badge&logo=github)](https://github.com/reqstool/reqstool-python-decorators/issues)
[![License](https://img.shields.io/github/license/reqstool/reqstool-python-decorators?style=for-the-badge&logo=opensourceinitiative)](LICENSE)
[![Build](https://img.shields.io/github/actions/workflow/status/reqstool/reqstool-python-decorators/build.yml?style=for-the-badge&logo=github)](https://github.com/reqstool/reqstool-python-decorators/actions/workflows/build.yml)
[![PyPI](https://img.shields.io/pypi/v/reqstool-python-decorators?style=for-the-badge&logo=pypi)](https://pypi.org/project/reqstool-python-decorators/)

Requirements traceability for developers and AI agents, from requirement to code to passing test.

reqstool-python-decorators provides the `@Requirements` and `@SVCs` decorators and a processor that scans your Python code for them and writes the `annotations.yml` that [reqstool](https://reqstool.github.io/reqstool-client/) reads.

## Install

Requires Python 3.13 or later.

```bash
pip install reqstool-python-decorators
```

## Example

Mark the code that implements a requirement and the test that verifies it:

```python
from reqstool_python_decorators.decorators.decorators import Requirements, SVCs


@Requirements("REQ_001")
def greet(name: str) -> str:
    return f"Hello, {name}"


@SVCs("SVC_001")
def test_greet():
    assert greet("World") == "Hello, World"
```

Generate `annotations.yml`:

```python
from reqstool_python_decorators.processors.decorator_processor import DecoratorProcessor

DecoratorProcessor().process_decorated_data(
    path_to_python_files=["src", "tests"],
    output_file="build/reqstool/annotations.yml",
)
```

The [Hatch](https://reqstool.github.io/reqstool-python-hatch-plugin/) and [Poetry](https://reqstool.github.io/reqstool-python-poetry-plugin/) plugins run the processor during your build.

## Documentation

The [reqstool-python-decorators documentation](https://reqstool.github.io/reqstool-python-decorators/) covers all decorator forms, the output, matching JUnit results and the processor options.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT. See [LICENSE](LICENSE).

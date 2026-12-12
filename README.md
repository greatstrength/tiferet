# Tiferet - Domain-Driven Design, beautifully balanced

[![PyPI](https://img.shields.io/pypi/v/tiferet?style=flat-square&logo=python&logoColor=white&color=3775A9)](https://pypi.org/project/tiferet/)
[![Python](https://img.shields.io/pypi/pyversions/tiferet?style=flat-square&logo=python&logoColor=white&color=3775A9)](https://pypi.org/project/tiferet/)
[![License](https://img.shields.io/github/license/greatstrength/tiferet?style=flat-square)](LICENSE)

**Tiferet** is a Python framework that brings **Domain-Driven Design** into focus with elegance and clarity.

Inspired by the Kabbalistic principle of harmony and beauty in balance, Tiferet helps you turn complex business logic into maintainable, configuration-driven applications - where purpose, structure, and execution feel naturally aligned.

### At a glance
- Blueprints-first app entry point via `build_app` (exported as `App`)  
- Domain events as the core unit of behavior  
- YAML for features, workflows, dependency injection, errors, CLI commands  
- Clean layering: domain objects • aggregates • transfer objects • services  
- Structured, multilingual errors built-in  
- Easy to extend to CLI, web, scripts, TUI, …
Current status: **2.2.3**
Unit tests use `@use_tester`, and YAML test modules run through the `tiferet-tester` console script - see [Testing Harness](docs/core/testing.md).

## Quick Start - Add two numbers in ~3 minutes

```bash
# 1. Set up environment
python3 -m venv tiferet-demo && source tiferet-demo/bin/activate
pip install tiferet
```

Create these files in your project folder:

**demo.py**
```python
"""Basic Calculator Quick Start"""

# *** imports

# ** infra
from tiferet import App

# *** blueprints

# ** blueprint: main
def main() -> None:
    '''
    Add two numbers through the calc.add feature and print the result.
    '''

    # Build the basic_calc session from config.yml (App is the build_app alias).
    app = App(
        'basic_calc',
        app_config='config.yml',
    )

    # Run the calc.add feature with two operands.
    result = app.run(
        feature_id='calc.add',
        data={'a': 19, 'b': 23},
    )

    # Print the sum (42).
    print(f'19 + 23 = {result}')

# Run the quick start when executed as a script.
if __name__ == '__main__':
    main()
```
**config.yml**
```yaml
sessions:
  basic_calc:
    name: Basic Calculator
    description: Basic calculator interface

services:
  add_number_event:
    module_path: app.events.calc
    class_name: AddNumber

features:
  calc:
    add:
      name: Add Numbers
      steps:
        - service_id: add_number_event
          name: Add a and b
```

**app/events/calc.py**  
(the domain event itself - very minimal)

```python
# *** imports

# ** infra
from tiferet.events import DomainEvent

# *** events

# ** event: add_number
class AddNumber(DomainEvent):
    '''
    A domain event that adds two numbers.
    '''

    # * method: execute
    def execute(self, a: int, b: int, **kwargs) -> int:
        '''
        Add a and b.

        :param a: The first operand.
        :type a: int
        :param b: The second operand.
        :type b: int
        :param kwargs: Additional keyword arguments.
        :type kwargs: dict
        :return: The sum of a and b.
        :rtype: int
        '''

        # Return the sum of a and b.
        return a + b
```

Run:

```bash
python demo.py
```

You should see the default logger's line for the feature, then the sum:

```
<timestamp> - default - INFO - Executed Feature - calc.add (3ms)
19 + 23 = 42
```

→ Want a full calculator (add, subtract, multiply, divide, sqrt, …) with CLI, validation and proper error handling?  
→ See the **[working example →](examples/basic_calculator/)** or follow the **[step-by-step Tutorial →](docs/tutorial/basic_calculator/index.md)**

## Why Tiferet?

- **Configuration as code** - features, DI, errors, CLI all live in YAML  
- **Domain logic stays pure** - focused events & aggregates  
- **Infrastructure is injectable** - file/db/utils behind clean service contracts  
- **Built for evolution** - today CLI, tomorrow FastAPI or TUI  
- **Strong testability** - events are easy to invoke in isolation

## Documentation & Guides

**Core architecture**  
- [Code Style & Artifact Comments](docs/core/code_style.md)  
- [Blueprints (build_app)](docs/core/blueprints.md)  
- [Testing Harness](docs/core/testing.md)  
- [Domain Objects](docs/core/domain.md)  
- [Domain Events](docs/core/events.md)  
- [Aggregates & Transfer Objects (Mappers)](docs/core/mappers.md)  
- [Service Interfaces](docs/core/interfaces.md)  
- [Dependency Injection (ServiceContainer & ServiceResolver)](docs/core/di.md)  
- [Repositories](docs/core/repos.md)  
- [Utilities (File/Yaml/Json/Toml/Csv/Sqlite)](docs/core/utils.md)

### Practical Guides 
**Domain Guides**  
- [Application Management](docs/guides/domain/app.md)  
- [Dependency Injection](docs/guides/domain/di.md)  
- [Feature Workflows](docs/guides/domain/feature.md)  
- [Error Handling](docs/guides/domain/error.md)  
- [CLI Integration](docs/guides/domain/cli.md)  
- [Logging](docs/guides/domain/logging.md)  
- [Tester](docs/guides/domain/tester.md)

**Event Guides**  
- [Application Events](docs/guides/events/app.md)  
- [Dependency Injection Events](docs/guides/events/di.md)  
- [Feature Events](docs/guides/events/feature.md)  
- [Error Events](docs/guides/events/error.md)  
- [CLI Integration Events](docs/guides/events/cli.md)  
- [Logging Events](docs/guides/events/logging.md)  
- [SQLite Events](docs/guides/events/sqlite.md)

**Utility Guides**  
- [File Loader](docs/guides/utils/file.md)  
- [YAML Loader](docs/guides/utils/yaml.md)  
- [JSON Loader](docs/guides/utils/json.md)  
- [TOML Loader](docs/guides/utils/toml.md)  
- [CSV Loader](docs/guides/utils/csv.md)  
- [Sqlite Connector](docs/guides/utils/sqlite.md)

**Other Component Guides**  
- [Interfaces](docs/guides/interfaces.md)  
- [Mappers (Aggregates & Transfer Objects)](docs/guides/mappers.md)  
- [Repositories](docs/guides/repos.md)  
- [Tester Blueprints](docs/guides/blueprints/tester.md)

**Tutorial**  
→ [Build a complete Calculator (events + CLI + configs)](docs/tutorial/basic_calculator/index.md)

## Contributing

We welcome feature requests, enhancements, bug reports, documentation improvements, and early adopters. Feature, enhancement, and bug fix requests are submitted as an RFP (Request for Proposal); see [docs/collab/rfp.md](docs/collab/rfp.md).

To work on Tiferet itself, install it in development mode with the `test` extra, then run the suite:

```bash
pip install -e '.[test]'
pytest
```

See [CONTRIBUTING.md](CONTRIBUTING.md) for the workflow: an RFP for any feature, enhancement, or bug fix request and for prototype work, a TRD for trunk reconstruction or a hotfix, and a Doc PR for docs and skills.

Questions, feedback, or just want to say hi?  
Reach out via email: andrew@greatstrength.me. To request a change, open an RFP.

Let's build software that feels as good as it works.
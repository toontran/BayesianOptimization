# CLAUDE.md — AI Assistant Guide for BayesianOptimization

## Project Overview

A pure Python implementation of Bayesian global optimization using Gaussian processes. The package finds the maximum of an unknown function in as few evaluations as possible by building a probabilistic surrogate model. Version 1.0.2, licensed under MIT.

**Core dependencies:** numpy (>=1.9.0), scipy (>=0.14.0), scikit-learn (>=0.18.0)

## Repository Structure

```
bayes_opt/                        # Main package (source of truth)
  __init__.py                     # Public API: BayesianOptimization, UtilityFunction, Events, ScreenLogger, JSONLogger
  bayesian_optimization.py        # Core optimizer: BayesianOptimization, Queue, Observable classes
  target_space.py                 # TargetSpace: parameter bounds, caching, observation storage
  util.py                         # UtilityFunction (UCB/EI/POI acquisition functions), acq_max, load_logs, ensure_rng
  logger.py                       # ScreenLogger (console) and JSONLogger (file persistence)
  observer.py                     # Observer pattern base class and _Tracker
  event.py                        # Event constants (OPTMIZATION_START/STEP/END)
tests/                            # pytest test suite
  test_bayesian_optimization.py   # Core optimizer tests
  test_target_space.py            # Parameter space tests
  test_util.py                    # Utility and acquisition function tests
  test_observer.py                # Observer/event system tests
  test_acceptance.py              # Integration tests
  test_queue.py                   # Queue tests
  test_logs.json                  # Test fixture data
examples/                         # Jupyter notebooks and example scripts
```

## Common Commands

### Run tests
```bash
pytest
```

### Run tests with coverage
```bash
pytest --cov-config .coveragerc --cov-report html --cov=bayes_opt
```

### Install in development mode
```bash
pip install -e .
```

## Architecture and Key Patterns

### Design Patterns
- **Observer pattern**: `Observable` base class dispatches events (`OPTMIZATION_START`, `OPTMIZATION_STEP`, `OPTMIZATION_END`) to subscribed listeners (loggers, custom observers)
- **Strategy pattern**: `UtilityFunction` encapsulates interchangeable acquisition functions (UCB, EI, POI)
- **Queue pattern**: `Queue` class enables lazy/deferred evaluation of probe points

### Core Data Flow
1. `BayesianOptimization.maximize()` is the main entry point
2. Initial points are randomly sampled, then the GP model guides exploration
3. `TargetSpace` stores all observations (params→target) and prevents duplicate evaluations via hash-based caching
4. `UtilityFunction` + `acq_max()` find the next point to evaluate using L-BFGS-B optimization over the acquisition function
5. The Gaussian Process uses a Matern kernel (nu=2.5) from scikit-learn

### Public API (exported from `__init__.py`)
- `BayesianOptimization` — main optimizer class
- `UtilityFunction` — acquisition function wrapper
- `Events` — event type constants
- `ScreenLogger` — console output observer
- `JSONLogger` — JSON file persistence observer

## Code Conventions

### Naming
- Classes: PascalCase (`BayesianOptimization`, `TargetSpace`)
- Functions/methods: snake_case (`maximize`, `random_sample`, `set_bounds`)
- Private members: leading underscore (`_space`, `_gp`, `_queue`)
- Constants: UPPER_CASE (`PBOUNDS`, `DEFAULT_EVENTS`)

### Known Quirk
The event names use the misspelling `OPTMIZATION` (missing an 'I') throughout the codebase. This is intentional/historical — do **not** "fix" this spelling as it is part of the public API.

### Style Notes
- No linter or formatter is configured — there are no flake8, black, ruff, or isort configs
- No type annotations (the codebase supports Python 2.7+)
- Docstrings are used but not in a strict format (no enforced docstring style)
- Property decorators are used for computed/read-only attributes

## Testing

- **Framework:** pytest (configured in `pytest.ini`)
- **Test-to-code ratio:** approximately 1:1 (911 lines of tests for 883 lines of source)
- **Coverage config:** `.coveragerc` — branch coverage enabled, excludes `logger.py`, `setup.py`, `examples/`, `tests/`
- **Test patterns:** Direct unit tests with `pytest.raises()` for error cases; helper functions create test fixtures inline (no conftest.py or shared fixtures)
- **No mocking framework** is imported — tests use simple function objects as targets

## CI/CD

- **Travis CI** (`.travis.yml`): tests against Python 2.7, 3.4, 3.5, 3.6
- **Coverage:** uploaded to Codecov after successful builds
- **No GitHub Actions, no pre-commit hooks, no Makefile**

## Build and Packaging

- **Build system:** setuptools via `setup.py` (no `pyproject.toml`)
- **Version:** manually maintained in `setup.py` (`version='1.0.2'`)
- **Distribution:** PyPI (`pip install bayesian-optimization`) and conda-forge

## Guidelines for Making Changes

1. **Read before editing** — always read relevant source files before modifying them
2. **Run `pytest`** after any code changes to verify nothing breaks
3. **Preserve the public API** — the 5 exports in `__init__.py` are the contract
4. **Respect the `OPTMIZATION` spelling** in event names — it's a legacy API detail
5. **Keep Python 2.7 compatibility in mind** — the codebase avoids type hints, f-strings, and Python 3-only features
6. **No linter to satisfy** — but follow the existing style (snake_case, underscore-prefixed privates, property decorators)
7. **Coverage exclusions** — `logger.py` is excluded from coverage; don't add coverage pragmas unless needed
8. **Tests live in `tests/`** with one test file per source module naming convention (`test_<module>.py`)

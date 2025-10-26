Testing setup and how to run tests

This project mirrors Astropy's testing setup. Below are the key steps and
commands for installing test dependencies and running the test suite using
tox and pytest.

Prerequisites
- Use an isolated Python environment (e.g., virtualenv or conda).
- Ensure you have a C compiler and build tools if developing compiled
  extensions.

Install testing dependencies
- Recommended editable install with all development and testing extras:

```
python -m pip install --editable '.[dev_all]'
```

Running tests with tox
- Tox provides the most robust way to run the suite (slower but closer to CI):

```
tox -e test-alldeps     # Run with all optional dependencies
tox -e test             # Minimal dependencies
tox -l -v               # List all available tox environments
tox -e codestyle        # Code style checks via ruff
```

- Pass options through to pytest by adding `--` after the tox command, e.g.:

```
tox -e test -- -v --pdb
```

- Create and activate a ready-to-use test environment for iterative work:

```
tox -e test-alldeps --develop --notest
source .tox/test-alldeps/bin/activate
```

Running tests with pytest directly
- Faster for iterative development once your environment is set up.
- If compiled extensions changed, rebuild them:

```
python -m pip install --editable '.[dev_all]'
```

- Run a subset of the suite:

```
pytest -P wcs,utils                 # Subpackages via pytest-filter-subpackage
pytest astropy/modeling             # Directory
pytest astropy/wcs/tests/test_wcs.py# Single file
pytest astropy/units -k float_dtype_promotion                 # Select by name
pytest astropy/units/tests/test_quantity.py::TestQuantityCreation::test_float_dtype_promotion
pytest astropy/wcs/index.rst        # Doc tests
pytest --last-failed                # Only rerun last failed tests
pytest --remote-data=any            # Require remote data
```

Parallel and coverage
- Run tests in parallel (requires pytest-xdist):

```
pytest -n 4       # Or -n auto to match CPU cores
```

- Generate coverage reports (requires pytest-cov):

```
pytest --cov astropy --cov-report html
```

Running tests on an installed package
- From outside the source tree, install the test extras and run tests:

```
python -m pip install "astropy[test]"
pytest --pyargs astropy
```

Notes
- Warnings can be treated as errors via pytest configuration in pyproject.toml.
- Many test-time dependencies are defined under the `test` extras in
  pyproject.toml.


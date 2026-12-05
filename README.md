# E-Commerce Store Test Plan

Test-planning assignment for the COMP.SE.200 Software Testing course at Tampere University. The project evaluates selected functions from a utility library against e-commerce scenarios covering product search, shopping-cart totals, and producer product imports.

## Test implementation

The tests use Mocha and Chai and cover utility behavior with both unit tests and a shopping-cart integration test. Product-oriented test data is stored in `src/tests/testData/`.

The tested utility functions include:

- `chunk`, `filter`, `get`, `map`, and `reduce`
- `isEmpty`
- `toInteger`, `toNumber`, and `upperFirst`
- `words`

The test suite is run on Node.js using npm. The coverage command uses `c8` to generate terminal and LCOV reports.

## Running locally

Install the project dependencies:

```bash
npm ci
```

Run the tests:

```bash
npm test
```

Run the tests and generate coverage reports:

```bash
npm run coverage
```

## Current test status

The local test run reports **74 passing and 6 failing tests**. The failing cases are:

- 3 `chunk` stub tests
- 2 `filter` stub tests
- 1 `get` test for an empty path

The latest coverage run reports **56.64% statements, 71.16% branches, 41.86% functions, and 56.64% lines** overall.

## Continuous integration

GitHub Actions runs the test suite and generates coverage on pushes to `main` and on pull requests. The workflow uploads `coverage/lcov.info` to Coveralls and fails the job if the test step reports a failure.

## Contributors

- Vikke Vähäkylä
- Mohammed Al-Saadi

## Repository contents

- `src/` - utility-library source code under test
- `src/tests/` - Mocha test files and product test data
- `coverage/` - generated coverage reports
- `.github/workflows/tests.yml` - GitHub Actions test and Coveralls workflow
- `package.json` - project and test-script configuration

## License notice

The `src/` directory contains its own license file. Do not remove or modify it.

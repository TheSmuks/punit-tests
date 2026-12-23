<div align="center">

# PUnit

**Unit tests for [Pike](https://pike.lysator.liu.se/)** — write test classes with clear assertions, run them with one command, report to any CI.

[![Release](https://img.shields.io/github/v/release/TheSmuks/punit-tests?label=release&color=0066b8)](https://github.com/TheSmuks/punit-tests/releases/latest)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](https://github.com/TheSmuks/punit-tests/blob/main/LICENSE)

[Install](#install) · [Quick start](#quick-start) · [Assertions](#assertions) · [Organizing tests](#organizing-tests) · [Command line](#command-line) · [Contributing](./CONTRIBUTING.md)

</div>

---

## What it gives you

- **Tests that read like Pike.** A test is a method whose name starts with `test_`. There is nothing to register.
- **Failures you can act on.** Each one shows the expected and actual value, with the file and line.
- **One test, many inputs.** Give a table of data and each row runs as its own test.
- **Run just what you need.** Filter by tag or name, stop at the first failure, retry or shuffle.
- **Reports for CI.** JUnit XML and TAP output are built in.

## Install

You need Pike 8.0. Install PUnit with [pmp](https://github.com/TheSmuks/pmp) from your project folder, then fetch the test runner:

```bash
pmp init     # only if the project has no pike.json yet
pmp install github.com/TheSmuks/punit-tests
curl -LO https://raw.githubusercontent.com/TheSmuks/punit-tests/v1.3.0/run_tests.pike
```

## Quick start

Save this as `tests/MathTests.pike`:

```pike
import PUnit;
inherit PUnit.TestCase;

void test_addition() {
  assert_equal(4, 2 + 2);
}

void test_bad_input_throws() {
  assert_throws_fn(lambda() { error("bad input\n"); });
}
```

Run every test in the `tests` folder:

```bash
pike -M modules run_tests.pike -v tests/
```

```text
[ MathTests ] (2 tests)
  ✓ MathTests::test_addition (0.0ms)
  ✓ MathTests::test_bad_input_throws (0.0ms)

Results: 2 passed (0.1ms)
```

Change `4` to `5` and you see what went wrong and where:

```text
  ✗ MathTests::test_addition (0.0ms)
     Expected 5 but got 4
       at tests/MathTests.pike:5
```

## Assertions

| To check | Use |
|---|---|
| Equality | `assert_equal(expected, actual)`, `assert_not_equal(expected, actual)` |
| The same object | `assert_same(expected, actual)`, `assert_not_same(expected, actual)` |
| True, false, zero, undefined | `assert_true(v)`, `assert_false(v)`, `assert_null(v)`, `assert_not_null(v)`, `assert_undefined(v)` |
| Order | `assert_gt(a, b)`, `assert_gte(a, b)`, `assert_lt(a, b)`, `assert_lte(a, b)` |
| Floating-point numbers | `assert_approx_equal(expected, actual, tolerance)` |
| Contents | `assert_contains(needle, haystack)`, `assert_contains_only(expected, actual)`, `assert_has_size(collection, size)`, `assert_each(items, checker)` |
| Text and types | `assert_match(pattern, text)`, `assert_type(type, v)` |
| Errors | `assert_throws(error_type, fn)`, `assert_throws_fn(fn)`, `assert_throws_message(error_type, message, fn)`, `assert_no_throw(fn)` |
| Always fail | `assert_fail(message)` |

The `checker` for `assert_each` is a function that returns true for a good item.

Locations are worked out from the call stack. To have them recorded exactly, put `#include <PUnit.pmod/macros.h>` at the top of the test file and add `-I modules` to the command.

## Organizing tests

### One test, many inputs

Name the test in `test_data` and it runs once per row, as `test_upper[0]` and `test_upper[1]`:

```pike
constant test_data = ([
  "test_upper": ({
    ([ "in": "pike", "out": "PIKE" ]),
    ([ "in": "Lsp",  "out": "LSP" ]),
  }),
]);

void test_upper(mapping row) {
  assert_equal(row->out, upper_case(row->in));
}
```

### Tags and skipping

```pike
constant test_tags = ([ "test_slow": ({ "slow" }) ]);
constant skip_tests = (< "test_not_ready" >);
```

A name can carry its tags too: `test_quick__math` is tagged `math`. Then choose what to run:

```bash
pike -M modules run_tests.pike --exclude-tag=slow tests/
pike -M modules run_tests.pike --tag=math tests/
```

### Setup and cleanup

| Method | Runs |
|---|---|
| `setup_class()` | Once, before the first test in the class |
| `setup()` | Before each test |
| `teardown()` | After each test, even when it fails |
| `teardown_class()` | Once, after the last test in the class |

## Command line

```text
pike -M modules run_tests.pike [options] <directories...>
```

| Option | What it does |
|---|---|
| `-v`, `--verbose` | Show each test by name |
| `-t`, `--tag=TAG` | Run only tests with this tag; repeatable |
| `-e`, `--exclude-tag=TAG` | Skip tests with this tag; repeatable |
| `-f`, `--filter=GLOB` | Run only tests whose name matches |
| `-s`, `--stop-on-failure` | Stop at the first failure |
| `--timeout=N` | Give up when a test takes longer than N seconds; in 1.3.0 this aborts the whole run with an error |
| `--retry=N` | Run a failed test up to N more times |
| `--randomize`, `--seed=N` | Shuffle the order; use the seed to repeat it |
| `--list`, `--list=verbose` | List the tests, with their tags |
| `--strict` | Treat mistakes in `test_tags`, `skip_tests` and `test_data` as errors |
| `--junit=FILE` | Write a JUnit XML report |
| `--tap` | Print TAP version 13 |
| `--no-color` | Print without colors |
| `--version`, `-h`, `--help` | Show the version or the help text |

The runner exits with 1 when a test fails and 0 when all pass. In CI, also check that it ran tests: if it finds no test class at all, for example because the only test file does not compile, it prints `No test classes found.` and exits with 0.

## Part of the Pike tooling family

| Project | What it does |
|---|---|
| [Pike Language Server](https://github.com/TheSmuks/pike-language-server) | Editor support for Pike in VS Code, Neovim, Helix and other LSP clients |
| [pike-fmt](https://github.com/TheSmuks/pike-fmt) | Code formatter for the command line and CI |
| [tree-sitter-pike](https://github.com/TheSmuks/tree-sitter-pike) | Fast, error-tolerant Pike parser |
| [pmp](https://github.com/TheSmuks/pmp) | Package manager for Pike modules |
| [PUnit](https://github.com/TheSmuks/punit-tests) | Unit-test framework |
| [pike-introspect](https://github.com/TheSmuks/pike-introspect) | Look up modules, classes and functions at runtime |

## Links

[Changelog](./CHANGELOG.md) · [Architecture](./ARCHITECTURE.md) · [Contributing](./CONTRIBUTING.md) · [Report an issue](https://github.com/TheSmuks/punit-tests/issues) · [MIT License](./LICENSE)

---
description: Run Playwright tests with various options like headed mode, debug mode, specific browsers, and more
---

# Playwright Test

Run your Playwright tests with configurable options.

## Usage

```bash
/playwright:test [test-file-pattern] [options]
```

## Examples

```bash
# Run all tests
/playwright:test

# Run specific test file
/playwright:test tests/example.spec.ts

# Run tests matching pattern
/playwright:test tests/**/*.spec.ts

# Run tests in headed mode
/playwright:test --headed

# Run tests with debug mode
/playwright:test --debug

# Run tests on specific browser
/playwright:test --browser=webkit
```

## Options

- `--headed` - Show browser window
- `--debug` - Enable debug mode with inspector
- `--browser=<chromium|firefox|webkit>` - Specify browser
- `--project=<name>` - Run specific project
- `--grep=<pattern>` - Run tests matching pattern
- `--workers=<number>` - Number of parallel workers
- `--reporter=<reporter>` - Specify reporter (list, line, json, etc.)

## Notes

- Make sure you've run `/playwright:install` first to install browsers
- Tests should be in the default Playwright test location or specify path

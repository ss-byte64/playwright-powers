---
description: Open and view the HTML test report from your last test run
---

# Playwright Show Report

Open and view the HTML test report from your last test run.

## Usage

```bash
/playwright:show-report [options]
```

## Examples

```bash
# Open the latest test report
/playwright:show-report

# Open specific report folder
/playwright:show-report playwright-report

# Open report and host on network
/playwright:show-report --host=0.0.0.0 --port=9323

# Open report from specific location
/playwright:show-report path/to/custom-report
```

## Options

- `--host=<host>` - Host to serve report on (default: localhost)
- `--port=<port>` - Port to serve report on (default: random free port)
- `--open` - Auto-open in browser (default: true)

## Notes

- The report opens in your default browser
- Includes screenshots, traces, and test results
- Great for debugging failed tests
- Share the hosted URL with your team for collaboration

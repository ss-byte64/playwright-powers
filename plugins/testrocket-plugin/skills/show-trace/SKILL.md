---
description: View and debug Playwright trace files to understand test execution and debug failures
---

# Playwright Show Trace

View and debug Playwright trace files to understand test execution.

## Usage

```bash
/playwright:show-trace <trace-file> [options]
```

## Examples

```bash
# Open a trace file
/playwright:show-trace trace.zip

# Open the most recent trace
/playwright:show-trace

# Open trace from specific location
/playwright:show-trace traces/trace-123.zip

# Open trace with browser GUI
/playwright:show-trace trace.zip --gui
```

## Options

- `--gui` - Open in browser GUI mode (default)
- `--json` - Output trace as JSON
- `<trace-file>` - Path to trace.zip file (defaults to latest)

## Notes

- Trace files capture screenshots, DOM snapshots, network requests
- Essential for debugging test failures in CI/CD
- Traces are saved when tests fail (if configured)
- Can step through test execution millisecond by millisecond
- Great for reproducing and fixing flaky tests

## Creating Traces

To generate trace files in your tests:

```typescript
test('example test', async ({ page }) => {
  await page.trace.start('trace');
  // Your test code
  await page.trace.stop({ path: 'trace.zip' });
});
```

Or use automatic traces in playwright.config.js:

```javascript
use: {
  trace: 'on-first-retry'
}
```

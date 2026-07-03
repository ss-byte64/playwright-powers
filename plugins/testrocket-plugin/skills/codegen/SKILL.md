---
description: Generate Playwright code by recording browser interactions interactively
---

# Playwright Codegen

Generate Playwright code interactively by recording your browser actions.

## Usage

```bash
/playwright:codegen [url] [options]
```

## Examples

```bash
# Start codegen and open page
/playwright:codegen https://example.com

# Start codegen without initial URL
/playwright:codegen

# Generate code for specific browser
/playwright:codegen --browser=firefox https://example.com

# Generate code in TypeScript (default)
/playwright:codegen --target=typescript https://example.com

# Generate code in JavaScript
/playwright:codegen --target=javascript https://example.com

# Generate code with specific viewport
/playwright:codegen --viewport-size=800x600 https://example.com
```

## Options

- `--browser=<chromium|firefox|webkit>` - Specify browser (default: chromium)
- `--target=<typescript|javascript|python|python-async|python-lambda>` - Output language
- `--viewport-size=<width>x<height>` - Browser viewport size
- `--device=<deviceScaleFactor>` - Emulate device (e.g., iPhone 12)
- `--save-storage=<file>` - Save session storage to file
- `--load-storage=<file>` - Load session storage from file
- `--ignore-https-errors` - Ignore HTTPS errors
- `--proxy=<server>` - Use proxy server

## Notes

- The codegen tool opens a browser window where you can interact with the page
- Your actions are recorded and displayed as Playwright code
- Copy the generated code into your test files
- Great for quickly generating test scenarios

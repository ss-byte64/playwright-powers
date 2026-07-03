---
description: Install the browser binaries required by Playwright (Chromium, Firefox, WebKit)
---

# Playwright Install

Install the browser binaries required by Playwright.

## Usage

```bash
/playwright:install [options]
```

## Examples

```bash
# Install all browser binaries
/playwright:install

# Install specific browser only
/playwright:install chromium

# Install multiple browsers
/playwright:install chromium firefox

# Install browsers for a specific JavaScript runner
/playwright:install --with-deps

# Force reinstall
/playwright:install --force
```

## Options

- `chromium` - Install Chromium browser
- `firefox` - Install Firefox browser
- `webkit` - Install WebKit browser
- `--with-deps` - Install system dependencies for Linux
- `--force` - Force reinstall even if already installed

## Notes

- Run this after installing Playwright npm package
- Browsers are large (Chromium: ~170MB, Firefox: ~80MB, WebKit: ~120MB)
- Required before running tests or using codegen
- Run again if you encounter browser launch issues

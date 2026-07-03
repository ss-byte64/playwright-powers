# 🎭 Playwright Powers

**The Ultimate Marketplace for Playwright Skills** - Boost your testing productivity with community-contributed automation tools.

## 🚀 About Playwright Powers

Playwright Powers is a curated marketplace where developers can discover, share, and install high-quality Playwright skills and plugins. Whether you're looking to speed up test execution, automate code generation, or enhance your debugging workflow, our community-driven marketplace has the tools you need.

## 📦 Available Plugins

### TestRocket 🚀
Boost your Playwright productivity with essential testing skills:
- `/testrocket:test` - Run Playwright tests with smart optimizations
- `/testrocket:codegen` - Generate Playwright code interactively
- `/testrocket:install` - Install browser binaries quickly
- `/testrocket:show-report` - View HTML test reports
- `/testrocket:show-trace` - Debug trace files efficiently

## 🔧 Installation

### Install the Marketplace
```bash
cd playwright-powers-plugins
claude --plugin-dir .
```

### Install Individual Plugins
```bash
# Install TestRocket
claude plugin install ./plugins/testrocket-plugin

# Or install from the marketplace
/testrocket --help
```

## 🤝 Contributing

We welcome contributions from the Playwright community! Here's how you can add your plugin to Playwright Powers:

### Adding a New Plugin

1. **Create your plugin structure:**
```bash
mkdir -p plugins/your-plugin-name/.claude-plugin
mkdir -p plugins/your-plugin-name/skills/your-skill
```

2. **Create your plugin manifest:**
Create `plugins/your-plugin-name/.claude-plugin/plugin.json`:
```json
{
  "name": "your-plugin-name",
  "description": "Your plugin description",
  "version": "1.0.0",
  "author": {
    "name": "Your Name",
    "email": "your.email@example.com"
  }
}
```

3. **Add your skills:**
Create `plugins/your-plugin-name/skills/your-skill/SKILL.md` with your skill implementation.

4. **Update the catalog:**
Add your plugin to `CATALOG.json` following the existing format.

5. **Submit a pull request** with your plugin!

### Plugin Guidelines

- **Quality**: Skills should be well-documented and thoroughly tested
- **Productivity**: Focus on enhancing developer productivity
- **Community**: Consider what would benefit the wider Playwright community
- **Documentation**: Include clear usage examples and instructions

## 📊 Marketplace Structure

```
playwright-powers-plugins/
├── .claude-plugin/
│   └── marketplace.json         # Marketplace catalog
├── plugins/                      # Community plugins
│   ├── testrocket-plugin/
│   │   ├── .claude-plugin/
│   │   │   └── plugin.json      # Plugin manifest
│   │   └── skills/              # Plugin skills
│   │       ├── test/
│   │       ├── codegen/
│   │       ├── install/
│   │       ├── show-report/
│   │       └── show-trace/
├── CATALOG.json                  # Marketplace catalog
├── README.md                     # This file
├── CONTRIBUTING.md               # Contribution guidelines
└── LICENSE                       # MIT License
```

## 🎯 Vision

Playwright Powers aims to be the go-to marketplace for Playwright developers seeking to:
- **Accelerate** their testing workflows
- **Automate** repetitive tasks
- **Enhance** debugging capabilities
- **Share** innovative solutions with the community

## 📜 License

This marketplace is licensed under the MIT License. See [LICENSE](LICENSE) for details.

## 🙏 Acknowledgments

- Built for [Claude Code](https://claude.ai/claude-code)
- Powered by [Playwright](https://playwright.dev/)
- Inspired by the amazing Playwright community

## 🔗 Links

- [Playwright Documentation](https://playwright.dev/docs/intro)
- [Claude Code Documentation](https://docs.anthropic.com/claude/code)
- [Original Playwright Plugin](https://github.com/ss-byte64/claude-playwright-plugin)

---

**Ready to supercharge your Playwright workflow?** Explore Playwright Powers today! 🎭⚡

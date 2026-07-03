# Contributing to Playwright Powers 🎭

Thank you for your interest in contributing to Playwright Powers! This document provides guidelines and instructions for contributing plugins and skills to our marketplace.

## 🌟 What We're Looking For

We welcome contributions that:
- **Enhance developer productivity** with Playwright
- **Solve real testing challenges** faced by developers
- **Are well-documented** and easy to use
- **Follow best practices** for code quality and testing

## 📋 How to Contribute

### 1. Create Your Plugin

Follow the standard plugin structure:

```
your-plugin-name/
├── .claude-plugin/
│   └── plugin.json      # Plugin manifest (required)
├── skills/              # Your skills (optional)
│   ├── skill-one/
│   │   └── SKILL.md
│   └── skill-two/
│       └── SKILL.md
└── README.md            # Plugin documentation
```

### 2. Plugin Manifest

Create a `.claude-plugin/plugin.json` file:

```json
{
  "name": "your-plugin-name",
  "description": "Clear, concise description of what your plugin does",
  "version": "1.0.0",
  "author": {
    "name": "Your Name",
    "email": "your.email@example.com"
  },
  "homepage": "https://github.com/yourusername/your-plugin",
  "repository": "https://github.com/yourusername/your-plugin.git",
  "license": "MIT"
}
```

### 3. Skill Implementation

Each skill should have a `SKILL.md` file with:

```markdown
---
description: Clear description of what this skill does
---

# Skill Name

Brief description of the skill.

## Usage

```bash
/plugin-name:skill-name [arguments]
```

## Examples

```bash
/example usage
```

## Options

- `--option` - Description of option

## Notes

Additional helpful information for users
```

### 4. Update the Catalog

Add your plugin to `CATALOG.json`:

```json
{
  "plugins": [
    {
      "name": "your-plugin-name",
      "description": "Your plugin description",
      "version": "1.0.0",
      "author": {
        "name": "Your Name",
        "email": "your.email@example.com"
      },
      "homepage": "https://github.com/yourusername/your-plugin",
      "repository": "https://github.com/yourusername/your-plugin.git",
      "license": "MIT",
      "skills": ["skill-one", "skill-two"],
      "tags": ["relevant", "tags"],
      "category": "Developer Productivity"
    }
  ]
}
```

### 5. Submit a Pull Request

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-plugin`)
3. Commit your changes (`git commit -m 'Add amazing plugin'`)
4. Push to the branch (`git push origin feature/amazing-plugin`)
5. Open a Pull Request

## 🎯 Quality Guidelines

### Code Quality
- Skills should be well-tested and documented
- Follow existing code style and patterns
- Include error handling where appropriate

### Documentation
- Provide clear usage examples
- Document all options and parameters
- Include troubleshooting tips

### Testing
- Test your skills in various scenarios
- Ensure compatibility with different Playwright versions
- Document any limitations or requirements

## 📝 Review Process

All submissions go through a review process:
1. **Automated checks** - Structure and syntax validation
2. **Manual review** - Quality and usefulness assessment
3. **Testing** - Verify skills work as documented
4. **Approval** - Merge into the marketplace

## 🏷️ Plugin Categories

We organize plugins into categories:
- **Developer Productivity** - Tools that enhance workflow
- **Testing & QA** - Test creation and execution tools
- **Automation** - Browser automation utilities
- **Debugging** - Debugging and analysis tools

## 💡 Tips for Great Contributions

1. **Start small** - Focus on solving one specific problem well
2. **Document thoroughly** - Good docs make great plugins
3. **Think community** - What helps the most users?
4. **Test extensively** - Ensure reliability across scenarios
5. **Stay current** - Keep up with Playwright updates

## 🆘 Getting Help

If you need help:
- Check existing plugins for examples
- Open an issue for questions
- Join our community discussions

## 📜 License

By contributing, you agree that your contributions will be licensed under the MIT License.

---

**Ready to contribute?** We can't wait to see what you'll build! 🚀

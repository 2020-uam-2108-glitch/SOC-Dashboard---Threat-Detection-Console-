# Contributing to SOC Dashboard

Thank you for your interest in contributing to SOC Dashboard!

## Code of Conduct

By participating in this project, you agree to maintain a respectful and inclusive environment for everyone.

## How Can I Contribute?

### Reporting Bugs

Before submitting a bug report:
1. Check the existing issues to avoid duplicates
2. Use the bug report template
3. Include:
   - Clear description
   - Steps to reproduce
   - Expected vs actual behavior
   - Browser/OS information
   - Screenshots if applicable

### Suggesting Features

1. Check existing feature requests
2. Use the feature request template
3. Explain the use case and benefits
4. Consider backwards compatibility

### Pull Requests

#### Process

1. **Fork the repository**
   ```bash
   git clone https://github.com/yourusername/soc-dashboard.git
   cd soc-dashboard
   ```

2. **Create a feature branch**
   ```bash
   git checkout -b feature/your-feature-name
   # or
   git checkout -b fix/your-bug-fix
   ```

3. **Make your changes**
   - Follow the existing code style
   - Add comments for complex logic
   - Update documentation as needed

4. **Test your changes**
   ```bash
   npm install
   node test.js
   ```

5. **Commit with clear messages**
   ```bash
   git commit -m "Add: brief description of changes"
   ```

6. **Push and create PR**
   ```bash
   git push origin feature/your-feature-name
   ```

#### PR Guidelines

- **Title**: Clear and descriptive
- **Description**: Explain what/why/how
- **Screenshots**: For UI changes
- **Tests**: Include or update tests
- **Docs**: Update if needed

#### Branch Naming

- `feature/` - New features
- `fix/` - Bug fixes
- `refactor/` - Code refactoring
- `docs/` - Documentation
- `test/` - Test additions
- `chore/` - Maintenance tasks

### Style Guides

#### JavaScript
- Use ES6+ syntax
- 2 spaces for indentation
- Semicolons required
- Descriptive variable names

#### CSS
- Follow BEM naming convention
- Group related properties
- Use CSS custom properties (variables)
- Mobile-first responsive design

#### HTML
- Semantic elements
- Accessible markup
- Data attributes for JS hooks

## Development Setup

```bash
# Clone
git clone https://github.com/yourusername/soc-dashboard.git
cd soc-dashboard

# Install dev dependencies
npm install

# Run tests
node test.js

# Serve locally (optional)
npx serve
```

## Questions?

- Open an issue for bugs/features
- Check existing discussions
- Review the README and SPEC.md

## Recognition

Contributors will be recognized in:
- The project's contributors section
- Release notes for significant contributions

Thank you for making this project better!

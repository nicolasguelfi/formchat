# Contributing to FormChat

Thank you for your interest in contributing to FormChat! This document provides guidelines and information for contributors.

## 🚀 Getting Started

### Prerequisites

- Python 3.11+
- Node.js 18+ (for frontend development)
- Git
- PostgreSQL 14+
- Redis 6+

### Development Setup

1. **Fork and Clone**
```bash
git clone https://github.com/your-username/formchat.git
cd formchat
```

2. **Install Dependencies**
```bash
# Backend
uv venv
uv pip install -e ".[dev]"

# Frontend
cd frontend
npm install
```

3. **Environment Setup**
```bash
cp .env.example .env
# Edit .env with your configuration
```

4. **Database Setup**
```bash
uv run python scripts/setup_database.py
```

## 🛠️ Development Workflow

### Branch Naming

- `feature/description` - New features
- `fix/description` - Bug fixes
- `docs/description` - Documentation updates
- `refactor/description` - Code refactoring
- `test/description` - Test improvements

### Commit Messages

Follow the [Conventional Commits](https://www.conventionalcommits.org/) specification:

```
type(scope): description

[optional body]

[optional footer(s)]
```

Types:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, etc.)
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks

Examples:
```
feat(agents): add calculation engine agent
fix(validation): resolve email validation bug
docs(api): update endpoint documentation
```

## 🧪 Testing

### Running Tests

```bash
# All tests
uv run pytest

# Specific test file
uv run pytest tests/test_agents.py

# With coverage
uv run pytest --cov=formchat --cov-report=html

# Frontend tests
cd frontend
npm test
```

### Test Guidelines

- Write tests for new features
- Maintain test coverage above 80%
- Use descriptive test names
- Mock external dependencies
- Test both success and failure cases

## 📝 Code Style

### Python Code Style

We use:
- **Black** for code formatting
- **Ruff** for linting
- **MyPy** for type checking

```bash
# Format code
uv run black .

# Lint code
uv run ruff check .

# Type check
uv run mypy .
```

### Frontend Code Style

We use:
- **Prettier** for formatting
- **ESLint** for linting
- **TypeScript** for type safety

```bash
cd frontend
npm run format
npm run lint
npm run type-check
```

### Pre-commit Hooks

Install pre-commit hooks:

```bash
uv run pre-commit install
```

## 🏗️ Architecture Guidelines

### Backend Architecture

- Follow the **agent-based architecture** pattern
- Use **async/await** for I/O operations
- Implement proper **error handling** and logging
- Use **Pydantic models** for data validation
- Follow **FastAPI best practices**

### Frontend Architecture

- Use **LobeChat plugin architecture**
- Implement **React best practices**
- Use **TypeScript** for type safety
- Follow **component composition** patterns
- Implement proper **state management**

### Database Guidelines

- Use **Alembic** for migrations
- Follow **SQLAlchemy best practices**
- Implement proper **indexing**
- Use **connection pooling**
- Handle **database errors** gracefully

## 🔒 Security Guidelines

### Data Protection

- Never commit sensitive data
- Use environment variables for secrets
- Implement proper **input validation**
- Use **parameterized queries**
- Follow **RGPD compliance** guidelines

### Authentication & Authorization

- Use **secure authentication** methods
- Implement **proper session management**
- Use **HTTPS** in production
- Validate **user permissions**
- Log **security events**

## 📚 Documentation

### Code Documentation

- Use **docstrings** for all public functions
- Follow **Google docstring** format
- Document **complex algorithms**
- Include **type hints**
- Add **inline comments** for complex logic

### API Documentation

- Document all **API endpoints**
- Include **request/response examples**
- Document **error responses**
- Use **OpenAPI/Swagger** specifications
- Keep documentation **up to date**

## 🐛 Bug Reports

When reporting bugs, please include:

1. **Clear description** of the issue
2. **Steps to reproduce**
3. **Expected behavior**
4. **Actual behavior**
5. **Environment details** (OS, Python version, etc.)
6. **Error logs** if applicable

Use the bug report template in GitHub issues.

## 💡 Feature Requests

When requesting features, please include:

1. **Clear description** of the feature
2. **Use case** and motivation
3. **Proposed implementation** (if any)
4. **Alternatives considered**
5. **Additional context**

Use the feature request template in GitHub issues.

## 🔄 Pull Request Process

1. **Create a feature branch** from `main`
2. **Make your changes** following the guidelines
3. **Add tests** for new functionality
4. **Update documentation** if needed
5. **Run tests** and ensure they pass
6. **Submit a pull request** with a clear description

### Pull Request Template

```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Testing
- [ ] Tests pass locally
- [ ] New tests added
- [ ] Manual testing completed

## Checklist
- [ ] Code follows style guidelines
- [ ] Self-review completed
- [ ] Documentation updated
- [ ] No breaking changes (or documented)
```

## 🏷️ Release Process

### Version Numbering

We follow [Semantic Versioning](https://semver.org/):

- **MAJOR**: Breaking changes
- **MINOR**: New features (backward compatible)
- **PATCH**: Bug fixes (backward compatible)

### Release Checklist

- [ ] Update version numbers
- [ ] Update CHANGELOG.md
- [ ] Run full test suite
- [ ] Update documentation
- [ ] Create release notes
- [ ] Tag the release

## 🤝 Community Guidelines

### Code of Conduct

- Be respectful and inclusive
- Welcome newcomers
- Provide constructive feedback
- Help others learn and grow
- Follow the [Contributor Covenant](https://www.contributor-covenant.org/)

### Communication

- Use **GitHub Issues** for bugs and features
- Use **GitHub Discussions** for questions
- Use **Discord** for real-time chat
- Be patient and helpful
- Search existing issues before creating new ones

## 📞 Getting Help

- 📧 Email: dev@formchat.ai
- 💬 Discord: [FormChat Community](https://discord.gg/formchat)
- 📖 Documentation: [docs.formchat.ai](https://docs.formchat.ai)
- 🐛 Issues: [GitHub Issues](https://github.com/your-username/formchat/issues)

## 🎉 Recognition

Contributors will be recognized in:
- README.md contributors section
- Release notes
- Project documentation
- Community highlights

Thank you for contributing to FormChat! 🚀

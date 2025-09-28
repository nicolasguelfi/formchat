# Setup Remote Repository (GitHub)

## Instructions to connect to GitHub

### 1. Create GitHub Repository

1. Go to [GitHub](https://github.com) and sign in
2. Click "New repository" or go to https://github.com/new
3. Repository name: `formchat`
4. Description: `Dynamic Form Chatbot with AI Agents using LangGraph + LobeChat`
5. Set to **Public** or **Private** (your choice)
6. **DO NOT** initialize with README, .gitignore, or license (we already have these)
7. Click "Create repository"

### 2. Connect Local Repository to GitHub

Run these commands in your terminal:

```bash
# Add the remote origin (replace YOUR_USERNAME with your GitHub username)
git remote add origin https://github.com/YOUR_USERNAME/formchat.git

# Rename main branch (if needed)
git branch -M main

# Push to GitHub
git push -u origin main
```

### 3. Alternative: Using SSH (Recommended)

If you have SSH keys set up with GitHub:

```bash
# Add SSH remote
git remote add origin git@github.com:YOUR_USERNAME/formchat.git

# Push to GitHub
git push -u origin main
```

### 4. Verify Connection

```bash
# Check remote configuration
git remote -v

# Should show:
# origin  https://github.com/YOUR_USERNAME/formchat.git (fetch)
# origin  https://github.com/YOUR_USERNAME/formchat.git (push)
```

### 5. Set Repository Settings (Optional)

After pushing, you can configure:

1. **Repository Settings** → **General**
   - Add topics: `chatbot`, `ai`, `langgraph`, `lobechat`, `forms`, `python`
   - Set website URL: `https://docs.formchat.ai` (when available)
   - Set description: `Dynamic Form Chatbot with AI Agents using LangGraph + LobeChat`

2. **Repository Settings** → **Pages**
   - Source: Deploy from a branch
   - Branch: `gh-pages` (for documentation)

3. **Repository Settings** → **Issues**
   - Enable Issues
   - Add issue templates

4. **Repository Settings** → **Actions**
   - Enable GitHub Actions for CI/CD

### 6. Create GitHub Actions Workflow (Optional)

Create `.github/workflows/ci.yml`:

```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  test:
    runs-on: ubuntu-latest
    
    services:
      postgres:
        image: postgres:14
        env:
          POSTGRES_PASSWORD: postgres
          POSTGRES_DB: formchat_test
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
        ports:
          - 5432:5432
      
      redis:
        image: redis:6
        options: >-
          --health-cmd "redis-cli ping"
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
        ports:
          - 6379:6379

    steps:
    - uses: actions/checkout@v4
    
    - name: Set up Python
      uses: actions/setup-python@v4
      with:
        python-version: '3.11'
    
    - name: Install uv
      uses: astral-sh/setup-uv@v2
      with:
        version: "latest"
    
    - name: Install dependencies
      run: uv pip install -e ".[dev]"
    
    - name: Run tests
      run: uv run pytest
    
    - name: Run linting
      run: |
        uv run ruff check .
        uv run mypy .
        uv run black --check .
```

### 7. Repository Features to Enable

1. **Issues**: Enable for bug reports and feature requests
2. **Projects**: Create project boards for development tracking
3. **Wiki**: Optional documentation wiki
4. **Discussions**: Community discussions and Q&A
5. **Actions**: CI/CD workflows
6. **Packages**: Docker images or Python packages

### 8. Branch Protection Rules (Recommended)

1. Go to **Settings** → **Branches**
2. Add rule for `main` branch:
   - Require pull request reviews before merging
   - Require status checks to pass before merging
   - Require branches to be up to date before merging
   - Include administrators

### 9. Code of Conduct (Optional)

Add `CODE_OF_CONDUCT.md`:

```markdown
# Contributor Covenant Code of Conduct

## Our Pledge

We pledge to make participation in our project a harassment-free experience for everyone...

[Full text available at: https://www.contributor-covenant.org/version/2/1/code_of_conduct.html]
```

### 10. Security Policy (Optional)

Add `SECURITY.md`:

```markdown
# Security Policy

## Supported Versions

| Version | Supported          |
| ------- | ------------------ |
| 0.1.x   | :white_check_mark: |

## Reporting a Vulnerability

Please report security vulnerabilities to: security@formchat.ai

Do not open public issues for security vulnerabilities.
```

## Next Steps After Setup

1. **Clone on other machines**: `git clone https://github.com/YOUR_USERNAME/formchat.git`
2. **Create feature branches**: `git checkout -b feature/your-feature`
3. **Push branches**: `git push origin feature/your-feature`
4. **Create Pull Requests** for code review
5. **Set up development environment** on other machines
6. **Configure deployment** with Railway or other platforms

## Troubleshooting

### Authentication Issues
```bash
# If you get authentication errors, use personal access token
git remote set-url origin https://YOUR_TOKEN@github.com/YOUR_USERNAME/formchat.git
```

### Permission Denied
```bash
# Check SSH key setup
ssh -T git@github.com
```

### Large File Issues
```bash
# If you accidentally committed large files
git filter-branch --force --index-filter 'git rm --cached --ignore-unmatch path/to/large/file' --prune-empty --tag-name-filter cat -- --all
```

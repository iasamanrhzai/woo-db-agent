# 📦 Build and Publish Guide

Complete step-by-step guide to build and publish your WooCommerce Gemini Query package to PyPI.

## 📁 Step 1: Create the Directory Structure

Create the following directory structure:

```
woo-db-agent/
├── woo-db-agent/
│   ├── __init__.py
│   ├── config.py
│   ├── core.py
│   ├── executor.py
│   └── cli.py
├── tests/
│   └── __init__.py
├── setup.py
├── pyproject.toml
├── README.md
├── LICENSE
├── MANIFEST.in
├── .gitignore
└── requirements.txt
```

**Command to create structure:**
```bash
mkdir -p woo-db-agent/woocommerce_gemini_query
mkdir -p woo-db-agent/tests
cd woo-db-agent
```

## 📝 Step 2: Copy All Module Files

Copy all the module files I created into their respective locations:
- `__init__.py` → `woo-db-agent/__init__.py`
- `config.py` → `woo-db-agent/config.py`
- `core.py` → `woo-db-agent/core.py`
- `executor.py` → `woo-db-agent/executor.py`
- `cli.py` → `woo-db-agent/cli.py`

And root files:
- `setup.py`, `pyproject.toml`, `README.md`, `LICENSE`, `MANIFEST.in`, `.gitignore`, `requirements.txt`

## ⚙️ Step 3: Customize Your Package

Edit these files with your information:

### `setup.py` and `pyproject.toml`
```python
author="Your Real Name"
author_email="your.real.email@example.com"
url="https://github.com/yourusername/woocommerce-gemini-query"
```

### `README.md`
- Update with your GitHub username
- Add any additional documentation

### `LICENSE`
- Update the year and your name

## 🔒 Step 4: Remove Hardcoded API Key (CRITICAL!)

Make sure your code uses environment variables:
```python
api_key = os.getenv('GEMINI_API_KEY')
```

**NEVER commit API keys to Git!**

## 🧪 Step 5: Test Locally

```bash
# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install in development mode
pip install -e .

# Test importing
python -c "from woocommerce_gemini_query import WooCommerceQueryGenerator; print('✅ Import successful!')"

# Test CLI
woo-gemini-query --help
```

## 🏗️ Step 6: Build the Package

```bash
# Install build tools
pip install build twine

# Clean previous builds
rm -rf build/ dist/ *.egg-info

# Build the package
python -m build

# This creates:
# dist/woocommerce_gemini_query-0.1.0.tar.gz
# dist/woocommerce_gemini_query-0.1.0-py3-none-any.whl
```

## 🔍 Step 7: Check the Package

```bash
# Check package for errors
twine check dist/*

# Should output: "Checking dist/... PASSED"
```

## 🧪 Step 8: Test on TestPyPI (Recommended)

TestPyPI is a separate instance of PyPI for testing.

```bash
# 1. Create account at https://test.pypi.org/account/register/

# 2. Create API token at https://test.pypi.org/manage/account/token/

# 3. Upload to TestPyPI
twine upload --repository testpypi dist/*

# When prompted:
# Username: __token__
# Password: <your-testpypi-api-token>
```

### Test Installation from TestPyPI

```bash
# Create new virtual environment
python -m venv test_env
source test_env/bin/activate

# Install from TestPyPI
pip install --index-url https://test.pypi.org/simple/ \
    --extra-index-url https://pypi.org/simple/ \
    woocommerce-gemini-query

# Test it
woo-gemini-query
```

## 🚀 Step 9: Publish to PyPI (Production)

Once you've tested on TestPyPI and everything works:

```bash
# 1. Create account at https://pypi.org/account/register/

# 2. Create API token at https://pypi.org/manage/account/token/

# 3. Upload to PyPI
twine upload dist/*

# When prompted:
# Username: __token__
# Password: <your-pypi-api-token>
```

## 🎉 Step 10: Verify Installation

```bash
# Anyone can now install your package
pip install woocommerce-gemini-query

# And use it
woo-gemini-query
```

Your package is now live at: `https://pypi.org/project/woocommerce-gemini-query/`

## 🔄 Step 11: Update Package (Future Releases)

When you want to release a new version:

1. **Update version number** in:
   - `setup.py` → `version="0.1.1"`
   - `pyproject.toml` → `version = "0.1.1"`
   - `woocommerce_gemini_query/__init__.py` → `__version__ = "0.1.1"`

2. **Update CHANGELOG** (create `CHANGELOG.md`):
   ```markdown
   ## [0.1.1] - 2024-10-13
   ### Fixed
   - Bug fix description
   
   ### Added
   - New feature description
   ```

3. **Build and upload**:
   ```bash
   rm -rf dist/
   python -m build
   twine upload dist/*
   ```

## 🐙 Step 12: Setup GitHub Repository (Optional but Recommended)

```bash
# Initialize git
git init
git add .
git commit -m "Initial commit"

# Create repository on GitHub, then:
git remote add origin https://github.com/yourusername/woocommerce-gemini-query.git
git branch -M main
git push -u origin main
```

### Add GitHub Actions for Auto-Publishing

Create `.github/workflows/publish.yml`:

```yaml
name: Publish to PyPI

on:
  release:
    types: [published]

jobs:
  pypi-publish:
    name: Upload release to PyPI
    runs-on: ubuntu-latest
    permissions:
      id-token: write
    steps:
      - uses: actions/checkout@v4
      
      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.10'
      
      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install build twine
      
      - name: Build package
        run: python -m build
      
      - name: Publish to PyPI
        uses: pypa/gh-action-pypi-publish@release/v1
        with:
          password: ${{ secrets.PYPI_API_TOKEN }}
```

Then add your PyPI API token to GitHub Secrets:
1. Go to your repo → Settings → Secrets and variables → Actions
2. Add new secret: `PYPI_API_TOKEN`

## 📊 Version Numbering (Semantic Versioning)

- `0.1.0` - Initial release
- `0.1.1` - Bug fixes
- `0.2.0` - New features (backwards compatible)
- `1.0.0` - Stable, production-ready release
- `2.0.0` - Breaking changes

## 🛠️ Useful Commands

```bash
# Check package metadata
pip show woocommerce-gemini-query

# List installed files
pip show -f woocommerce-gemini-query

# Uninstall
pip uninstall woocommerce-gemini-query

# Install specific version
pip install woocommerce-gemini-query==0.1.0

# Upgrade to latest
pip install --upgrade woocommerce-gemini-query
```

## 📚 Additional Resources

- PyPI Help: https://pypi.org/help/
- Python Packaging Guide: https://packaging.python.org/
- Setuptools Documentation: https://setuptools.pypa.io/
- Twine Documentation: https://twine.readthedocs.io/

## ⚠️ Pre-Publishing Checklist

- [ ] All files created and in correct locations
- [ ] Removed hardcoded API keys and credentials
- [ ] Updated author information
- [ ] Updated GitHub URLs
- [ ] Tested locally with `pip install -e .`
- [ ] Built package successfully
- [ ] Checked package with `twine check`
- [ ] Tested on TestPyPI
- [ ] Created PyPI account
- [ ] Created API token
- [ ] Ready to upload!

## 🎯 Quick Command Reference

```bash
# Complete workflow
python -m venv venv && source venv/bin/activate
pip install build twine
python -m build
twine check dist/*
twine upload --repository testpypi dist/*  # Test first
twine upload dist/*  # Production release
```

Good luck with your package! 🚀
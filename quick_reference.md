# 🚀 Quick Reference Card

## 📁 Complete File Structure

```
woo-db-agent/
├── woo-db-agent/
│   ├── __init__.py           # Package initialization
│   ├── config.py             # Configuration & schema
│   ├── core.py               # Query generator class
│   ├── executor.py           # Database execution
│   └── cli.py                # Command-line interface
├── tests/
│   ├── __init__.py
│   └── test_basic.py         # Basic tests
├── .github/
│   └── workflows/
│       └── publish.yml       # Auto-publish workflow
├── setup.py                  # Package setup (setuptools)
├── pyproject.toml            # Modern package config
├── README.md                 # Documentation
├── LICENSE                   # MIT License
├── MANIFEST.in              # Include additional files
├── .gitignore               # Git ignore rules
├── requirements.txt         # Dependencies
└── BUILD_AND_PUBLISH_GUIDE.md  # This guide!
```

## ⚡ Quick Commands

### Setup & Test
```bash
# Create structure
mkdir -p woo-db-agent/woo-db-agent tests

# Install dev mode
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -e .

# Test imports
python -c "from woodagent import WooCommerceQueryGenerator; print('✅')"

# Run tests
pip install pytest
pytest tests/ -v
```

### Build & Publish
```bash
# Build
pip install build twine
python -m build

# Check
twine check dist/*

# Test on TestPyPI
twine upload --repository testpypi dist/*

# Publish to PyPI
twine upload dist/*
```

## 📦 Package Usage

### CLI Mode
```bash
woo-gemini-query
```

### Library Mode
```python
from woocommerce_gemini_query import (
    WooCommerceQueryGenerator,
    execute_query,
    display_results
)

# Initialize
gen = WooCommerceQueryGenerator(api_key="your-key")

# Generate query
sql = gen.generate_query("Show products under $50")

# Execute
result = execute_query(
    sql, 
    host="localhost",
    database="wp_db",
    user="user",
    password="pass"
)

# Display
display_results(result)
```

## 🔧 Configuration Files

### setup.py - Update These:
- `name` (package name on PyPI)
- `version` (0.1.0 → 0.1.1 → 0.2.0 → 1.0.0)
- `author` and `author_email`
- `url` (GitHub URL)

### pyproject.toml - Update These:
- Same as setup.py
- `dependencies` (if adding new packages)

### __init__.py - Update These:
- `__version__`
- `__author__`
- `__email__`

## 🔐 Security Checklist

- [ ] No hardcoded API keys
- [ ] No database passwords in code
- [ ] Use environment variables
- [ ] Add `.env` to `.gitignore`
- [ ] Don't commit `venv/` or `__pycache__/`

## 📊 Version Numbering

| Version | When to Use |
|---------|-------------|
| 0.1.0   | First release |
| 0.1.1   | Bug fix |
| 0.2.0   | New feature (backwards compatible) |
| 1.0.0   | Production ready |
| 2.0.0   | Breaking changes |

## 🌐 Important URLs

- **PyPI**: https://pypi.org
- **TestPyPI**: https://test.pypi.org
- **Package Guide**: https://packaging.python.org
- **Gemini API**: https://makersuite.google.com

## 🎯 Pre-Launch Checklist

1. Files & Structure
   - [ ] All module files in place
   - [ ] All config files created
   - [ ] Tests directory exists

2. Customization
   - [ ] Updated author info
   - [ ] Updated URLs
   - [ ] Updated README

3. Security
   - [ ] Removed hardcoded credentials
   - [ ] Added `.gitignore`
   - [ ] Environment variables configured

4. Testing
   - [ ] Local install works (`pip install -e .`)
   - [ ] Can import package
   - [ ] CLI command works
   - [ ] Tests pass

5. Build
   - [ ] Package builds without errors
   - [ ] `twine check` passes
   - [ ] Tested on TestPyPI

6. Publishing
   - [ ] PyPI account created
   - [ ] API token generated
   - [ ] Ready to publish!

## 💡 Common Issues & Solutions

### Issue: Import Error
```bash
# Solution: Install in development mode
pip install -e .
```

### Issue: Module not found
```bash
# Solution: Check __init__.py imports
# Make sure all functions are in __all__
```

### Issue: Build fails
```bash
# Solution: Clean and rebuild
rm -rf build dist *.egg-info
python -m build
```

### Issue: Upload fails
```bash
# Solution: Check credentials
# Use __token__ as username
# Use token as password
```

## 📞 Need Help?

- Check `BUILD_AND_PUBLISH_GUIDE.md` for detailed steps
- Review module files for implementation
- Test locally before publishing
- Use TestPyPI first!

## 🎉 Success Indicators

✅ Package builds without errors
✅ Tests pass
✅ Can install from TestPyPI
✅ CLI command works
✅ Can import in Python
✅ Listed on PyPI
✅ Others can `pip install` it

Ready to publish? Go for it! 🚀
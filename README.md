# Automated testing practice

A learning project for getting familiar with automated testing.

## Tech stack

- Python
- [Playwright](https://playwright.dev/python/)

## Testing target

[Sauce Demo](https://www.saucedemo.com/) — a public demo store used for practice automation.

## Setup

```bash
python -m venv .venv
source .venv/bin/activate
pip install playwright pytest pytest-playwright
playwright install
```

## Running tests

```bash
pytest
```

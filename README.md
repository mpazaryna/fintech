# Fintech Monorepo

**Status: Archived / View Only**

A consolidated monorepo of fintech-related Python projects, originally developed as a collaboration between Matthew Pazaryna and Mark Reed. This repository is now archived for reference purposes.

## Repository Structure

| Package | Description | Tech Stack |
|---------|-------------|------------|
| `finance_kit/` | Financial calculations and analysis tools | Python, NumPy, Pandas, numpy-financial |
| `risk_kit/` | Risk analysis and calculations | Python, NumPy |
| `risk_calculator/` | CLI tool for risk calculations (wraps risk_kit) | Python, Click |
| `trading_kit/` | Trading analysis and visualization | Python, NumPy, Pandas, Matplotlib |
| `trading_kit_fastapi/` | FastAPI wrapper for trading_kit | Python, FastAPI, Uvicorn |
| `fintech_suite/` | Documentation site | Docusaurus (JavaScript) |

## Original Repositories

This monorepo was consolidated on January 6, 2025 from the following repositories:

- https://github.com/mpazaryna/trading_kit
- https://github.com/mpazaryna/trading_kit_fastapi
- https://github.com/mpazaryna/finance_kit
- https://github.com/mpazaryna/risk_kit
- https://github.com/mpazaryna/fintech_suite
- https://github.com/mpazaryna/risk_calculator

## Tech Stack

- **Python**: 3.10+
- **Package Manager**: Poetry
- **Testing**: pytest
- **Linting**: flake8, mypy, black
- **Pre-commit hooks**: pre-commit

## License

MIT License - See individual package LICENSE files for details.

## Authors

- Matthew Pazaryna
- Mark Reed

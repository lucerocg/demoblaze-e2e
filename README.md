# Demoblaze E2E Test Automation

![Playwright Tests](https://github.com/lucerocg/demoblaze-e2e/actions/workflows/playwright.yml/badge.svg)

End-to-end test automation for the [Demoblaze](https://www.demoblaze.com/) demo e-commerce site, built with **Playwright + TypeScript** and running on **GitHub Actions (CI)**.

## 🧪 What is tested
- User sign up and login (valid and invalid credentials)
- Product browsing by category
- Add to cart and remove from cart
- Checkout and order placement

## 🛠️ Tech stack
- **Playwright** – E2E testing framework
- **TypeScript**
- **Page Object Model** – reusable, maintainable test code
- **GitHub Actions** – tests run automatically on every push and pull request
- **Playwright HTML Report** – execution results with screenshots and traces

## 📁 Project structure
```
.github/workflows/   # CI pipeline (GitHub Actions)
src/                 # Page objects and helpers
tests/               # Test specs
playwright.config.ts # Playwright configuration
```

## ▶️ How to run
```bash
# Install dependencies
npm ci
npx playwright install --with-deps

# Run all tests
npx playwright test

# Run tests with the browser visible
npx playwright test --headed

# Open the HTML report
npx playwright show-report
```

## 👩‍💻 Author
**Lucero Contreras Guerrero** – Senior QA | AI & LLM Testing | Playwright · API · SQL
[LinkedIn](https://www.linkedin.com/in/lucerocontreras15/)

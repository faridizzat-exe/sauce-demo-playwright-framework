# Sauce Demo — Playwright Test Automation Framework

An end-to-end test automation framework built with Playwright and TypeScript,
targeting the [Sauce Demo](https://sauce-demo.myshopify.com) Shopify storefront.

This project is being built incrementally as a learning exercise covering the full
STLC — from test planning and design through automation, CI/CD, and reporting.

## Tech Stack

| Purpose | Tool |
|---|---|
| Test runner | Playwright Test |
| Language | TypeScript |
| Runtime | Node.js (LTS) |
| CI/CD | GitHub Actions |
| Config | dotenv |

## Project Structure

```
src/
  pages/        Page Objects — locators and actions
  components/   Shared UI components (header, cart)
  fixtures/     Custom Playwright fixtures
  api/          API clients
  data/         Test data builders
  utils/        Helpers
tests/
  ui/           UI test specs
  api/          API test specs
  smoke/        Critical-path smoke tests
docs/           Test plan, test cases, ADRs
```

## Setup

Requires Node.js v20 or later.

```bash
# 1. Clone and install dependencies
npm install

# 2. Install Playwright browsers
npx playwright install

# 3. Create your environment file
cp .env.example .env
```

Then fill in the values in `.env`.

## Running Tests

```bash
npm test              # Run all tests
npm run test:headed   # Run with a visible browser
npm run test:ui       # Open Playwright UI mode (best for debugging)
npm run test:smoke    # Run smoke tests only
npm run report        # Open the last HTML report
```

## Status

🚧 In active development. See `/docs` for the test plan and test cases.
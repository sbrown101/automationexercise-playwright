# automationexercise-playwright

End-to-end test suite using Playwright and TypeScript, targeting https://automationexercise.com.

## Purpose

This repository contains automated UI tests to validate key user journeys on the Automation Exercise demo site. It is intended as a standalone test automation project with no application code.

## Stack

- Playwright Test
- TypeScript
- Node.js

## Prerequisites

- Node.js 18+
- npm

## Installation

```bash
npm install
npx playwright install
```

## Running the tests

Run all tests:
```bash
npm test
```

Run in headed mode:
```bash
npm run test:headed
```

Run with Playwright UI mode:
```bash
npm run test:ui
```

Generate and view the HTML report:
```bash
npm run report
```
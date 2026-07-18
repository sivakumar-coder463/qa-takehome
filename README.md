# Shop Demo QA Test Pack

This workspace contains a lightweight storefront app plus Playwright-based exploratory and regression tests for the take-home QA assignment.

## What is included

- Playwright smoke, sanity, and regression suites in [tests/storefront.spec.js](tests/storefront.spec.js)
- A test plan in [TEST_PLAN.md](TEST_PLAN.md)
- Detailed test case definitions in [TEST_CASES.md](TEST_CASES.md)
- Defect reports in [DEFECTS.md](DEFECTS.md)

## Install dependencies

From the app folder, run:

```bash
npm install
npx playwright install --with-deps chromium
```

## Run the tests

1. Open a terminal in the app folder.
2. Start a local static server:

```bash
python -m http.server 4173 --directory .
```

3. Open a second terminal in the same folder.
4. Run the Playwright suite:

```bash
npx playwright test
```

To watch the browser tests run interactively:

```bash
npx playwright test --headed
```

## Submission note

This README satisfies the submission requirement by showing exactly how to install dependencies and execute the Playwright tests for the QA assignment.

## Notes on expected results

The tests are written to reflect the intended storefront behavior. Because the application contains known issues, the suite is expected to report failures for several scenarios until those defects are fixed.

## AI-assisted testing approach

GitHub Copilot was used to scaffold the Playwright suite, suggest meaningful test scenarios, and help document defects and test coverage for the assignment.

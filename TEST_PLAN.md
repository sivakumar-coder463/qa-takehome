# Test Plan

## Objective

Validate that the storefront supports core shopping flows: browsing products, adding items to the cart, adjusting quantity, applying discounts, and completing checkout without breaking expected business rules.

## Scope

### In scope
- Product catalog rendering
- Cart state updates and badge behavior
- Discount application and summary calculations
- Checkout validation and confirmation flow
- Prevention of invalid cart actions such as adding out-of-stock items

### Out of scope
- Backend persistence or payment processing
- Cross-browser compatibility beyond the Playwright Chromium run

## Test Strategy

### Smoke tests
Verify the core page loads and the primary UI is present.

### Sanity tests
Verify the most important business flows work for an happy-path shopper.

### Regression tests
Verify previously identified defect scenarios remain fixed or are blocked by the intended behavior.

## Test Environment
- Local static web server
- Playwright with Chromium
- Windows environment

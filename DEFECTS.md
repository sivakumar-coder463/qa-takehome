# Defect Report

## Defect 1: Out-of-stock products can still be added to the cart
- Severity: High
- Steps to reproduce:
  1. Open the storefront.
  2. Click Add to cart on the product labeled USB-C Cable.
- Expected result:
  - The product should not be added because stock is zero.
- Actual result:
  - The item is added to the cart and the badge increments.
- Evidence:
  - Automated regression test failed because the cart badge remained at zero, which is the intended behavior.

## Defect 2: Cart totals and discount calculations are incorrect for the intended checkout rules
- Severity: Medium
- Steps to reproduce:
  1. Add a product to the cart.
  2. Apply the discount code SAVE10.
- Expected result:
  - The summary should calculate a 10% discount from the subtotal and then apply tax and shipping correctly.
- Actual result:
  - The calculation logic does not match the expected totals for the specified business rules.
- Evidence:
  - The Playwright sanity test identified a mismatch in the rendered summary.

## Defect 3: Checkout validation is too weak for email entry
- Severity: Medium
- Steps to reproduce:
  1. Open checkout.
  2. Enter an invalid email address such as abc123.
  3. Click Place order.
- Expected result:
  - The application should show a validation error and prevent confirmation.
- Actual result:
  - The current validation only checks whether the string contains an @ symbol, so invalid patterns can pass.

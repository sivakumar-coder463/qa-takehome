# Test Cases

## Smoke Test Suite
1. Load the storefront and verify the catalog appears with five products.
2. Verify the cart badge starts at zero.
3. Open the cart view and verify the empty-cart state is shown before any item is added.

## Sanity Test Suite
1. Add an in-stock product to the cart and verify the badge updates.
2. Open the cart and verify the added product appears with the correct quantity.
3. Apply a valid discount code and verify the cart summary shows the correct subtotal, discount, tax, shipping, and total.

## Regression Test Suite
1. Attempt to add an out-of-stock product and verify it does not appear in the cart.
2. Decrement a quantity from one to zero/one and verify the quantity does not become invalid.
3. Ensure checkout validation blocks invalid email addresses before order confirmation.

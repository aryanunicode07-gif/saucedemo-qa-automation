# Test Scenarios — SauceDemo E-Commerce Application

## Module 1: Login & Authentication
- **TS_01:** Verify login with valid credentials (`standard_user`).
- **TS_02:** Verify login error message for a locked-out user (`locked_out_user`).
- **TS_03:** Verify login error message with invalid username or invalid password.
- **TS_04:** Verify validation messages when username and/or password fields are left empty.
- **TS_05:** Verify behavior with `problem_user` (broken product images / UI anomalies).

## Module 2: Products & Sorting
- **TS_06:** Verify all 6 products are displayed with correct title, description, image, and price on the Inventory page.
- **TS_07:** Verify product sorting by **Name (A to Z)** and **Name (Z to A)**.
- **TS_08:** Verify product sorting by **Price (low to high)** and **Price (high to low)**.
- **TS_09:** Verify clicking a product title or image opens its dedicated Product Details page.

## Module 3: Shopping Cart
- **TS_10:** Verify adding a single product and multiple products updates the cart badge count accurately.
- **TS_11:** Verify removing a product from the Inventory page or Cart page updates the cart badge and item list.
- **TS_12:** Verify cart items persist when navigating back to the Products page (`Continue Shopping`).

## Module 4: Checkout Workflow
- **TS_13:** Verify mandatory field validation (First Name, Last Name, Postal Code) on the Checkout Information page.
- **TS_14:** Verify Item Total, Tax, and Final Total price calculations on the Checkout Overview page.
- **TS_15:** Verify successful order placement displays the `Thank you for your order!` confirmation screen.

## Module 5: Navigation & Logout
- **TS_16:** Verify logging out from the hamburger menu redirects to the Login page and prevents browser Back button access to inventory.
- **TS_17:** Verify `Reset App State` clears the cart and resets `Remove` buttons back to `Add to cart`.

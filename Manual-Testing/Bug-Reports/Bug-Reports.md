# Bug Reports — SauceDemo E-Commerce Application

**Application Under Test:** https://www.saucedemo.com  
**Tested By:** Aryan Patel  
**Browser / OS:** Google Chrome (Latest) / Windows 11  

---

## BUG_001: Duplicate/Broken Product Images Displayed for `problem_user`
- **Test Case ID:** TC_007
- **Module:** Products / Inventory
- **Severity:** High
- **Priority:** High
- **Status:** Open

### Steps to Reproduce
1. Open `https://www.saucedemo.com`.
2. Log in using `problem_user` / `secret_sauce`.
3. Observe the product images on the Inventory page.

### Expected Result
Each of the 6 products should display its own distinct, accurate product image.

### Actual Result
All 6 products render the exact same placeholder dog image (`sl-404.jpg`).

---

## BUG_002: Last Name Input Field Overwrites First Name on Checkout (`problem_user`)
- **Test Case ID:** TC_017
- **Module:** Checkout — Step One
- **Severity:** Critical
- **Priority:** High
- **Status:** Open

### Steps to Reproduce
1. Log in as `problem_user` and add any item to the cart.
2. Navigate to Cart and click **Checkout**.
3. Type `Aryan` in the **First Name** field.
4. Click the **Last Name** field and type `Patel`.
5. Click **Continue**.

### Expected Result
Last Name should populate independently and allow the user to proceed to Checkout Overview.

### Actual Result
Every keystroke typed in Last Name overwrites the First Name field, leaving Last Name empty and triggering `Error: Last Name is required`. Checkout cannot be completed.

---

## BUG_003: Product Sorting Dropdown Fails to Reorder Products (`problem_user`)
- **Test Case ID:** TC_009 / TC_010
- **Module:** Products / Sorting
- **Severity:** Medium
- **Priority:** Medium
- **Status:** Open

### Steps to Reproduce
1. Log in as `problem_user`.
2. Click the sort dropdown in the top-right corner of `/inventory.html`.
3. Select **Name (Z to A)** or **Price (low to high)**.

### Expected Result
Products should dynamically sort according to the selected filter option.

### Actual Result
The dropdown label updates visually, but the product list order does not change at all.

---

## BUG_004: "Remove" Button Fails to Remove Items from Inventory Page (`problem_user`)
- **Test Case ID:** TC_015
- **Module:** Shopping Cart / Inventory
- **Severity:** High
- **Priority:** High
- **Status:** Open

### Steps to Reproduce
1. Log in as `problem_user`.
2. Click **Add to cart** on *Sauce Labs Backpack* (button changes to **Remove** and cart badge becomes `1`).
3. Click the **Remove** button directly on the Inventory page.

### Expected Result
The item should be removed from the cart, the button should revert to **Add to cart**, and the cart badge should clear.

### Actual Result
Clicking **Remove** on the Inventory page does nothing; the item remains stuck in the cart.

---

## BUG_005: Product Title Link Navigates to Wrong Product Details (`problem_user`)
- **Test Case ID:** TC_012
- **Module:** Products / Navigation
- **Severity:** High
- **Priority:** Medium
- **Status:** Open

### Steps to Reproduce
1. Log in as `problem_user`.
2. Click on the product title **Sauce Labs Backpack** (`item_4_title_link`).

### Expected Result
Application should open the Product Details page for *Sauce Labs Backpack* (`id=4`).

### Actual Result
Application navigates to a mismatched item (`id=5` / *Sauce Labs Fleece Jacket*) with incorrect details.

---

## BUG_006: Severe Page Load & Action Latency (~5 Seconds Delay) for `performance_glitch_user`
- **Test Case ID:** TC_001
- **Module:** Performance / Inventory
- **Severity:** Medium
- **Priority:** Medium
- **Status:** Open

### Steps to Reproduce
1. Open `https://www.saucedemo.com`.
2. Log in using `performance_glitch_user` / `secret_sauce`.
3. Measure time taken to load `/inventory.html` and return from Product Details via **Back to products**.

### Expected Result
Pages should load within standard acceptable web latency (< 1.5 seconds).

### Actual Result
Login and navigation back to the Inventory page consistently freeze for ~5 seconds before rendering.

---

## BUG_007: Misaligned Cart Icon & Price Formatting Anomalies for `visual_user`
- **Test Case ID:** TC_008
- **Module:** UI / Visual Layout
- **Severity:** Low
- **Priority:** Medium
- **Status:** Open

### Steps to Reproduce
1. Open `https://www.saucedemo.com`.
2. Log in using `visual_user` / `secret_sauce`.
3. Inspect the top navigation header, product cards, and checkout button alignment.

### Expected Result
Header icons, product images, and CTA buttons should follow consistent grid alignment.

### Actual Result
The shopping cart icon is misaligned in the header, product card layout shifts, and UI spacing breaks across elements.

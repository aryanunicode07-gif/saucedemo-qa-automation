# Test Summary Report — SauceDemo E-Commerce Application

**Project Name:** SauceDemo QA Testing Project  
**Application Under Test:** https://www.saucedemo.com  
**Prepared By:** Aryan Patel  
**Testing Scope:** Manual Functional, Negative, UI/UX, and Defect Verification  

---

## 1. Executive Summary
Manual testing was conducted across key modules of the SauceDemo e-commerce web application, including **Login & Authentication**, **Products & Sorting**, **Shopping Cart**, **Checkout Workflow**, and **Navigation / Logout**. Core happy-path workflows for `standard_user` worked as expected, while targeted defects were identified and logged under `problem_user`, `performance_glitch_user`, and `visual_user` test accounts.

---

## 2. Test Execution Overview

| Metric | Count |
| :--- | :---: |
| **Total Test Cases Executed** | 20 |
| **Passed** | 19 |
| **Failed** | 1 |
| **Blocked** | 0 |
| **Pass Rate (`standard_user` flow)** | 95% |
| **Defects Logged** | 7 (`BUG_001` to `BUG_007`) |

---

## 3. Module-Wise Summary
- **Login & Authentication:** Valid login (`standard_user`), invalid credentials, locked-out user (`locked_out_user`), and empty field validations behaved as expected.
- **Products & Sorting:** Product catalog rendering and sorting (`Name Z-A`, `Price Low-High`, `Price High-Low`) worked properly for `standard_user`; sorting, image rendering, and product detail navigation issues were observed for `problem_user`.
- **Shopping Cart:** Adding/removing items, cart badge updates, and `Continue Shopping` state retention worked for `standard_user`.
- **Checkout Workflow:** Mandatory field validation, 8% tax & total calculations, and order confirmation (`Thank you for your order!`) passed for `standard_user`; form field overwrite issue occurred for `problem_user`.
- **Navigation & Logout:** Session logout redirected to the login screen properly.

---

## 4. Defect Summary & Risk Assessment
- **Critical / High Defects:** Checkout field overwrite (`BUG_002`), duplicate/broken product images (`BUG_001`), cart item removal failure (`BUG_004`), and wrong product navigation (`BUG_005`) under `problem_user`.
- **Medium / Low Defects:** Sorting non-responsiveness (`BUG_003`), ~5s latency (`BUG_006`), and layout/alignment shifts (`BUG_007`).

---

## 5. Release & Next Steps Recommendation
- **Manual Testing Status:** Completed and documented in `Manual-Testing/`.
- **Next Phase:** Build automated end-to-end tests using **Playwright + JavaScript (Page Object Model)** in `Automation/`, add API verification in `API-Testing/`, and publish execution artifacts in `Reports/`.

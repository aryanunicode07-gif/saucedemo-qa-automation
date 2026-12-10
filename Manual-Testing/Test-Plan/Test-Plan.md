# Test Plan — SauceDemo E-Commerce Application

## 1. Objective
Validate the end-to-end functionality, usability, UI behavior, and error handling of the SauceDemo web application (`https://www.saucedemo.com`) using both Manual Testing and Playwright Automation.

## 2. Scope of Testing
### In Scope
- User Authentication (valid login, locked-out user, invalid credentials, empty fields)
- Product Catalog & Sorting (Name A–Z, Z–A, Price Low–High, High–Low)
- Product Details Page navigation
- Shopping Cart functionality (add item, remove item, cart badge count)
- Checkout Workflow (user info form validation, order overview, price/tax calculation, order completion)
- Session & Logout functionality

### Out of Scope
- Real payment gateway processing (application uses mock checkout)
- Backend database direct access

## 3. Test Environment
- **Application URL:** https://www.saucedemo.com
- **Test User Accounts:** `standard_user`, `locked_out_user`, `problem_user`, `performance_glitch_user`
- **Browsers:** Google Chrome, Mozilla Firefox, Microsoft Edge
- **Automation Stack:** Playwright with JavaScript (Page Object Model)

## 4. Testing Types
- Smoke Testing
- Functional Testing
- Negative & Boundary Testing
- UI/UX & Cross-Browser Testing
- Regression Testing

## 5. Entry & Exit Criteria
- **Entry Criteria:** Application URL is accessible; test accounts and test scenarios are ready.
- **Exit Criteria:** All planned test cases executed; critical/high defects logged with evidence; Test Summary Report completed.

## 6. Deliverables
- Test Plan (`Test-Plan.md`)
- Test Scenarios (`Test-Scenarios.md`)
- Detailed Test Cases (`Test-Cases.csv` / `.xlsx`)
- Bug Reports (`Bug-Reports.md`)
- Test Summary Report (`Test-Summary.md`)
- Playwright Automation Suite & Execution Reports

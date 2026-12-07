# SauceDemo – Manual Test Case Catalogue

> **Purpose:** A readable Markdown representation of the manual test cases maintained in Zephyr.  
> **Source of truth:** Zephyr test cases and the accompanying Excel export.  
> **Application under test:** https://www.saucedemo.com/  
> **Testing type:** Manual functional testing

This document provides a concise view of each test case: identifier, objective, priority, preconditions, test data where relevant, and the main test script with expected outcomes. Detailed execution results should be recorded in Zephyr and reflected in the final test report.

## Test case index

| ID | Test case | Area | Priority |
|---|---|---|---|
| SCRUM-T1 | Login with valid credentials | Login | High |
| SCRUM-T4 | Login with wrong username but correct password | Login | High |
| SCRUM-T5 | Successful logout | Logout | High |
| SCRUM-T7 | Login with correct username but wrong password | Login | High |
| SCRUM-T8 | Login with empty credentials | Login | High |
| SCRUM-T9 | Product page UX/UI | Products and Inventory | High |
| SCRUM-T10 | Product descriptions, images and prices | Products and Inventory | High |
| SCRUM-T11 | Product details page | Products and Inventory | Normal |
| SCRUM-T12 | Sort products by price (low to high) | Products and Inventory | High |
| SCRUM-T13 | Sort products by price (high to low) | Products and Inventory | High |
| SCRUM-T14 | Sort products by name (A to Z) | Products and Inventory | Normal |
| SCRUM-T15 | Sort products by name (Z to A) | Products and Inventory | Normal |
| SCRUM-T16 | Add a product to the cart | Shopping Cart | High |
| SCRUM-T17 | Remove a product from the inventory page | Shopping Cart | High |
| SCRUM-T18 | Remove a product from the cart page | Shopping Cart | High |
| SCRUM-T19 | Add multiple products to the cart | Shopping Cart | High |
| SCRUM-T20 | Continue shopping | Shopping Cart | Normal |
| SCRUM-T21 | Checkout button navigation | Shopping Cart | High |
| SCRUM-T22 | Checkout information page | Checkout | High |
| SCRUM-T23 | Checkout with valid customer information | Checkout | High |
| SCRUM-T24 | Validation when first name is missing | Checkout | High |
| SCRUM-T25 | Checkout overview displays selected products | Checkout | High |
| SCRUM-T26 | Item subtotal calculation | Checkout | High |
| SCRUM-T27 | Successful order completion | Order Completion | High |
| SCRUM-T28 | Order completion page information | Order Completion | High |
| SCRUM-T29 | Return to products after order completion | Order Completion | Normal |

---

## 1. Login and Logout

### SCRUM-T1 – Login with valid credentials

- **Priority:** High
- **Objective:** Verify that a user can log in using valid SauceDemo credentials.
- **Preconditions:** SauceDemo login page is accessible.
- **Test data:** `standard_user` / `secret_sauce`

**Test script**

| Step | Action | Expected result |
|---:|---|---|
| 1 | Launch a browser. | A new browser tab/window is opened. |
| 2 | Navigate to `https://www.saucedemo.com/`. | The Swag Labs login page is displayed. |
| 3 | Verify the login page. | The Login button is visible. |
| 4 | Enter the valid username and password. | Both fields contain the entered credentials. |
| 5 | Click **Login**. | The Products/Inventory page is displayed. |

### SCRUM-T4 – Login with wrong username but correct password

- **Priority:** High
- **Objective:** Verify that login is rejected when the username is invalid.
- **Preconditions:** SauceDemo login page is accessible.
- **Test data:** Invalid username (e.g. `invalid_user`) / `secret_sauce`

**Test script**

| Step | Action | Expected result |
|---:|---|---|
| 1 | Launch a browser and open SauceDemo. | The login page is displayed. |
| 2 | Verify the login page. | The Login button is visible. |
| 3 | Enter an invalid username and the valid demo password. | The fields contain the entered values. |
| 4 | Click **Login**. | Login is rejected and an appropriate invalid-credentials message is displayed. |

### SCRUM-T5 – Successful logout

- **Priority:** High
- **Objective:** Verify that a logged-in user can log out successfully.
- **Preconditions:** User is logged in.
- **Test data:** Valid demo user.

**Test script**

| Step | Action | Expected result |
|---:|---|---|
| 1 | Open the hamburger navigation menu. | The navigation menu is displayed. |
| 2 | Click **Logout**. | The logout action is performed. |
| 3 | Verify the destination page. | The user is redirected to the login page. |
| 4 | Verify the login page elements. | Username, Password and Login controls are displayed. |
| 5 | Use the browser Back button. | Protected pages remain inaccessible while the user is logged out. |

### SCRUM-T7 – Login with correct username but wrong password

- **Priority:** High
- **Objective:** Verify that login is rejected when the password is invalid.
- **Preconditions:** SauceDemo login page is accessible.
- **Test data:** `problem_user` / invalid password (e.g. `secretsauce`)

**Test script**

| Step | Action | Expected result |
|---:|---|---|
| 1 | Launch a browser and open SauceDemo. | The login page is displayed. |
| 2 | Verify the login page. | The Login button is visible. |
| 3 | Enter a valid username and an incorrect password. | The fields contain the entered values. |
| 4 | Click **Login**. | Login is rejected and an appropriate invalid-credentials message is displayed. |

### SCRUM-T8 – Login with empty credentials

- **Priority:** High
- **Objective:** Verify that login cannot proceed when both credential fields are empty.
- **Preconditions:** SauceDemo login page is accessible.
- **Test data:** Username blank; password blank.

**Test script**

| Step | Action | Expected result |
|---:|---|---|
| 1 | Launch a browser and open SauceDemo. | The login page is displayed. |
| 2 | Verify the login page. | The Login button is visible. |
| 3 | Leave both credential fields empty and click **Login**. | Login is prevented and a username-required validation message is displayed. |

---

## 2. Products and Inventory

### SCRUM-T9 – Product page UX/UI

- **Priority:** High
- **Objective:** Verify inventory page visibility and layout compatibility on desktop and mobile screen sizes.
- **Preconditions:** User is logged in.

**Test script**

| Step | Action | Expected result |
|---:|---|---|
| 1 | Review the product page at a desktop viewport. | Inventory content and controls are laid out correctly. |
| 2 | Review the product page at a mobile viewport. | Inventory content remains usable and appropriately laid out. |

### SCRUM-T10 – Product descriptions, images and prices

- **Priority:** High
- **Objective:** Verify that product names, descriptions, images and prices are displayed.
- **Preconditions:** User is logged in and the Inventory page is displayed.

**Test script**

| Step | Action | Expected result |
|---:|---|---|
| 1 | Review product names and descriptions. | Product names and descriptions are visible. |
| 2 | Review product images. | Product images are displayed. |
| 3 | Review product prices. | Each product price is displayed correctly beside its purchase control. |

### SCRUM-T11 – Product details page

- **Priority:** Normal
- **Objective:** Verify that selecting a product opens its details page.
- **Preconditions:** User is logged in and the Inventory page is displayed.
- **Test data:** Any available product, e.g. Sauce Labs Backpack.

**Test script**

| Step | Action | Expected result |
|---:|---|---|
| 1 | Click a product name. | The details page for the selected product opens. |
| 2 | Review the product information and controls. | Product name, description, price, image, Add to Cart and Back to Products controls are displayed. |

### SCRUM-T12 – Sort products by price (low to high)

- **Priority:** High
- **Objective:** Verify ascending price sorting.
- **Preconditions:** User is logged in and the Inventory page is displayed.

**Test script**

| Step | Action | Expected result |
|---:|---|---|
| 1 | Verify the product sort dropdown. | The sort dropdown is visible. |
| 2 | Open the dropdown. | The Price (Low to High) option is available. |
| 3 | Select **Price (Low to High)**. | Products are ordered from the lowest to the highest price. |

### SCRUM-T13 – Sort products by price (high to low)

- **Priority:** High
- **Objective:** Verify descending price sorting.
- **Preconditions:** User is logged in and the Inventory page is displayed.

**Test script**

| Step | Action | Expected result |
|---:|---|---|
| 1 | Verify the product sort dropdown. | The sort dropdown is visible. |
| 2 | Open the dropdown. | The Price (High to Low) option is available. |
| 3 | Select **Price (High to Low)**. | Products are ordered from the highest to the lowest price. |

### SCRUM-T14 – Sort products by name (A to Z)

- **Priority:** Normal
- **Objective:** Verify ascending alphabetical product sorting.
- **Preconditions:** User is logged in and the Inventory page is displayed.

**Test script**

| Step | Action | Expected result |
|---:|---|---|
| 1 | Verify the product sort dropdown. | The sort dropdown is visible. |
| 2 | Open the dropdown. | The Name (A to Z) option is available. |
| 3 | Select **Name (A to Z)**. | Products are displayed in ascending alphabetical order. |

### SCRUM-T15 – Sort products by name (Z to A)

- **Priority:** Normal
- **Objective:** Verify descending alphabetical product sorting.
- **Preconditions:** User is logged in and the Inventory page is displayed.

**Test script**

| Step | Action | Expected result |
|---:|---|---|
| 1 | Verify the product sort dropdown. | The sort dropdown is visible. |
| 2 | Open the dropdown. | The Name (Z to A) option is available. |
| 3 | Select **Name (Z to A)**. | Products are displayed in descending alphabetical order. |

---

## 3. Shopping Cart

### SCRUM-T16 – Add a product to the cart

- **Priority:** High
- **Objective:** Verify that a product can be added to the cart from the Inventory page.
- **Preconditions:** User is logged in and the Inventory page is displayed.
- **Test data:** Any available product, e.g. Sauce Labs Backpack.

**Test script**

| Step | Action | Expected result |
|---:|---|---|
| 1 | Locate a product. | Product information and Add to Cart control are visible. |
| 2 | Click **Add to Cart**. | The control changes to Remove. |
| 3 | Observe the cart badge. | The badge displays `1`. |
| 4 | Open the cart. | The Shopping Cart page opens. |
| 5 | Verify the added product. | The selected product and its details are displayed. |

### SCRUM-T17 – Remove a product from the inventory page

- **Priority:** High
- **Objective:** Verify that a product can be removed from the cart from the Inventory page.
- **Preconditions:** User is logged in, Inventory page is displayed, and a product has been added to the cart.
- **Test data:** A selected product, e.g. Sauce Labs Backpack.

**Test script**

| Step | Action | Expected result |
|---:|---|---|
| 1 | Locate the product previously added to the cart. | Its Remove control is displayed. |
| 2 | Click **Remove**. | The product is removed from the cart. |
| 3 | Observe the cart badge. | The badge is removed or updated to reflect the remaining cart contents. |

### SCRUM-T18 – Remove a product from the cart page

- **Priority:** High
- **Objective:** Verify that a product can be removed from the Shopping Cart page.
- **Preconditions:** User is logged in and a product has been added to the cart.
- **Test data:** A selected product, e.g. Sauce Labs Backpack.

**Test script**

| Step | Action | Expected result |
|---:|---|---|
| 1 | Open the Shopping Cart page. | The cart page opens successfully. |
| 2 | Locate the selected product. | The product is displayed in the cart. |
| 3 | Click **Remove**. | The product is removed from the cart. |
| 4 | Verify the cart contents. | The removed product is no longer displayed. |

### SCRUM-T19 – Add multiple products to the cart

- **Priority:** High
- **Objective:** Verify that multiple products can be added to the shopping cart.
- **Preconditions:** User is logged in and the Inventory page is displayed.
- **Test data:** Sauce Labs Backpack and Sauce Labs Bike Light, or other available products.

**Test script**

| Step | Action | Expected result |
|---:|---|---|
| 1 | Add the first product to the cart. | The first product is added successfully. |
| 2 | Add the second product to the cart. | The second product is added successfully. |
| 3 | Observe the cart badge. | The badge displays `2`. |
| 4 | Open the Shopping Cart page. | The cart page opens successfully. |
| 5 | Verify the cart contents. | Both selected products are displayed. |

### SCRUM-T20 – Continue shopping

- **Priority:** Normal
- **Objective:** Verify that Continue Shopping returns the user to the Inventory page.
- **Preconditions:** User is logged in and at least one product is in the cart.

**Test script**

| Step | Action | Expected result |
|---:|---|---|
| 1 | Open the Shopping Cart page. | The cart page opens successfully. |
| 2 | Click **Continue Shopping**. | The user is redirected to the Inventory page. |

### SCRUM-T21 – Checkout button navigation

- **Priority:** High
- **Objective:** Verify that the Checkout button opens the Checkout Information page.
- **Preconditions:** User is logged in and at least one product is in the cart.

**Test script**

| Step | Action | Expected result |
|---:|---|---|
| 1 | Open the Shopping Cart page. | The cart page opens successfully. |
| 2 | Click **Checkout**. | The Checkout Information page opens. |
| 3 | Review the checkout form. | First Name, Last Name, Postal Code and Continue controls are displayed. |

---

## 4. Checkout

### SCRUM-T22 – Checkout information page

- **Priority:** High
- **Objective:** Verify navigation to the Checkout Information page and the availability of its fields and controls.
- **Preconditions:** User is logged in, at least one product is in the cart, and the user is on the Cart page.

**Test script**

| Step | Action | Expected result |
|---:|---|---|
| 1 | Click **Checkout**. | The checkout process is initiated. |
| 2 | Verify page navigation. | The Checkout Information page is displayed. |
| 3 | Verify the form fields. | First Name, Last Name and Postal Code fields are displayed. |
| 4 | Verify the action buttons. | Continue and Cancel buttons are displayed and enabled. |

### SCRUM-T23 – Checkout with valid customer information

- **Priority:** High
- **Objective:** Verify that valid customer information allows the user to proceed to Checkout Overview.
- **Preconditions:** User is logged in, a product is in the cart, and the Checkout Information page is displayed.
- **Test data:** First name `Nesma`; last name `Shabaan`; postal code `10001`.

**Test script**

| Step | Action | Expected result |
|---:|---|---|
| 1 | Enter a first name. | The value is accepted. |
| 2 | Enter a last name. | The value is accepted. |
| 3 | Enter a postal code. | The value is accepted. |
| 4 | Click **Continue**. | The system validates the entered information. |
| 5 | Verify page navigation. | The Checkout Overview page is displayed. |

### SCRUM-T24 – Validation when first name is missing

- **Priority:** High
- **Objective:** Verify that checkout cannot proceed when First Name is blank.
- **Preconditions:** User is logged in, a product is in the cart, and the Checkout Information page is displayed.
- **Test data:** First name blank; last name `Smith`; postal code `10001`.

**Test script**

| Step | Action | Expected result |
|---:|---|---|
| 1 | Leave First Name blank. | The field remains empty. |
| 2 | Enter a last name. | The value is accepted. |
| 3 | Enter a postal code. | The value is accepted. |
| 4 | Click **Continue**. | Checkout is prevented. |
| 5 | Verify the validation message. | A first-name-required message is displayed. |

### SCRUM-T25 – Checkout overview displays selected products

- **Priority:** High
- **Objective:** Verify that all selected products are correctly displayed on Checkout Overview.
- **Preconditions:** User is logged in, multiple products are in the cart, and the Checkout Overview page is displayed.

**Test script**

| Step | Action | Expected result |
|---:|---|---|
| 1 | Review the products on the overview page. | All products added to the cart are displayed. |
| 2 | Verify product names. | Names match the cart contents. |
| 3 | Verify product prices. | Prices match the cart values. |
| 4 | Verify product quantities. | The correct quantity is displayed for each product. |

### SCRUM-T26 – Item subtotal calculation

- **Priority:** High
- **Objective:** Verify that Item Total equals the sum of the selected product prices.
- **Preconditions:** User is logged in, multiple products are in the cart, and Checkout Overview is displayed.
- **Test data:** Example prices: `$29.99` and `$9.99`; expected subtotal: `$39.98`.

**Test script**

| Step | Action | Expected result |
|---:|---|---|
| 1 | Identify the first product price. | The price is displayed correctly. |
| 2 | Identify the second product price. | The price is displayed correctly. |
| 3 | Calculate the expected subtotal. | The expected subtotal is determined from the product prices. |
| 4 | Compare the displayed Item Total with the calculated subtotal. | The displayed Item Total matches the calculated subtotal. |

---

## 5. Order Completion

### SCRUM-T27 – Successful order completion

- **Priority:** High
- **Objective:** Verify that a customer can successfully complete an order.
- **Preconditions:** User is on Checkout Overview and product information, subtotal, tax and total are displayed.

**Test script**

| Step | Action | Expected result |
|---:|---|---|
| 1 | Click **Finish**. | Order submission begins. |
| 2 | Wait for the completion page. | The order completion page is displayed. |
| 3 | Verify the confirmation header. | “Thank you for your order!” is displayed. |
| 4 | Verify completion status. | The order is shown as successfully completed. |
| 5 | Check the exported/PDF order action, if available in the tested application version. | The expected order document is displayed or downloaded. |

### SCRUM-T28 – Order completion page information

- **Priority:** High
- **Objective:** Verify that the order completion page displays the expected confirmation information.
- **Preconditions:** An order has been completed successfully.

**Test script**

| Step | Action | Expected result |
|---:|---|---|
| 1 | Reach the order completion page after clicking Finish. | The completion page is displayed. |
| 2 | Verify the confirmation header. | “Thank you for your order!” is displayed. |
| 3 | Verify completion status. | The order is shown as successfully completed. |
| 4 | Check the exported/PDF order action, if available in the tested application version. | The expected order document is displayed or downloaded. |
| 5 | Verify the completion icon. | The completion icon is displayed. |
| 6 | Verify the confirmation/dispatch message. | The order information message is displayed. |
| 7 | Verify the Back Home button. | Back Home is displayed and enabled. |

### SCRUM-T29 – Return to products after order completion

- **Priority:** Normal
- **Objective:** Verify that the user can return to the Inventory page after completing an order.
- **Preconditions:** An order has been completed successfully.

**Test script**

| Step | Action | Expected result |
|---:|---|---|
| 1 | Reach the order completion page. | The completion page is displayed. |
| 2 | Verify the confirmation header and completion status. | The order confirmation is displayed. |
| 3 | Click **Back Home**. | Navigation is initiated. |
| 4 | Verify page navigation. | The user is redirected to the Inventory page. |
| 5 | Verify the inventory page contents. | The product catalogue is displayed. |

---

## Notes and review points

These notes preserve the intent of the Zephyr export while highlighting items to verify before treating the suite as final:

1. **Login terminology:** SauceDemo uses a username, not an email address. SCRUM-T1's objective should therefore say “valid username and password.”
2. **Invalid username data:** Use a deliberately invalid username such as `invalid_user`; do not use a personal name unless it is intentionally the test input.
3. **Error-message wording:** Confirm the exact message displayed by the current application and assert the observed wording in Zephyr.
4. **Responsive layout:** SCRUM-T9 includes mobile viewport coverage. Record the browser/device emulation used, and distinguish responsive layout checks from testing on a physical mobile device.
5. **PDF order action:** SCRUM-T27 and SCRUM-T28 include a “Generate PDF order” action. Verify that this control exists in the version of SauceDemo you are testing. If it is not present, do not report it as a defect without first confirming the intended application build; revise or remove that step if it is outside the actual application scope.
6. **Checkout validation:** The source export includes missing First Name coverage. Consider adding separate cases for missing Last Name and missing Postal Code if those are in your planned scope.
7. **Execution status:** This catalogue describes test design only. It does not imply that any test has passed or failed. Record actual outcomes in the Zephyr Test Cycle.

## Relationship to the Excel export

The accompanying Excel file contains the Zephyr-exported test case data. This Markdown catalogue is intended as a human-readable overview for GitHub; use the Excel export and Zephyr records for the full structured test-case fields and execution history.


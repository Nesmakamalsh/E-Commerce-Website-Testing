# SauceDemo – Manual Test Case Catalogue

> A readable Markdown representation of the manual test cases maintained in Zephyr.  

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

| Step | Action | Test Data | Expected result |
|---:|---|---|---|
| 1 | Launch a browser. | N/A | A new browser tab/window is opened. |
| 2 | Navigate to `https://www.saucedemo.com/`. | https://www.saucedemo.com/ | The Swag Labs login page is displayed. |
| 3 | Verify the login page. | N/A | The Login button is visible. |
| 4 | Enter the valid username and password. | Username: standard_user; Password: secret_sauce | Both fields contain the entered credentials. |
| 5 | Click **Login**. | N/A | The Products/Inventory page is displayed. |

### SCRUM-T4 – Login with wrong username but correct password

- **Priority:** High
- **Objective:** Verify that login is rejected when the username is invalid.
- **Preconditions:** SauceDemo login page is accessible.
- **Test data:** Invalid username (e.g. `invalid_user`) / `secret_sauce`

**Test script**

| Step | Action | Test Data | Expected result |
|---:|---|---|---|
| 1 | Launch a browser and open SauceDemo. | https://www.saucedemo.com/ | The login page is displayed. |
| 2 | Verify the login page. | N/A | The Login button is visible. |
| 3 | Enter an invalid username and the valid demo password. | Username: invalid_user; Password: secret_sauce | The fields contain the entered values. |
| 4 | Click **Login**. | N/A | Login is rejected and an appropriate invalid-credentials message is displayed. |

### SCRUM-T5 – Successful logout

- **Priority:** High
- **Objective:** Verify that a logged-in user can log out successfully.
- **Preconditions:** User is logged in.
- **Test data:** Valid demo user.

**Test script**

| Step | Action | Test Data | Expected result |
|---:|---|---|---|
| 1 | Open the hamburger navigation menu. | N/A | The navigation menu is displayed. |
| 2 | Click **Logout**. | N/A | The logout action is performed. |
| 3 | Verify the destination page. | N/A | The user is redirected to the login page. |
| 4 | Verify the login page elements. | N/A | Username, Password and Login controls are displayed. |
| 5 | Use the browser Back button. | N/A | Protected pages remain inaccessible while the user is logged out. |

### SCRUM-T7 – Login with correct username but wrong password

- **Priority:** High
- **Objective:** Verify that login is rejected when the password is invalid.
- **Preconditions:** SauceDemo login page is accessible.
- **Test data:** `problem_user` / invalid password (e.g. `secretsauce`)

**Test script**

| Step | Action | Test Data | Expected result |
|---:|---|---|---|
| 1 | Launch a browser and open SauceDemo. | https://www.saucedemo.com/ | The login page is displayed. |
| 2 | Verify the login page. | N/A | The Login button is visible. |
| 3 | Enter a valid username and an incorrect password. | Username: problem_user; Password: secretsauce | The fields contain the entered values. |
| 4 | Click **Login**. | N/A | Login is rejected and an appropriate invalid-credentials message is displayed. |

### SCRUM-T8 – Login with empty credentials

- **Priority:** High
- **Objective:** Verify that login cannot proceed when both credential fields are empty.
- **Preconditions:** SauceDemo login page is accessible.
- **Test data:** Username blank; password blank.

**Test script**

| Step | Action | Test Data | Expected result |
|---:|---|---|---|
| 1 | Launch a browser and open SauceDemo. | N/A | The login page is displayed. |
| 2 | Verify the login page. | https://www.saucedemo.com/ | The Login button is visible. |
| 3 | Leave both credential fields empty and click **Login**. | N/A | Login is prevented and a username-required validation message is displayed. |

---

## 2. Products and Inventory

### SCRUM-T9 – Product page UX/UI

- **Priority:** High
- **Objective:** Verify inventory page visibility and layout compatibility on desktop and mobile screen sizes.
- **Preconditions:** User is logged in.

**Test script**

| Step | Action | Test Data | Expected result |
|---:|---|---|---|
| 1 | Review the product page at a desktop viewport. | N/A (desktop viewport) | Inventory content and controls are laid out correctly. |
| 2 | Review the product page at a mobile viewport. | N/A (mobile viewport) | Inventory content remains usable and appropriately laid out. |

### SCRUM-T10 – Product descriptions, images and prices

- **Priority:** High
- **Objective:** Verify that product names, descriptions, images and prices are displayed.
- **Preconditions:** User is logged in and the Inventory page is displayed.

**Test script**

| Step | Action | Test Data | Expected result |
|---:|---|---|---|
| 1 | Review product names and descriptions. | N/A | Product names and descriptions are visible. |
| 2 | Review product images. | N/A | Product images are displayed. |
| 3 | Review product prices. | N/A | Each product price is displayed correctly beside its purchase control. |

### SCRUM-T11 – Product details page

- **Priority:** Normal
- **Objective:** Verify that selecting a product opens its details page.
- **Preconditions:** User is logged in and the Inventory page is displayed.
- **Test data:** Any available product, e.g. Sauce Labs Backpack.

**Test script**

| Step | Action | Test Data | Expected result |
|---:|---|---|---|
| 1 | Click a product name. | Any available product (e.g. Sauce Labs Backpack) | The details page for the selected product opens. |
| 2 | Review the product information and controls. | N/A | Product name, description, price, image, Add to Cart and Back to Products controls are displayed. |

### SCRUM-T12 – Sort products by price (low to high)

- **Priority:** High
- **Objective:** Verify ascending price sorting.
- **Preconditions:** User is logged in and the Inventory page is displayed.

**Test script**

| Step | Action | Test Data | Expected result |
|---:|---|---|---|
| 1 | Verify the product sort dropdown. | N/A | The sort dropdown is visible. |
| 2 | Open the dropdown. | N/A | The Price (Low to High) option is available. |
| 3 | Select **Price (Low to High)**. | Price (Low to High) | Products are ordered from the lowest to the highest price. |

### SCRUM-T13 – Sort products by price (high to low)

- **Priority:** High
- **Objective:** Verify descending price sorting.
- **Preconditions:** User is logged in and the Inventory page is displayed.

**Test script**

| Step | Action | Test Data | Expected result |
|---:|---|---|---|
| 1 | Verify the product sort dropdown. | N/A | The sort dropdown is visible. |
| 2 | Open the dropdown. | N/A | The Price (High to Low) option is available. |
| 3 | Select **Price (High to Low)**. | Price (High to Low) | Products are ordered from the highest to the lowest price. |

### SCRUM-T14 – Sort products by name (A to Z)

- **Priority:** Normal
- **Objective:** Verify ascending alphabetical product sorting.
- **Preconditions:** User is logged in and the Inventory page is displayed.

**Test script**

| Step | Action | Test Data | Expected result |
|---:|---|---|---|
| 1 | Verify the product sort dropdown. | N/A | The sort dropdown is visible. |
| 2 | Open the dropdown. | N/A | The Name (A to Z) option is available. |
| 3 | Select **Name (A to Z)**. | Name (A to Z) | Products are displayed in ascending alphabetical order. |

### SCRUM-T15 – Sort products by name (Z to A)

- **Priority:** Normal
- **Objective:** Verify descending alphabetical product sorting.
- **Preconditions:** User is logged in and the Inventory page is displayed.

**Test script**

| Step | Action | Test Data | Expected result |
|---:|---|---|---|
| 1 | Verify the product sort dropdown. | N/A | The sort dropdown is visible. |
| 2 | Open the dropdown. | N/A | The Name (Z to A) option is available. |
| 3 | Select **Name (Z to A)**. | Name (Z to A) | Products are displayed in descending alphabetical order. |

---

## 3. Shopping Cart

### SCRUM-T16 – Add a product to the cart

- **Priority:** High
- **Objective:** Verify that a product can be added to the cart from the Inventory page.
- **Preconditions:** User is logged in and the Inventory page is displayed.
- **Test data:** Any available product, e.g. Sauce Labs Backpack.

**Test script**

| Step | Action | Test Data | Expected result |
|---:|---|---|---|
| 1 | Locate a product. | Any available product (e.g. Sauce Labs Backpack) | Product information and Add to Cart control are visible. |
| 2 | Click **Add to Cart**. | Any available product (e.g. Sauce Labs Backpack) | The control changes to Remove. |
| 3 | Observe the cart badge. | N/A | The badge displays `1`. |
| 4 | Open the cart. | N/A | The Shopping Cart page opens. |
| 5 | Verify the added product. | Any available product (e.g. Sauce Labs Backpack) | The selected product and its details are displayed. |

### SCRUM-T17 – Remove a product from the inventory page

- **Priority:** High
- **Objective:** Verify that a product can be removed from the cart from the Inventory page.
- **Preconditions:** User is logged in, Inventory page is displayed, and a product has been added to the cart.
- **Test data:** A selected product, e.g. Sauce Labs Backpack.

**Test script**

| Step | Action | Test Data | Expected result |
|---:|---|---|---|
| 1 | Locate the product previously added to the cart. | Any available product (e.g. Sauce Labs Backpack) | Its Remove control is displayed. |
| 2 | Click **Remove**. | Any available product (e.g. Sauce Labs Backpack) | The product is removed from the cart. |
| 3 | Observe the cart badge. | N/A | The badge is removed or updated to reflect the remaining cart contents. |

### SCRUM-T18 – Remove a product from the cart page

- **Priority:** High
- **Objective:** Verify that a product can be removed from the Shopping Cart page.
- **Preconditions:** User is logged in and a product has been added to the cart.
- **Test data:** A selected product, e.g. Sauce Labs Backpack.

**Test script**

| Step | Action | Test Data | Expected result |
|---:|---|---|---|
| 1 | Open the Shopping Cart page. | N/A | The cart page opens successfully. |
| 2 | Locate the selected product. | Any available product (e.g. Sauce Labs Backpack) | The product is displayed in the cart. |
| 3 | Click **Remove**. | Any available product (e.g. Sauce Labs Backpack) | The product is removed from the cart. |
| 4 | Verify the cart contents. | Any available product (e.g. Sauce Labs Backpack) | The removed product is no longer displayed. |

### SCRUM-T19 – Add multiple products to the cart

- **Priority:** High
- **Objective:** Verify that multiple products can be added to the shopping cart.
- **Preconditions:** User is logged in and the Inventory page is displayed.
- **Test data:** Sauce Labs Backpack and Sauce Labs Bike Light, or other available products.

**Test script**

| Step | Action | Test Data | Expected result |
|---:|---|---|---|
| 1 | Add the first product to the cart. | Any available product (e.g. Sauce Labs Backpack) | The first product is added successfully. |
| 2 | Add the second product to the cart. | Any available product (e.g. Sauce Labs Bike Light) | The second product is added successfully. |
| 3 | Observe the cart badge. | N/A | The badge displays `2`. |
| 4 | Open the Shopping Cart page. | N/A | The cart page opens successfully. |
| 5 | Verify the cart contents. | e.g. Sauce Labs Backpack and Sauce Labs Bike Light | Both selected products are displayed. |

### SCRUM-T20 – Continue shopping

- **Priority:** Normal
- **Objective:** Verify that Continue Shopping returns the user to the Inventory page.
- **Preconditions:** User is logged in and at least one product is in the cart.

**Test script**

| Step | Action | Test Data | Expected result |
|---:|---|---|---|
| 1 | Open the Shopping Cart page. | N/A | The cart page opens successfully. |
| 2 | Click **Continue Shopping**. | N/A | The user is redirected to the Inventory page. |

### SCRUM-T21 – Checkout button navigation

- **Priority:** High
- **Objective:** Verify that the Checkout button opens the Checkout Information page.
- **Preconditions:** User is logged in and at least one product is in the cart.

**Test script**

| Step | Action | Test Data | Expected result |
|---:|---|---|---|
| 1 | Open the Shopping Cart page. | N/A | The cart page opens successfully. |
| 2 | Click **Checkout**. | N/A | The Checkout Information page opens. |
| 3 | Review the checkout form. | N/A | First Name, Last Name, Postal Code and Continue controls are displayed. |

---

## 4. Checkout

### SCRUM-T22 – Checkout information page

- **Priority:** High
- **Objective:** Verify navigation to the Checkout Information page and the availability of its fields and controls.
- **Preconditions:** User is logged in, at least one product is in the cart, and the user is on the Cart page.

**Test script**

| Step | Action | Test Data | Expected result |
|---:|---|---|---|
| 1 | Click **Checkout**. | N/A | The checkout process is initiated. |
| 2 | Verify page navigation. | N/A | The Checkout Information page is displayed. |
| 3 | Verify the form fields. | N/A | First Name, Last Name and Postal Code fields are displayed. |
| 4 | Verify the action buttons. | N/A | Continue and Cancel buttons are displayed and enabled. |

### SCRUM-T23 – Checkout with valid customer information

- **Priority:** High
- **Objective:** Verify that valid customer information allows the user to proceed to Checkout Overview.
- **Preconditions:** User is logged in, a product is in the cart, and the Checkout Information page is displayed.
- **Test data:** First name `Nesma`; last name `Shabaan`; postal code `10001`.

**Test script**

| Step | Action | Test Data | Expected result |
|---:|---|---|---|
| 1 | Enter a first name. | First name: Nesma | The value is accepted. |
| 2 | Enter a last name. | Last name: Shabaan | The value is accepted. |
| 3 | Enter a postal code. | Postal code: 10001 | The value is accepted. |
| 4 | Click **Continue**. | N/A | The system validates the entered information. |
| 5 | Verify page navigation. | N/A | The Checkout Overview page is displayed. |

### SCRUM-T24 – Validation when first name is missing

- **Priority:** High
- **Objective:** Verify that checkout cannot proceed when First Name is blank.
- **Preconditions:** User is logged in, a product is in the cart, and the Checkout Information page is displayed.
- **Test data:** First name blank; last name `Smith`; postal code `10001`.

**Test script**

| Step | Action | Test Data | Expected result |
|---:|---|---|---|
| 1 | Leave First Name blank. | N/A (leave blank) | The field remains empty. |
| 2 | Enter a last name. | Last name: Smith | The value is accepted. |
| 3 | Enter a postal code. | Postal code: 10001 | The value is accepted. |
| 4 | Click **Continue**. | N/A | Checkout is prevented. |
| 5 | Verify the validation message. | N/A | A first-name-required message is displayed. |

### SCRUM-T25 – Checkout overview displays selected products

- **Priority:** High
- **Objective:** Verify that all selected products are correctly displayed on Checkout Overview.
- **Preconditions:** User is logged in, multiple products are in the cart, and the Checkout Overview page is displayed.

**Test script**

| Step | Action | Test Data | Expected result |
|---:|---|---|---|
| 1 | Review the products on the overview page. | N/A | All products added to the cart are displayed. |
| 2 | Verify product names. | N/A | Names match the cart contents. |
| 3 | Verify product prices. | N/A | Prices match the cart values. |
| 4 | Verify product quantities. | N/A | The correct quantity is displayed for each product. |

### SCRUM-T26 – Item subtotal calculation

- **Priority:** High
- **Objective:** Verify that Item Total equals the sum of the selected product prices.
- **Preconditions:** User is logged in, multiple products are in the cart, and Checkout Overview is displayed.
- **Test data:** Example prices: `$29.99` and `$9.99`; expected subtotal: `$39.98`.

**Test script**

| Step | Action | Test Data | Expected result |
|---:|---|---|---|
| 1 | Identify the first product price. | Product 1 price: $29.99 | The price is displayed correctly. |
| 2 | Identify the second product price. | Product 2 price: $9.99 | The price is displayed correctly. |
| 3 | Calculate the expected subtotal. | Expected subtotal: $39.98 | The expected subtotal is determined from the product prices. |
| 4 | Compare the displayed Item Total with the calculated subtotal. | Expected subtotal: $39.98 | The displayed Item Total matches the calculated subtotal. |

---

## 5. Order Completion

### SCRUM-T27 – Successful order completion

- **Priority:** High
- **Objective:** Verify that a customer can successfully complete an order.
- **Preconditions:** User is on Checkout Overview and product information, subtotal, tax and total are displayed.

**Test script**

| Step | Action | Test Data | Expected result |
|---:|---|---|---|
| 1 | Click **Finish**. | N/A | Order submission begins. |
| 2 | Wait for the completion page. | N/A | The order completion page is displayed. |
| 3 | Verify the confirmation header. | N/A | “Thank you for your order!” is displayed. |
| 4 | Verify completion status. | N/A | The order is shown as successfully completed. |
| 5 | Check the exported/PDF order action, if available in the tested application version. | N/A | The expected order document is displayed or downloaded. |

### SCRUM-T28 – Order completion page information

- **Priority:** High
- **Objective:** Verify that the order completion page displays the expected confirmation information.
- **Preconditions:** An order has been completed successfully.

**Test script**

| Step | Action | Test Data | Expected result |
|---:|---|---|---|
| 1 | Reach the order completion page after clicking Finish. | N/A | The completion page is displayed. |
| 2 | Verify the confirmation header. | N/A | “Thank you for your order!” is displayed. |
| 3 | Verify completion status. | N/A | The order is shown as successfully completed. |
| 4 | Check the exported/PDF order action, if available in the tested application version. | N/A | The expected order document is displayed or downloaded. |
| 5 | Verify the completion icon. | N/A | The completion icon is displayed. |
| 6 | Verify the confirmation/dispatch message. | N/A | The order information message is displayed. |
| 7 | Verify the Back Home button. | N/A | Back Home is displayed and enabled. |

### SCRUM-T29 – Return to products after order completion

- **Priority:** Normal
- **Objective:** Verify that the user can return to the Inventory page after completing an order.
- **Preconditions:** An order has been completed successfully.

**Test script**

| Step | Action | Test Data | Expected result |
|---:|---|---|---|
| 1 | Reach the order completion page. | N/A | The completion page is displayed. |
| 2 | Verify the confirmation header and completion status. | N/A | The order confirmation is displayed. |
| 3 | Click **Back Home**. | N/A | Navigation is initiated. |
| 4 | Verify page navigation. | N/A | The user is redirected to the Inventory page. |
| 5 | Verify the inventory page contents. | N/A | The product catalogue is displayed. |


# This is the demo playwright framework.

### Technical stack:
* Playwright
* TypeScript
* [Allure reports with GitHub Actions](https://pvarenik.github.io/playwright-demo/)

### How to run:
`npm -ci`

`npx playwright install --with-deps`

`npx playwright test`

### Required
.env file (or set up environment variables) with Base URL and credentials.

### Browser are used (extendable):
* Google Chrome
* Firefox

###  Testcases that were provided
* Login page:
1. [Check login with standard user](#check-login-with-standard-user)
1. [Check login with locked user](#check-login-with-locked-user)
1. [Check login with problem user](#check-login-with-problem-user)
1. [Check login with error user](#check-login-with-error-user)
1. [Check login with performance user](#Check-login-with-performance-user)
1. [Check login with visual user](#check-login-with-visual-user)
* Inventory page:
1. [Check add to cart scenario and go back](#Check-add-to-cart-scenario-and-go-back)
1. [Check add to cart scenario and checkout](#Check-add-to-cart-scenario-and-checkout)
1. [Check the hamburger button](#Check-the-hamburger-button)
1. [Check ZA sorting](#Check-ZA-sorting)
1. [Check AZ sorting](#Check-AZ-sorting)
1. [Check LOHI sorting](#Check-LOHI-sorting)
1. [Check HILO sorting](#Check-HILO-sorting)

### Test cases description:

#### Login Page:

#### Check login with standard user
Checking login with the standard user credentials
ER: The user is logged in, and the inventory page is visible

#### Check login with locked user
Checking login with the locked user credentials
ER: Error message, and the user is not logged in

#### Check login with the problem user
Checking login with the problem user credentials
ER: The user is logged in, and the inventory page is visible

#### Check login with error user
Checking login with the error user credentials
ER: The user is logged in, and the inventory page is visible

#### Check login with performance user
Checking login with the performance user credentials
ER: The user is logged in, and the inventory page is visible

#### Check login with visual user
Checking login with the visual user credentials
ER: The user is logged in, and the inventory page is visible

#### Scenarios:

#### Check add to cart scenario and go back

##### Adding to cart every visible items
1. Checking the cart's bage counter
1. Going to cart
1. Checking the cont of items in the cart
1. Going back to the inventory page
1. Checking that all inventory page elements are visible

##### Check add to cart scenario and checkout
##### Check the hamburger button
##### Check ZA sorting
##### Check AZ sorting
##### Check LOHI sorting
##### Check HILO sorting

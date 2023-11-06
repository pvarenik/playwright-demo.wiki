# This is the demo playwright framework.
Here you can see the most prioritized test cases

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

##### Check login with standard user
Checking login with the standard user credentials

ER: The user is logged in, and the inventory page is visible

##### Check login with locked user
Checking login with the locked user credentials

ER: Error message and the user is not logged in

##### Check login with the problem user
Checking login with the problem user credentials

ER: The user is logged in, and the inventory page is visible

##### Check login with error user
Checking login with the error user credentials

ER: The user is logged in, and the inventory page is visible

##### Check login with the performance user
Checking login with the performance user credentials

ER: The user is logged in, and the inventory page is visible

##### Check login with visual user
Checking login with the visual user credentials

ER: The user is logged in, and the inventory page is visible

#### Scenarios:

##### Check add to cart scenario and go back

1. Adding to the cart every visible item
1. Checking the cart's bage counter
1. Going to cart
1. Checking the count of items in the cart
1. Going back to the inventory page
1. Checking that all inventory page elements are visible

##### Check add to cart scenario and checkout

1. Adding to the cart every visible item
1. Checking the cart's bage counter
1. Going to cart
1. Checking the count of items in the cart
1. Going to the checkout page
1. Checking the checkout page elements
1. Randomly fill in the checkout fields and go to the next page
1. Checking the count of items again
1. Click the "Finish" button
1. Checking the elements on the new page
1. Clicking the "Back Home" button
1. Checking the inventory page elements

##### Check the hamburger button

1. Clicking the hamburger menu
1. Checking that all of the elements of the side menu are visible

##### Check AZ sorting

1. Chousing AZ sorting
1. Checking that all of the items are sorted in alphabetical order

##### Check ZA sorting

1. Chousing ZA sorting
1. Checking that all of the items are sorted in back alphabetical order

##### Check LOHI sorting

1. Chousing LOHI sorting
1. Checking that all of the items are sorted from low price to high

##### Check HILO sorting

1. Chousing HILO sorting
1. Checking that all of the items are sorted from high price to low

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
1. Check login with standard user
1. Check login with locked user
1. Check login with problem user
1. Check login with error user
1. Check login with performance user
1. Check login with visual user
* Inventory page:
1. Check add to cart scenario and go back
1. Check add to cart scenario and checkout
1. Check the hamburger button
1. Check ZA sorting
1. Check AZ sorting
1. Check LOHI sorting
1. Check HILO sorting

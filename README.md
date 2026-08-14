Playwright Automation Framework

A scalable test automation framework built using Playwright, JavaScript, and TypeScript, with support for UI automation, API utilities, reusable fixtures, Page Object Model, and BDD-style testing with Cucumber.

🚀 Tech Stack

Playwright

JavaScript

TypeScript

Node.js

Cucumber / BDD

API Testing Utilities

Page Object Model (POM)

Custom Playwright Fixtures

GitHub Actions

📂 Framework Structure

playwright-automation-framework/
│
├── .github/
│   └── workflows/
│       └── playwright.yml          # CI workflow
│
├── features/                       # Cucumber feature files
│   ├── ErrorValidation.feature
│   ├── greeting.feature
│   ├── step_definitions/
│   └── support/
│
├── pageobjects/                    # JavaScript Page Objects
│   ├── CartPage.js
│   ├── DashboardPage.js
│   ├── LoginPage.js
│   ├── OrdersHistoryPage.js
│   ├── OrdersReviewPage.js
│   └── POManager.js
│
├── pageobjects_ts/                 # TypeScript Page Objects
│   ├── CartPage.ts
│   ├── DashboardPage.ts
│   ├── LoginPage.ts
│   ├── OrdersHistoryPage.ts
│   ├── OrdersReviewPage.ts
│   └── POManager.ts
│
├── tests/                          # Test specifications
│
├── utils/                          # Reusable JavaScript utilities
│   ├── APiUtils.js
│   ├── fixtures.js
│   ├── placeorderTestData.json
│   └── test-base.js
│
├── utils_ts/                       # TypeScript utilities
│
├── playwright.config.js            # Playwright configuration
├── playwright.config1.js           # Additional Playwright configuration
├── playwright.service.config.js    # Service-specific configuration
├── cucumber.js                     # Cucumber configuration
├── tsconfig.json                   # TypeScript configuration
├── package.json                    # Project dependencies/scripts
└── package-lock.json

✨ Key Capabilities

Page Object Model

The framework separates page-specific locators and actions from test specifications to improve maintainability and reusability.

JavaScript & TypeScript Support

The repository contains both JavaScript and TypeScript implementations for page objects, utilities, and tests.

Reusable Fixtures

Custom Playwright fixtures are used to provide reusable test setup and shared test functionality.

API Utilities

Reusable API utility classes are included to support API-related automation and validation alongside UI testing.

BDD / Cucumber

The framework includes Cucumber feature files, step definitions, and hooks for behavior-driven testing.

Test Data Management

JSON-based test data is maintained separately from automation logic to improve reuse and maintainability.

CI Integration

A GitHub Actions workflow is included to support automated test execution through CI.

🛠️ Installation

Clone the repository:

git clone https://github.com/ergauravpatil24/playwright-automation-framework.git

Navigate to the project:

cd playwright-automation-framework

Install dependencies:

npm install

▶️ Running Playwright Tests

Run the Playwright test suite:

npx playwright test

Run tests in headed mode:

npx playwright test --headed

Run a specific test:

npx playwright test tests/ClientAppPO.spec.js

📊 Test Reporting

Playwright reporting can be accessed using the reporting configuration available in the project.

For the standard Playwright HTML report, use:

npx playwright show-report

🔄 CI/CD

The repository includes a GitHub Actions workflow:

.github/workflows/playwright.yml

This provides a foundation for running automated tests through GitHub Actions.

🧪 Automation Areas

The repository includes examples covering:

UI test automation

Page Object Model

API-related automation utilities

Custom Playwright fixtures

Network-related testing

File upload/download scenarios

Test data handling

JavaScript and TypeScript automation

Cucumber / BDD scenarios

🎯 Framework Design Goals

The framework is structured around:

Reusability

Maintainability

Separation of test logic and page logic

Shared utilities and fixtures

Support for multiple automation approaches

CI-ready test execution

👨‍💻 Author

Gaurav Patil

Senior QA / Test Automation Engineer

GitHub: ergauravpatil24

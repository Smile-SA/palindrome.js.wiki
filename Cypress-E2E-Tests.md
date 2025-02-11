Cypress is a modern end-to-end testing framework for web applications. In Palindrome.js, Cypress is mostly used to capture screenshots of the application and to do a comparison to ensure that the application's UI remains consistent across different test runs. This is especially useful for visual regression testing, where we want to catch unintended visual changes.

### Overview

Cypress version and naming convention has been updated:

![image.png](uploads/814861ef5c68bd07df19c0ae505b2c07/image.png)

Cypress integration tests now include two type of tests (two folders: dev and Storybook) based on Palindrome.js environments:

![image](uploads/6f991e4dd0717b4c37874ecf6a45ba17/image.png)

Current 25 tests are described in the image below:

![image](uploads/4f45e3d761ee47ad336bbcd00a6ac4c0/image.png)

Cypress code coverage [plugin](https://github.com/cypress-io/code-coverage) has been added, so now, test coverage reports are available for dev environment. We cannot instrument Storybook environment at the moment (there is an [open issue ](https://github.com/cypress-io/code-coverage/issues/657)for this, hope to get fixed soon).

### Code Coverage implementation details:

First the following packages should be installed by executing the following command:

**`yarn add`**`babel-plugin-istanbul istanbul-lib-coverage nyc @cypress/code-coverage @istanbuljs/nyc-config-babel`

Second, `Istanbul` has been set up which is a JavaScript code coverage tool. It is widely used for measuring how much of your code is covered by tests.

`babel.rc` is created as follows:

```jsonc
{
    "plugins": ["istanbul"]
  }
```

Next, `nyc` has been set up which is is a command-line interface for Istanbul, providing a convenient way to use Istanbul for code coverage analysis.

`.nycrc` is created as follows:

```json
{
        "extends": "@istanbuljs/nyc-config-babel",
        "extension": [
                ".js"
        ],
        "all": true,
        "exclude": [
                "cypress.config.js",
                "**/dist/**",
                "**/*.stories.js",
                "**/vscode/**",
                "**/cypress/**",
                "**/data-examples/**",
                "**/dev/assets/tailwind/**",
                "**/src/data_structures_examples/**",
                "**/static/**",
                "**/coverage/lcov-report/**",
        ]
}
```

Now we can finally see test coverage by executing these commands:

```javascript
yarn nyc report --reporter=text
// or
yarn nyc report --reporter=text-summary
```

**Result**:

![image](uploads/a26a9ea264f330fcfee112b97bab4311/image.png)

### CI/CD Job:

Changed the CI Job so it can execute Cypress tests two times:

- **First run**: Tests executing and screenshots taking as reference base
- **Second run**: Tests executing, new screenshots taking, and comparing new screenshots with reference.

```yaml
cypress-test:
  stage: test
  extends: .install-dependencies
  dependencies: []
  image: cypress/base:latest
  script:
    - export NODE_OPTIONS=--openssl-legacy-provider & yarn run start-storybook -p 6006 &
    - yarn run cross-env PALINDROME_TYPE=dev parcel dev/index.html --no-cache &
    - rm -rf cypress/match-screenshots/ .cache/
    - for i in 1 2; do yarn cypress:run; done
  allow_failure: false
```
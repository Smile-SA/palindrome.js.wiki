This section outlines the structure and functionality of the GitLab CI/CD pipeline for **Palindrome.js**. The pipeline consists of three stages: **Build**, **Test**, and **Deploy**. Each stage performs specific tasks related to the development, testing, and deployment of the Palindrome.js application.

![Pipeline Structure](uploads/b8d63a7145b0f0197424d577d13c301f/image.png)

## **Test Stage**

The **Test** stage contains five jobs:

* **Benchmark job**: Runs a benchmark over the Palindrome.js project to compare the FPS and the milliseconds needed to render a frame for an execution with web workers and another one without.

  ![image.png](uploads/d244e7f4a7aac2c5b29953cfcc5b3c25/image.png)
* **Benchmark-test job**: Performs evaluation based on benchmark results (more details about web workers benchmark and evaluation can be found [here](Benchmark)).

  ![image.png](uploads/ee3f98e7f4fe16c63fc8593b0caff8e3/image.png)
* **Cypress-test job**: Performs Cypress integration tests in two runs:
  1. First run: Captures screenshots.
  2. Second run: Compares the captured screenshots with new ones.

  ![image.png](uploads/be2c19e3440d4cf83869094eba18e8a5/image.png)
* **Initial-remote-data-benchmark job**: Measures the initial render time of remote data use cases. Results are logged in the console.
* **Remote-data-update-multiviewport-benchmark job**: Benchmarks frontend vs backend query times for remote data use cases. Results are logged in the console (more details about this type of benchmark can be found [here](Remote-Data-Integration#benchmark)).

  ![image.png](uploads/7e77a759f2788f5490e6a5db6089efb3/image.png)

## **Build Stage**

The **Build** stage contains two jobs:

* **Build-dev job**: Builds the dev environment and exports the `dist` folder as a job artifact.
* **Build-storybook job**: Builds the Storybook environment and exports the `storybook-static` folder as a job artifact.

## **Deploy Stage**

The **Deploy** stage contains three jobs:

* **Pages job**: Deploys Palindrome.js to GitLab Pages.
* **Gh-pages job**: Deploys Palindrome.js dev and Storybook environments to GitHub Pages.
* **Mirror-wiki job**: Mirrors the GitLab wiki to the GitHub wiki.
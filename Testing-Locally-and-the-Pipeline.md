# Introduction

Please make sure to test your code before submitting a pull request. If you went into the repo, made a trivial change to a .js file, you should be able to push that to a new branch, let GitHub Actions automatically vet the code for style and functionality. Then someone can just click "Merge Pull Request" and then that change is now 'live' on the GitHub Pages page.

## Testing Locally

### Quickstart

1. Make sure you've `git pull`ed and have the most recent tests under the /__tests__ directory.
2. In your terminal, run `npm install --save-dev jest babel-jest @babel/core @babel/preset-env puppeteer jest-puppeteer`. This installs necessary dependencies.
3. Write your tests under existing or new files in `/__tests__`
4. To run these tests only, run in your terminal: `npm test ./__tests__/{TEST_FILE_NAME_.js}`
5. To run all tests (including those you wrote), run: `npm run test`


## The Pipeline

Automatic unit testing and end-to-end testing is run by a [GitHub Actions Workflow](https://docs.github.com/en/actions/learn-github-actions/understanding-github-actions). This workflow triggers on any **pushes **or **pull requests** into **main, testing, or staging** branches (staging branches being labeled with week#-task). 

As normal contributor, you do not need to worry about the workflow, the main thing it's meant to catch are failures in interconnected parts that you may have missed when working on your tasks. 

## Editing the actions

TODO. Most of you don't need to worry about this, only us dedicated tester/build teams do. 

## Linting


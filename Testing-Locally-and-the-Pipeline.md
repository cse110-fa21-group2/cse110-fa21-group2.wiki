# Introduction

If you went into the repo, made a trivial change to a .js file, you should be able to push that to a new branch, let GitHub Actions automatically vet the code for style and functionality. Then someone can just click "Merge Pull Request" and then that change is now 'live' on the GitHub Pages page.

## Testing Locally

### Quickstart

1. Make sure you've `git pull`ed and have the most recent tests under the /__tests__ directory.
2. In your terminal, run `npm install --save-dev jest babel-jest @babel/core @babel/preset-env puppeteer jest-puppeteer`. This installs necessary dependencies.
3. Write your tests under existing or new files in `/__tests__`
4. To run these tests only, run in your terminal: `npm test ./__tests__/{TEST_FILE_NAME_.js}`
5. To run all tests (including those you wrote), run: `npm run test`


## The Pipeline

## Editing the actions

TODO. Most of you don't need to worry about this, only us dedicated tester/build teams do. 

## Linting


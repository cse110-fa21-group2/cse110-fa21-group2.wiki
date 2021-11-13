# General Layout

EzPzRecipeManager (pronounced 'ehs pehs') is a SPA built with vanilla JS and Bootstrap. Recipes are fetched from TODO API.

See [Project Layout and Architecture](https://github.com/cse110-fa21-group2/cse110-fa21-group2/wiki/Project-Layout) for more information. 

# Testing Locall Quick Start

1. Make sure you've `git pull`ed and have the most recent tests under the /__tests__ directory.
2. In your terminal, run `npm install --save-dev jest babel-jest @babel/core @babel/preset-env puppeteer jest-puppeteer`. This installs necessary dependencies.
3. Write your tests under existing or new files in `/__tests__`
4. To run these tests only, run in your terminal: `npm test ./__tests__/{TEST_FILE_NAME_.js}`
5. To run all tests (including those you wrote), run: `npm run test`

See [Testing Locally and the Pipeline](https://github.com/cse110-fa21-group2/cse110-fa21-group2/wiki/Testing-Locally-and-the-Pipeline) for more information on testing.

# The Pipeline

Automatic unit testing and end-to-end testing is run by a [GitHub Actions Workflow](https://docs.github.com/en/actions/learn-github-actions/understanding-github-actions). This workflow triggers on any **pushes **or **pull requests** into **main, testing, or staging** branches (staging branches being labeled with week#-task). 

As normal contributor, you do not need to worry about the workflow, the main thing it's meant to catch are failures in interconnected parts that you may have missed when working on your tasks. 


# Using BootStrap

TODO (Issued to team lead Fred)

# Coding Conventions

See [General and Specific Tips](https://github.com/cse110-fa21-group2/cse110-fa21-group2/wiki/General-and-Specific-tips) for more information
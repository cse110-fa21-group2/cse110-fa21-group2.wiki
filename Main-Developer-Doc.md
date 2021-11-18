# Documenting and GitHub

Documentation is a shared responsibility. Some of us will have to take over each others' tasks and code, so make sure it is documented well. Edit this wiki whenever you make any major changes. Also, **_Do not wait to write the documentation._** You may be gone for a few days and forget how something worked, or, more likely, someone else will need to take over your task while you're off for the day and needs to be able to quickly get up to speed without sifting through source code. 

If you introduce any new tools that others will have to use, **link to the correct documentation** for that tool for everyone's convenience, and to ensure no one is using outdated docs. 

For our standards on labeling GitHub Issues, Pull Requests, and using the Project Board, check [GitHub Etiquette](https://github.com/cse110-fa21-group2/cse110-fa21-group2/wiki/GitHub-Etiquette).

# Estimating work with Story Points

We estimate the amount of work a feature will take based on 'story points', and do our best to make sure everyone takes on a fair amount of work. Roughly, our scale is as follows:

| Pts | Amount of Work                                                      |
|-----|---------------------------------------------------------------------|
| 1   | Can do multiple of these in an afternoon                            |
| 3   | Can be done in an afternoon                                         |
| 5   | May take a whole day or 1.5 afternoons                              |
| 7   | May take several days                                               |
| 13  | May take a week                                                     |
| 17  | May take over a week                                                |
| 20+ | Untenable amount of work for a single person, split this up |

This scale is for a single person. It may be possible to split some tasks up into multiple smaller components to be finished by multiple people simultaneously, but it is harder to estimate how much work something is when accounting for multiple simultaneous workers. 

See [The Atlassian's article on story points](https://www.atlassian.com/agile/project-management/estimation) for more context.

# Repo Overview

**This will all be changed before 11/20/2021. We are having an internal meeting to refactor the repo.**

### The [`__tests__`](https://github.com/cse110-fa21-group2/cse110-fa21-group2/tree/main/__tests__) folder
Stores all files for e2e and unit testing

### The [`admin`](https://github.com/cse110-fa21-group2/cse110-fa21-group2/tree/main/admin) folder
Stores all miscellaneous administrative work (i.e. brainstorming sheets, canvas assignments)

### The [`proof of concept`](https://github.com/cse110-fa21-group2/cse110-fa21-group2/tree/main/proof%20of%20concept)` folder
Stores our exploratory/experimental code. This will eventually be moved out of the repo.

### The [`source`](https://github.com/cse110-fa21-group2/cse110-fa21-group2/tree/main/source) folder
Stores all of our source files (JS, CSS, HTML files)

### The [`specs`](https://github.com/cse110-fa21-group2/cse110-fa21-group2/tree/main/specs) folder
Stores our Architectural Design Records (ADRs) and other, finalized (but fluid) design specs. 

# Software Architecture
EzPzRecipeManager (pronounced 'ehs pehs') is a SPA built with vanilla JS and Bootstrap. Recipes are fetched from the Spoontacular API.

See [Project Layout and Architecture](https://github.com/cse110-fa21-group2/cse110-fa21-group2/wiki/Project-Layout) for more information.

# Style Guide

## HTML 

We follow the [W3Schools' style guide for HTML](https://www.w3schools.com/html/html5_syntax.asp).

## CSS

[StyleLint's styleguide for CSS](https://marketplace.visualstudio.com/items?itemName=stylelint.vscode-stylelint). Automatically checked using linter and VSCode extensions.

## JavaScript

[ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint). Automatically checked using linter and VSCode extensions. 

# Testing Locally Quick Start

1. Make sure you've `git pull`ed and have the most recent tests under the /__tests__ directory.
2. In your terminal, run `npm install --save-dev`. This installs necessary dependencies. (If you are having trouble, use the Lab 8 setup command which will manually install jest and puppeteer). 
3. Write your tests under existing or new files in `/__tests__`
4. To run these tests only, run in your terminal: `npm test ./__tests__/{TEST_FILE_NAME_.js}`
5. To run all tests (including those you wrote), run: `npm run test`

See [Testing Locally and the Pipeline](https://github.com/cse110-fa21-group2/cse110-fa21-group2/wiki/Testing-Locally-and-the-Pipeline) for more information on testing.

# The Pipeline

Automatic unit testing and end-to-end testing is run by a [GitHub Actions Workflow](https://docs.github.com/en/actions/learn-github-actions/understanding-github-actions). This workflow triggers on all pull requests. 

As normal contributor, you do not need to worry about the workflow, the main thing it's meant to catch are failures in interconnected parts that you may have missed when working on your tasks. 


# Using BootStrap

Get start with BootStrap: (https://getbootstrap.com/docs/5.1/getting-started/introduction/)

To import BootStrap, put the following under head tag:

    <link
      href="https://cdn.jsdelivr.net/npm/bootstrap@5.1.3/dist/css/bootstrap.min.css"
      rel="stylesheet"
      integrity="sha384-1BmE4kWBq78iYhFldvKuhfTAU6auU8tT94WrHftjDbrCEXSU1oBoqyl2QvZ6jIW3"
      crossorigin="anonymous"
    />

    <script
      src="https://cdn.jsdelivr.net/npm/bootstrap@5.1.3/dist/js/bootstrap.bundle.min.js"
      integrity="sha384-ka7Sk0Gln4gmtz2MlQnikT1wXgYsOg+OMhuP+IlRH9sENBO0LRn5q+8nbTov4+1p"
      crossorigin="anonymous"
    ></script>


# Coding Conventions

See [General and Specific Tips](https://github.com/cse110-fa21-group2/cse110-fa21-group2/wiki/General-and-Specific-tips) for more information
# Current development status

We have made the project pitch to our supervisor and are beginning development. We have completed 1 Agile sprint as of 11/14/2021, and are on track for two more. 

# Wiki Overview 
1. [Home](https://github.com/cse110-fa21-group2/cse110-fa21-group2/wiki): That's this page. All the Quick Starts should be here (i.e. for testing, layout of project, dependencies, API, launching to production).
2. [General Tips](https://github.com/cse110-fa21-group2/cse110-fa21-group2/wiki/General-and-Specific-tips): This is where we all put together tips and insights. For example, this goes over some good coding practices for our project as mentioned in lecture for quick reference.
3. [GitHub Etiquette](https://github.com/cse110-fa21-group2/cse110-fa21-group2/wiki/GitHub-Etiquette): Goes over how we use GitHub Issues and the Project Board
4. [Main Dev Doc](https://github.com/cse110-fa21-group2/cse110-fa21-group2/wiki/Main-Developer-Doc): This is where function and file documentation will be, as well our style guide.
5. [Project Layout](https://github.com/cse110-fa21-group2/cse110-fa21-group2/wiki/Project-Layout): This is where the architecture designs will live.
6. [Testing Locally and the Pipeline](https://github.com/cse110-fa21-group2/cse110-fa21-group2/wiki/Testing-Locally-and-the-Pipeline): This is where we go over how to test locally, and how testing via GitHub Actions work (it should be very simple).

Add other pages as necessary. For example, if the API is involved and devs need to know about how it works, you may want to put that into and "API" page.

# Developer Quick Starts

## GitHub Etiquette 

## Project Layout

## Documenting

This Wiki is where you should add your documentation. Make sure your documentation is human readable. Create new pages as you see fit. This is all subject to change if we find that some pages are redundant. See [GitHub Etiquette](https://github.com/cse110-fa21-group2/cse110-fa21-group2/wiki/GitHub-Etiquette) for rules and practices on documenting your work. 

## Developing

### Style
Please look at the [Style Guide](https://github.com/cse110-fa21-group2/cse110-fa21-group2/wiki/Main-Developer-Doc#style-guide) section of the Main Dev Doc for more information.

## Testing

### Testing Locally

1. Make sure you've `git pull`ed and have the most recent tests under the /__tests__ directory.
2. In your terminal, run `npm install --save-dev jest babel-jest @babel/core @babel/preset-env puppeteer jest-puppeteer`. This installs necessary dependencies.
3. Write your tests under existing or new files in `/__tests__`
4. To run these tests only, run in your terminal: `npm test ./__tests__/{TEST_FILE_NAME_.js}`
5. To run all tests (including those you wrote), run: `npm run test`

The testing team will work to streamline this process. 

### CI/CD Pipeline

On creation of a pull request, a GitHub Actions workflow will run that runs all tests created by the testing team. Testing team will soon add a stock linter to the pipeline.

## Staging and Production

### Netlify 
The Netlify `bot` will comment on all pull requests and generate a live preview of that pull request for manual testing. See [Staging and Netlify on the GitHub Etiquette section for more info](https://github.com/cse110-fa21-group2/cse110-fa21-group2/wiki/GitHub-Etiquette#staging-and-netlify).


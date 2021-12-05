## Creating and resolving Issues

Please choose the correct issue template for your issue to ensure assignees have something clear to work on. Please follow this checklist to make sure issues are linked to the Project Board:

1. *Follow the template*
2. Assign the Assignees
3. Select the correct labels (some should automatically populate, add more as needed)
4. Select the corresponding project (i.e. "pre-alpha Build")

### Story Points

The issue templates may ask for how many `story points` a task is worth. See [Estimating work with Story Points](https://github.com/cse110-fa21-group2/cse110-fa21-group2/wiki/Main-Developer-Doc#estimating-work-with-story-points) on the Main Dev Doc for more info. **No issues should be created and assigned to individual persons that take more than 5 story points.**

## Branches

When creating branches for a task (one or multiple GitHub Issues), please follow the format of **task#-TASK-NAME**. Our CI pipeline only runs automatically for branches following this naming pattern.

## Pull Requests

1. [Faris Ashai](https://github.com/farisashai) **must be added to all Pull Requests now**, as he voluntarily requested to review everybody's code. He has the most experience in web dev and software engineering, and he is also the most available to give feedback on code. 

2. **Respond to Pull Request Comments as soon as possible**. In order to prevent pull requests from going stale, we expect you to respond PRs as soon as possible. We understand that you are all busy (so am I), but please try to review PR comments in 24 hours and respond. Fix the PR/Make a new one as soon as possible, and make sure to delete old PRs. 

3. All Pull Requests must be under 100 lines of code, or only be for **a single task**. Pull requests need to be manually vetted, and if even a single thing is wrong with the pull request, it will be denied in order to preserve the stability of the codebase. So make sure your changes are small in each pull request. People are going to be looking over your code, and no one has the time or patience to sift through 500 lines of code. With HTML and some very specific files, it can't be helped, but almost all individual tasks should be completed by adding/altering very little code. 

4. Follow the template.

5. Documentation does not need a pull request and can be pushed directly to the main branch.

6. Remember to link the GitHub Issue associated with the Pull Request.



### Criteria for merging pull requests

Pull Requests should only be merged upon full agreement by reviewers. As long as the code matches the stated goals, meets the specs laid out by requesters/designers, and passes all workflow checks, a request can be merged. 

## The Project Board

We will be tracking progress on the project at each stage using the [Project Board](https://github.com/cse110-fa21-group2/cse110-fa21-group2/projects). 

There are 6 columns to place tasks (GitHub Issues) in. The Board is automated so when you close a pull request or issue, it should be reflected immediately in the Board unless the issue-card was created manually (rare). 

1. `To do`: Anything in `To do` is not being currently worked on. 
2. `In progress`: If you are assigned a task, decide who among the assignees will work on the task (could be multiple people) and move that task to the `In progress` panel so we know that it is being worked on and the assignees are aware of it. 
3. `In review`: Pull requests and their linked issues are automatically moved to here. 
4. `Done`: Closed pull requests get automatically moved to `Done`, and you can manually move things here if your task did not require a pull request. 
5. `Canvas Assignments`: this lists all canvas assignments that are due. Most developers will not need to keep track of these as they will be broken down into subtasks as needed. These will also be updated by Team Leads. 
6. `Deprecated` is for any dropped tasks.

## Staging and Netlify
We're using Netlify for building and deploying our project for staging and production. If there are any problems with the deployment, feel free to ping Faris.

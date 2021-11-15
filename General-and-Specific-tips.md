# Architecture 

* 

# Coding

* Use synonym variables when the need arises (i.e. using inappropriate styling) to save time on refactoring, at the expense of **performance**
* To keep functions flexible as we expand, whenever reasonable pass in an `options` object as an optional parameter so we can extend future functionality.
* Custom JS Events exist 

## Naming
* All native JS and APIs use camelCase, if you name your variables using snake_case you can immediately identify what is custom and what is stock.
* Consider Hungarian notation. TypeScript is not worth implementing for our project. 
* Make sure comments are compatible with JSDocs
* Use editor comment annotation tools to gather patterned comments
* Keep CSS and JS separated


# Testing and Pipeline

* Builds go to dev -> staging -> production

# GitHub procedure

* Make sure to **vet all pull requests**


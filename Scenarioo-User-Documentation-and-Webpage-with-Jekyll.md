# Scenarioo User Documentation and Webpage with Jekyll

We use Jekyll to generate our webpage and documentation on the github pages.

## Jekyll Setup for generating webpage

you need to install jekyll on your development environment machine:

TODO setup instrcutions

## How to maintain/edit the docu

Simply change the html and markdown files in directory 'docu' on the appropriate branch.


## How to generate and review docu

TODO how to generate and browse jekyll docu locally

## How to release the docu to github pages

Follow the usual release process, and merge the changes you made to the master branch

TODO we have to setup a CI build that regenerates the webpage using jekyll on each commit to the master branch

## How to make small changes to the docu without releasing a new scenarioo version

1. Create a docu feature branch directly from the master branch

2. Make your changes on this branch and test them

3. Merge back this changes from the feature branch to all other branches: master AND develop!


# Currently this is a ROUGH DRAFT!

## Overview:
1. Task/Issue assignment
    1. read user story/requirements
    1. ask for clarification if needed
1. create a branch using issue #
1. complete the work order
1. create a pull request
1. code review by teammate
1. revisions, as necessary
1. merge w/develop

From waffle/github, grab the issue # to create branch name  
`#3-react-starter-app`
### best practice:
* include issue #
* all lowercase letters
* separated by hyphens

### workflow:
When a branch is created with the Issue#, automation should move to it along to "In Progress"

## On github:
create new branch off of develop  
branch name should include reference number, be short yet descriptive, and be ALL LOWERCASE lettering!  
#8-search-box

## From localhost:
This is where naming conventions come in handy.  You should be able to auto-complete your branchname  
`git pull`  
`git checkout <newbranchname>`  
`<write some code!>`  
`git add .`  
`git commit -m "short yet descriptive message"`  
`git push`  

## Back to github:
create a PR (Pull Request) against `develop`

## code Review
1. Request a Code Review (create a PR)
1. Pull up the PR on GitHub and review what has changed
1. Pull down the changes onto your localhost and test code meets Issue/Task requirements
1. Provide feedback by either requesting change or approve to change

# Troubleshooting
Can't see the new branch?  

## to pull down new branches
`git pull`  
`git checkout <newbranchname>` 
# Currently this is a ROUGH DRAFT!

Please Note: Issue / Task / Assignment are used interchangeably.

## Overview:
1. Issue assigned
    1. read and understand Issue
    1. if required, ask for clarification
1. create a branch on GitHub
1. perform the required work
1. review your code
1. lint code
1. create a pull request
    1. code reviewed by teammate(s)
    1. revisions, as necessary
    1. merge w/develop
    1. deal with mergin conflicts
1. delete branch (if applicable)

# Issue assigned
Assignee's should be assigned their Issues by the PM using waffle/github.  
Review the assignment to ensure you are clear on the requirements for the assigned Issue and ask for clarification on what should be done before starting.  There is always a chance the Issue should be broken up and/or rolled into another Issue.

# create a branch on GitHub
On either Waffle/GitHub, grab the Issue # and description to create branch name with.

## Example branch name following best practices: 
`#3-react-starter-app`

## branch naming best practice:
* include issue # at start
* all lowercase letters
* words separated by hyphens

The reason for starting with a number is that it is much easier to autocomplete by the Issue # rather than having to know what letter (or word) that the branch name starts with.  The branch name should be short, but descriptive and describe what the Issue is about, all lowercase letters (*nix is case sensitive), and not contain any spaces which can be replaced with hyphens.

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
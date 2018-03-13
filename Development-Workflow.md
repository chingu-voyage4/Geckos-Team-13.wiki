Please Note: Issue / Task / Assignment / Work Order are used interchangeably.  
Other services (like Waffle/Trello) may be used in addition to GitHub.

## Overview:
1. [Issue assigned](#assigned)
1. [Create a branch on GitHub](#gitbranch)
1. [Perform the required work](#dowo)
1. [Review and test your code](#review)
1. [Create a pull request](#submitpr)
1. [Delete branch](#deletebranch) (if applicable)
1. [Troubleshooting](#trouble)

### l33t:
`git pull`  
`git checkout <#branchname>`  
`<rock out some code!>`  
`git add .`  
`git commit -m "short yet descriptive message"`  
`git push` 

<a name="assigned"></a>
# 1. Issue assigned
Assignee's should be assigned their Issues by the PM using GitHub (or waffle in this instance).  

Review the assignment to ensure that you are clear on the requirements and ask for clarification *before* creating a branch!

If the requirements are not clear or feel too overwhelming, there is a chance the Issue should be broken down into more tasks.

<a name="gitbranch"></a>
# 2. Create a branch on GitHub
On GitHub, grab the Issue # and description to create the branch name with.

The branch name should be short, but descriptive, and describe what the Issue is about, in all lowercase letters (because *nix-based operating systems are case sensitive), and not contain any spaces (which can be replaced with hyphens). 

## Best Practices for Naming Branches:
* start name with the issue #
* all lowercase letters
* words separated by hyphens

### Examples: 
`#3-react-starter-app`  
`#52-list-visibility`  
`#65-delete-list-and-cards`  

Starting the branch name with the Issue # makes it easier to TAB-autocomplete a branch name (rather than having to know how/what the branch was named).

### Waffle workflow automation:
When a branch is created with the Issue # in it, waffle automation moves the Issue to "In Progress".

## localhost
This is where naming conventions come in handy!

After the branch is created on GitHub, perform a `git pull` locally to pull down the new branch(es).  Then start typing `git checkout <##>` where the <##> is your Issue number, and press the <TAB> key to autocomplete the rest of the <#branchname>.  

Also, because we created the branch on GitHub, the rest of the team can see that the Issue is In Progress, and you get to type less keystrokes!  

<a name="dowo"></a>
# 3. Perform the required work!
Hope this one explains itself!

If you get stuck, search and/or ask for help!  Someone might be able to quickly tell you the fix for something that would have taken you hours yourself to troubleshoot!

<a name="review"></a>
# 4. Review and test your code  

Before submitting a PR, you should a quick code review yourself to ensure you are not wasting a teammates time!

* ensure coding standards and best practices were followed
* any unnecessary/broken code is removed completely and NOT commented out
* comments are added where appropriate
* linting passes
* unit tests pass

Don't waste other peoples time by being lazy by ensuring your code is ready for review!  That is, your "final paper" is ready for submission for grading.

## lint code
Code should always be linted before submitting a PR.  This is the first thing I check and reject during a PR (second being unit tests).  

## unit tests
Unit test should also be run to ensure they are passing before submitting your PR.

# Back to github:
Only after you are sure that your work order:

* meets the requirements
* coding standards were followed
* best practices adhered to
* linting passes
* unit tests pass

should the PR be submitted.

<a name="submitpr"></a>
# 5. Create a pull request

Create the PR (Pull Request) against `develop` on GitHub.

Be sure to tag at least two teammates for review to help ensure its completed in a timely fashion.

## After the PR is submitted, sit back and await your PR review!

Incorporate this:
1. Code reviewed by teammate(s)
1. Revisions, as necessary
1. Merge w/develop
1. Deal with merge conflicts

<a name="deletebranch"></a>
# delete branch (if applicable)
Once the PR is merged, the branch can be deleted (provided it won't be needed again, like develop)

<a name="trouble"></a>
# Troubleshooting
Can't checkout a branch that you know exists?   

## to pull down new branches
`git pull`  
`git checkout <branchname>` 
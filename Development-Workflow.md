Please Note: Issue / Task / Assignment are used interchangeably.  
Other services (like Waffle/Trello) may be used in addition to GitHub.

## Overview:
1. [Issue assigned](#assigned)
1. [Create a branch on GitHub](#gitbranch)
1. [Perform the required work](#dowo)
1. [Review your code](#minireview)
1. [Lint code](#lint)
1. [Unit Tests](#unittests)
1. [Create a pull request](#submitpr)
    1. Code reviewed by teammate(s)
    1. Revisions, as necessary
    1. Merge w/develop
    1. Deal with merge conflicts
1. [Delete branch (if applicable)](#deletebranch)

### l33t:
`git pull`  
`git checkout <#branchname>`  
`<rock out some code!>`  
`git add .`  
`git commit -m "short yet descriptive message"`  
`git push` 

# <a name="assigned"></a>Issue assigned
Assignee's should be assigned their Issues by the PM using GitHub (or waffle in this instance).  

Review the assignment to ensure you are clear on the requirements for the assigned Issue and ask for clarification on what should be done before starting if you are not clear on the requirements.

If the requirements are not clear or feel too overwhelming, there is a chance the Issue should be broken up.

# <a name="gitbranch"></a>Create a branch on GitHub
On GitHub, grab the Issue # and description to create a branch name with.

## branch naming best practice:
* include issue # at start
* all lowercase letters
* words separated by hyphens

### Examples: 
`#3-react-starter-app`
`#52-list-visibility`
`#65-delete-list-and-cards`

The branch name should be short, but descriptive, and describe what the Issue is about, with all lowercase letters (because *nix-based operating systems are case sensitive), and not contain any spaces (which can be replaced with hyphens).  

Starting with a number makes it easy to TAB-autocomplete (rather than having to know how the branch was named).

### Waffle workflow automation:
When a branch is created with the Issue # in it, waffle automation moves the Issue to "In Progress".

## On GitHub:
Create the new branch off of develop  

## localhost
This is where naming conventions come in handy.  You should be able to auto-complete your <#branchname> starting with the Issue #:  

`git pull`
`git checkout <#branchname>`

By creating the branch on GitHub, the rest of the team can see that the Issue is In Progress, and you get to type less keystrokes!  

# <a name="dowo"></a>Perform the required work!
Hope this one explains itself!

If you get stuck, search and/or ask for help!  

# <a name="minireview"></a>Review your code 
You should quickly review your own code to ensure anything that is not necessary is removed and that comments are added wherever they might make sense.  This should be a quick and mini "code review" just to ensure your code is as close to production ready as possible.  This includes ensuring that your code is following best practices and coding standards.

# <a name="lint"></a>lint code
Code should always be linted before submitting a PR.  This is the first thing I check and reject during a PR (second being unit tests).  Don't waste other peoples time by being lazy!

# <a name="unittests"></a>unit tests
Unit test should also be run to ensure they are passing before submitting your PR.

# <a name="submitpr"></a>Back to github:
Only after you are sure that your work order:

* meets the requirements
* coding standards followed
* best practices adhered to
* linting passes
* unit tests pass

should the PR be submitted.  Once that is done:  

Create the PR (Pull Request) against `develop`

## Then sit back and await your teammate reviewing your PR


# <a name="deletebranch"></a>delete branch (if applicable)
Once the PR is merged, the branch can be deleted (provided it won't be needed again, like develop)

# <a name="troubleshoot"></a>Troubleshooting
Can't see the new branch?  

## to pull down new branches
`git pull`  
`git checkout <newbranchname>` 
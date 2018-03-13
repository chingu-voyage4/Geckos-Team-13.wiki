## Unable to run the project?
Don't forget to install the dependencies after downloading the repo or pulling down a new and/or updated branch:  

`npm install`

The `node_modules` folder is not present in the repo because it is added to the `.gitignore` file and should be installed locally before running the project:

### Still not working?
There may have been something left behind (or missing) in the node_modules folder, nuke it and re-install:

`sudo rm -R node_modules`  
`npm install`  

## Can't see a new branch?

To pull down new branches:

`git pull`  
`git checkout <branchname>`   


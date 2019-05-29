### Git basics
`git clone </path/to/repository>` to create a working copy of a remote repository.

`git status` to see all the changes.

`git add .` to propose changes for all changes in the current directory and it's subfolders. <br/>
`git add <filename>` to add one change.

`git commit -m "<Commit message>"` to commit changes to the HEAD of your local working copy.

`git push` send changes to your remote repository (github)

`git pull` to update your local repository to latest version

### Git branching
Branches are used to develop features isolated from each other. The master branch is the "default" branch when you create a repository. Use other branches for development and merge them back to the master branch upon completion.

`git checkout -b <branch>` create a new branch and switch to it. <br/>
`git checkout master` switch back to master.

`git branch -d <branch>` delete the branch.

`git push origin <branch>` to make the branch available to others. 

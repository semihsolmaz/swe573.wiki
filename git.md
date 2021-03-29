Git is an open-source _version control system_ that allows tracking the changes in a set of files. Also, it allows collaboration between users using remote repositories.

Detailed documentation can be found on [official website for git](https://git-scm.com/).

***

Basic git workflow for a developer is:
1. Isolate
2. Edit
3. Update
4. Share

Programmer isolate the code and work on their version and merge their work on a remote repository. This allow multiple programmers to work on a big project with a minimized effort for synchronization.
***

To start working with git:
* We can create a git repository on our file system

`git init <directory>`

* Or if we want to work on a repository that is already created by others we can clone that repository to our file system

`git clone <repo-URL>`

***

Our main work lives on the **master** branch, branching isolates our from main code and our code is added to main code by merging.

When a feature will be added to our program:
1. Programmer creates a branch - `git branch <branch-name>`

2. Checks out that branch to change the branch that is active - `git checkout <branch-name>`
3. Makes changes on the branch
4. Tests the code
5. Adds the code to repo - `git add <file>`
6. Commits the files (creates a return point) - `git commit`
7. Merges master to get changes made by others - `git merge master`
8. Tests the merged code

_If everything goes well :)_

9.  Switches to master by checking out master - `git checkout master`
10. Merges the branch to master - `git marge <branch-name>`

Now our new feature is living on the master branch. 

***
There are useful commands to see what is happening in the back ground of git and to find our way around our code.
* We can check the added files and staged updates using - `git status`
* List the history of commits in currently active branch - `git log`
* Check the differences for current files and last commit - `git diff HEAD`

***

Until now everything we have done is happened on our local file system. We can use remote repositories for collaboration.
* We can connect to a remote git repo - `git remote add <alias> <URL>`
* Fetch the content of the remote repo -  `git fetch <alias>`
* Merge the branches in the remote repo to update the changes - `git merge <alias>/<branch-name>`
* We can add our changes to remote repository - `git push <alias> <branch-name>`

While doing these git looks for changes and conflicts in the different versions and warns you when it cannot merge the versions completely so users can do merging manually.

***
As a version control systems git allows us to go back to any version of our code, also it has some useful features to revert back when we messed up :)

* We can revert from a commit using - `git revert <commit>` - it is a safe way of undoing the changes in a bad commit, it reverts back all the changes and creates a new commit.
* We can go back to a previous commit using - `git reset --hard <commit>` - it rewrites everything from the specified commit (goes back to most recent commit if commit is not specified in command).

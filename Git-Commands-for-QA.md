**[Recommended Reading](https://git-scm.com/docs)**

**(Assuming the branch you’re developing against is already checked out….)**

1. Finish whatever you’re doing. (e.g. If  you’re working on a test case, get that working first.)
2. Commit *and push* your current changes.
3. `git pull upstream master`
4. Resolve any merge conflicts with (VSCode is recommended).. accept changes that are applicable, stage changes, add message to commit
5. `git push` -  click elipsis to select 'push to' origin 


then:

1. Make sure the previous set of tests has been merged.
2. `git checkout master`
3. `git pull upstream master`
4. `git push origin master` 
5. `git checkout -b <<NEW-BRANCH-NAME>>` - to create new local branch

#### Merge
6. `git merge master` - to pull master to local branch

OR
git fetch upstream master && git rebase upstream/master


***

# Git Commands
### Creating a repository
* `git init [project name]` - to create a repository from a local code base
* `git clone` https://github.com/nciocpl/wcms-front-end.git - Create a new copy of a repository in the current directory

## Working with files
* `git add <filename>` - Put a new file into version control or stage an existing file.
* `git rm <filename>` - Remove a file.
* `git mv <oldname> <newname>` - Rename a file, or move it to a new location by including paths.

### Observe information
* `git status` - List new or modified files not yet committed
* `git diff` - Show the changes to files not yet staged
* `git log` - allows you to view information about previous commits that have occurred in a project.
* `git log` --stat - shows more detailed information about which files changed with each commit.
* `git log` --graph - shows information along with a graph
* `git blame`
* `git help [command]` - get help on git command or
* `git [command ]` -- help - get help on git command
* `git --version` - Gives the version of Git installed 
* `git config -l` - List all configuration settings
* `git config --global user.name "Mark Cramer"` - Set user name
* `git config --global user.email markecramer@users.noreply.github.com` - Set user email
* `git remote -v` - Git will show you the server address it will try and push changes to

### Working with Branches
* `git branch [branch name]` - Create a new branch (make sure you are in master first)
* `git branch` - List all local branches, the star indicates the active branch - 
*   master
*prototype-dictionary-search-page
* `git branch -av` - List all branches, local and remote
* `git branch -vv` - This will list out your local branches with more information including what each branch is tracking and if your local branch is ahead, behind or both.
* `git branch -d [branch name]` - Delete a branch locally
* `git branch -D [branch name]` - Delete plus force
* `git remote prune origin` - Delete all the stale remote branch listings
* `git push origin --delete [branch name]` - Delete a branch on the remote side
* `git checkout [branch name]` - Switch to a branch and update working directory
* `git checkout -- . ` - Restores lost files if they exist in staging area, clears working directory. 
* `git merge [branch name]` - Merges the listed branch into the current branch. Make sure you do a git pull in the branch before doing the merge. Remember that the merge is done locally, so it should be followed by a git push to push it to the remote repository.
* `git rebase` - way we are going to do merges
### Make Changes
* git add .` - Stage stages new and modified, without deleted, though git 2 adds deleted as well
* `git add -A` - Stage all changed files
* `git add [file]` - Stage specific files
* `git commit -m “commit message”` - Commit all staged file to versioned history along with a message
* `git reset [file]` - Unstages file, keeping the file change
* `git reset --hard` - Revert everything to the last commit
* `git remote set-origin` https://github.com/nciocpl/wcms-front-end.git - This would change the remote location where pushes are sent to, to the wcms-front-end project
* `touch .gitignore` - create a file to ignore certain files in git. This creates a text file in which rules can be added.
#### Synchronize
* `git fetch` - Get the latest changes from origin without merge
* `git pull` - Get the latest changes from the repository and merge. Basically it’s a git fetch + a merge. Should always be done before a git push
* `git pull` origin [branch name]
* `git pull` --all - Get the latest changes from all the branches
* `git push` - Update remote repository
* `git push -u origin [branch name] `- Push the changes to the indicated branch. The -u tells git to associate it with the named branch going forward so that in the future you can simply do git pull and git push.

### Unix Commands
* `ls `- Show all files/folders in local directory
* `ls -a` - Show all files/folders in local directory including hidden files
* `ls -l`
* `ls -la`
* `cd [directory path] `- Change directors. A trick, you can grab the directory in Explorer and copy it in the window after typing CD.
* `cd ..` - Move up a level
* `mkdir "dirname" `- will create a sub directory of the current directory with a name dirname
* `touch "index.html" `- This will create an empty file called index.html in the active directory
* `pwd `- Print the working directory
* `:Q or Ctr + C `- Getting out of VIM
* `ctl + A `- go to beginning
* `ctl + E` - go to end
* `ctl + W` - Remove the word before

### Grep commands
* `grep -rl “text”`

### Vim commands
Hit the Esc key to enter "Command mode". Then you can type : to enter "Command-line mode". A colon (:) will appear at the bottom of the screen and you can type in one of the following commands. To execute a command, press the Enter key.
* `:q` to quit (short for :quit)
* `:q!` to quit without saving (short for :quit!)
* `:wq` to write and quit
* `:wq!` to write and quit even if file has only read permission (if file does not have write permission: force write)
* `:x` to write and quit (similar to :wq, but only write if there are changes)
* `:exit` to write and exit (same as :x)
* `:qa` to quit all (short for :quitall)

You can also exit Vim directly from "Command mode" by typing ZZ to save and quit (same as :x) or ZQ to just quit (same as :q!). (Note that case is important here. ZZ and zz do not mean the same thing.)

Vim has extensive help - that you can access with the :help command - where you can find answers to all your questions and a tutorial for beginners.



### Rename your local branch.
If you are on the branch you want to rename:
* `git branch -m new-name`

If you are on a different branch:
* `git branch -m old-name new-name`

Delete the old-name remote branch and push the new-name local branch.
* `git push origin :old-name new-name`

Reset the upstream branch for the new-name local branch.
Switch to the branch and then:

* `git push origin -u new-name`

Or you as a fast way to do that, you can use these 3 steps: command in your terminal
* `git branch -m old_branch new_branch` -Rename branch locally    
* `git push origin  :old_branch` -Delete the old branch    
* `git push --set-upstream origin new_branch` -Push the new branch, set local branch to track the new remote

### Fatal Error case:
- when trying to `git pull`, got an error: `"couldn't find remote ref refs/heads/related-resources-tests"`

Fix was: 
- `git config --local --list`
- `git remote remove origin`
- `git remote add origin https://github.com/username/cgov-digital-platform-qa`
- `git pull origin site-navigation-tests`


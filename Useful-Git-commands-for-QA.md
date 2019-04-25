#### (Assuming the branch you’re developing against is already checked out….)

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


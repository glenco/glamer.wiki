Here are some frequently used git commands for reference

- `git branch [-r]` -- list current [remote] branches
- `git checkout branch name` -- check out existing branch (update in hg) 
- `git checkout -b branch name` -- create and checkout a new branch
- `git fetch -p origin` -- removes branches that are not on origin anymore
- `git push [-f] origin branch name` -- push update of branch to origin, -f will force
rebased version, If it has been rebase this will cause other people to have to override 
the default pull
- `git branch -d branch name` -- delete branch, this does not delete any change sets
	 					only the name of the branch
- `git add filename` -- stage file to be committed next time
- `git commit` -- commit all files that have been added
- `git push origin branch name` -- push branch to origin location (github for example)
- `git add -u` -- stage all tracked files in index
- `git commit -a ` -- stages like git add -u and commits in one step
- `git checkout -t remote/branchname` -- will create a local branch that tracks the remote branch and will check it out.  This is useful when someone else made a branch that you want to work with.
- `git reset --hard ORIG_HEAD`  -- undo a rebase if nothing else has been done since then
- `git push origin -- delete branch name` -- deletes remote branch and its commits 
- `git bisect ...` -- good for finding which commit introduced a bug
- `git clone git+ssh://username@metcalf1.bo.astro.it/Users/username/... MyName/` -- Using ssh to clone a repository
# Link a new local branch to existing remote branch

```
git fetch --all
git checkout --track <remote>/<branch>
```
Fetch all remote branches first.

_Don't recommend naming your local branch differently from your remote._

# Merge branches

```
git checkout <branch>
git merge <master>
git merge --no-ff
```
keep merge commit history.

# Switch to a branch

```git checkout <branch>``` change to <branch> existing in the local repository

# Delete

```git branch -d <branch>```
Delete <branch> safely. Won't delete if branch has unmerged changes. `-D` if you want to force.

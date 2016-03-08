# Link a new local branch to existing remote branch

```
git fetch --all
git checkout --track <remote>/<branch>
```
Fetch all remote branches first.

_Don't recommend naming your local branch differently from your remote._

# Merge two branches

```
git fetch origin <headbranch>
git checkout <branch>
git merge FETCH_HEAD
# resolve conflicts
git commit
git push origin HEAD
```
&gt;headbranch&lt; would be the branch you want to merge into your current (checkout-ed) branch.

# Switch to a branch

```git checkout <branch>``` change to <branch> existing in the local repository

# Delete

```git branch -d <branch>```
Delete <branch> safely. Won't delete if branch has unmerged changes. `-D` if you want to force.

# Show all completely merged branches with current branch

```git branch --merged```
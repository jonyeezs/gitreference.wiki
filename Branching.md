# If can't checkout new remote branch

You would usually do this after a `git fetch`: `git checkout <remotebranch>`. But if that doesn't work do this:
```
git fetch -p --all
git checkout --track <remote>/<branch>
```
Fetch all remote branches first. The `-p` prunes/removes all stale reference (ie: branches, tags, etc that no longer exist)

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
`<headbranch>` would be the branch you want to merge into your current (checkout-ed) branch.

# Create a new branch on local and then push to remote
```
git checkout -b <yourbranchaname>
git push --set-upstream origin <branchname_itshouldbe_calledon_remote>
```
creates you a new branch and checkouts to it locally, then ready to push it out from there on an upstream.

# Create a new branch off an existing branch and push it to remote
```
git checkout -b <newbranch> <branchoff>
git push -u origin <newbranch>
```

# Switch to a branch

```git checkout <branch>``` change to <branch> existing in the local repository

# Delete

```git branch -d <branch>```
Delete <branch> safely. Won't delete if branch has unmerged changes. `-D` if you want to force.

# Show all completely merged branches in current branch

```git branch --merged```

**Note: only works if you have the branches tracked locally**

# Remote branch not up to date with original forked-from branch

You'll most probably see an error, something in the fashion of:

> Branch is behind forked blah blah blah

Follow [these instructions on this link](https://github.com/jonyeezs/gitreference/wiki/Syncing#sync-with-a-forked-branch) before trying to continue with your work
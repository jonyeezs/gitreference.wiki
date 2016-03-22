# Remove all non-existent remote-tracking branch from local
`git fetch --prune`

# Clean-up local branches
Good read here: [clean-up outdated branches in local and remote repositories](http://railsware.com/blog/2014/08/11/git-housekeeping-tutorial-clean-up-outdated-branches-in-local-and-remote-repositories/)

Gist of it, pruning doesn't get rid of local branches that no longer exist on remote. But we just don't want to delete the branches without making sure. Below are steps we can check a branch and see if the branch we want to delete has been merged (ie work taken care of and not lost)

Deleting the merged branches:
```
git checkout <branch_we_want_to_check_what_has_been_merged_into>
git branch --merged
git branch -d <outdatedbranch>
```

Now deal with un-merged by looking at what's un-merged:
```
git branch --no-merged
```

# Cleanup unnecessary files and optimize the local repository
`git-gc`
# Jonathan's Git Cheatsheet

_Disclaimer: images are taken from other sites that i find very useful. Look at [references.md](https://github.com/jonyeezs/gitcheat/blob/master/images/references.md) in the image folder for the citations._

1. [Get your Git up](https://github.com/jonyeezs/gitcheat/wiki/Getting-your-Git-up)
1. [Common conventions in this Cheatsheet](https://github.com/jonyeezs/gitcheat/wiki#common-conventions-in-this-cheatsheet)
1. [Useful stuff and housekeeping](https://github.com/jonyeezs/gitcheat/wiki/Useful-stuff-and-housekeeping)
 * [Cleanup unnecessary files and optimize the local repository](https://github.com/jonyeezs/gitcheat/wiki/Useful-stuff-and-housekeeping#cleanup-unnecessary-files-and-optimize-the-local-repository)
1. Git Transport Overview [link](https://github.com/jonyeezs/gitcheat/wiki/Git-Transport-Overview)
1. Create [link](https://github.com/jonyeezs/gitcheat/wiki/Create)
1. Syncing
 * [Merge or Rebase?](https://github.com/jonyeezs/gitcheat/wiki/Syncing#merge-or-rebase)
 * [Push](https://github.com/jonyeezs/gitcheat/wiki/Syncing#push)
 * [Pull using Merge](https://github.com/jonyeezs/gitcheat/wiki/Syncing#pull-using-mergebranch)
 * [Pull with rebase](https://github.com/jonyeezs/gitcheat/wiki/Syncing#pull-with-rebase)
 * [git pull error: ref refs/remote/{branchatfault} is at {hash} but expected {hash}](https://github.com/jonyeezs/gitcheat/wiki/Syncing#git-pull-error-ref-refsremotebranchatfault-is-at-hash-but-expected-hash)
 * [Your branch and origin have diverged; and can't pull remote](https://github.com/jonyeezs/gitcheat/wiki/Syncing/_edit#your-branch-and-origin-have-diverged-and-cant-pull-remote)
1. Branching
 * [Link a new local branch to existing remote branch](https://github.com/jonyeezs/gitcheat/wiki/Branching#link-a-new-local-branch-to-existing-remote-branch)
 * [Merge branches](https://github.com/jonyeezs/gitcheat/wiki/Branching#merge-branches)
 * [Switch to a branch](https://github.com/jonyeezs/gitcheat/wiki/Branching#switch-to-a-branch)
 * [Delete](https://github.com/jonyeezs/gitcheat/wiki/Branching#delete)
 * [Show all completely merged branches in current branch](https://github.com/jonyeezs/gitcheat/wiki/Branching#show-all-completely-merged-branches-with-current-branch)
1. Stashing
 * [Saving](https://github.com/jonyeezs/gitcheat/wiki/Stashing#saving)
 * [Show diffs](https://github.com/jonyeezs/gitcheat/wiki/Stashing#show-diffs)
 * [Pop, Drop, like it's hot](https://github.com/jonyeezs/gitcheat/wiki/Stashing#pop-drop-like-its-hot)
1. Commit Management
 * [Add only staged files (both modified and deleted) to commit (ignores untracked)](https://github.com/jonyeezs/gitcheat/wiki/Commit-Management#add-only-staged-files-both-modified-and-deleted-to-commit-ignores-untracked)
 * [View details of commits in local repo](https://github.com/jonyeezs/gitcheat/wiki/Commit-Management#view-details-of-commits)
 * [View changes of file in staging](https://github.com/jonyeezs/gitcheat/wiki/Commit-Management#view-changes-of-file-in-staging)
 * [Unstage files that can't be reset](https://github.com/jonyeezs/gitcheat/wiki/Commit-Management#unstage-files-that-cant-be-reset)
 * [Revert a commit that's already in remote](https://github.com/jonyeezs/gitcheat/wiki/Commit-Management#revert-a-commit-thats-already-in-remote)
 * [Reset commits to staging without affecting any current changes in the orkspace](https://github.com/jonyeezs/gitcheat/wiki/Commit-Management#reset-commits-to-staging-without-affecting-any-current-changes-in-the-workspace)
 * [Delete commit by reset](https://github.com/jonyeezs/gitcheat/wiki/Commit-Management#delete-commit-by-reset)
 * [Clear untracked files (by stashing)](https://github.com/jonyeezs/gitcheat/wiki/Commit-Management#clear-untracked-files)
1. Log
 * [Find logs with filter](https://github.com/jonyeezs/gitcheat/wiki/Log#find-logs-with-filter)
 * [Find all commits for a file](https://github.com/jonyeezs/gitcheat/wiki/Log#find-all-commits-for-a-file)
 * [Show files involved in the commit](https://github.com/jonyeezs/gitcheat/wiki/Log#show-files-involved-in-the-commit)
 * [Show all commits of a range](https://github.com/jonyeezs/gitcheat/wiki/Log#show-all-commits-of-a-range)
 * [See recently used branches (i.e. branches ordered by most recent commit)](https://github.com/jonyeezs/gitcheat/wiki/Log#see-recently-used-branches-ie-branches-ordered-by-most-recent-commit)
 * [View archived of previous commits' position you have been](https://github.com/jonyeezs/gitcheat/wiki/Log#view-archived-of-previous-commits-position-you-have-been)
1. Tag
 * [Create a tag](https://github.com/jonyeezs/gitcheat/wiki/Tag#tag-latest-commit)
 * [List tags](https://github.com/jonyeezs/gitcheat/wiki/Tag#list-tags)
 * [List tags and its commit hash](https://github.com/jonyeezs/gitcheat/wiki/Tag#list-tags-and-its-commit-hash)
 * [Show tag information, commits, description, etc](https://github.com/jonyeezs/gitcheat/wiki/Tag#show-tag-information-commits-description-etc)
 * [Checkout to a tag](https://github.com/jonyeezs/gitcheat/wiki/Tag#checkout-to-a-tag)
1. How to Bisect [link](https://github.com/jonyeezs/gitcheat/wiki/Bisect)


## Common conventions
`<remote>/<branch>` is the name of the remote branch. 

If you want to know what the naming convention of your branch is, type in `git branch -r`. You usually wouldn't need to type in origin/.... Just the remote branch name.



`origin` is an alias on your system for a particular remote repository. It's not actually a property of that repository.
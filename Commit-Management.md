# View details of commits

```git log <remote>/<branch>..HEAD``` eg: git log origin/master..HEAD

# Revert a commit that's already in remote
```git revert <hash>```
use `-n` if you want to revert more than one commit. This won't make a commit but make changes to your index/staging first.
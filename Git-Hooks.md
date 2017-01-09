I'm not going to regurgitate what others have posted.

Here's a quick explanation of what it is: hooks to run before/after your git commands are executed

### Why is this useful?

* It's good to have sanity checks done automatically before you your code is public.
* Run mundane commands you would do before or after a git command

### Some reading materials

* [conceptual explanation](https://www.atlassian.com/git/tutorials/git-hooks/conceptual-overview)
* [http://githooks.com/](http://githooks.com/)


Below are a few hooks I use for the different dev stack i work on.

The goals are:

1. to automate task that are good to check but usually i forget to do.
1. Try not to rely on external libraries to operate the hooks
1. Works for Windows with git bash for windows

## JS, Angular, Gulp, ESLint, NPM

### Post-merge

#### npm install after a change in the package.json

**hooks/post-merge**
```powershell
#!/bin/sh

# git hook to run a command after `git pull` if a specified file was changed
# Run `chmod +x post-merge` to make it executable then put it into `.git/hooks/`.

$changed_file = git diff-tree -r --name-only --no-commit-id ORIG_HEAD HEAD

 if (($changed_file | grep -c 'package.json') -ne 0) {npm install; write-host 'You might want to npm update too!' -foregroundcolor "magenta"}
```

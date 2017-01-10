I'm not going to regurgitate what others have posted.

Here's a quick explanation of what it is: hooks to run before/after your git commands are executed

### Why is this useful?

* It's good to have sanity checks done automatically before you your code is public.
* Run mundane commands you would do before or after a git command

### Some reading materials

* [conceptual explanation](https://www.atlassian.com/git/tutorials/git-hooks/conceptual-overview)
* [http://githooks.com/](http://githooks.com/)


# Simple Hooks

The goals are:

1. to automate task that are good to check but usually i forget to do.
1. Try not to rely on external libraries to operate the hooks
1. Works for Windows with git bash for windows

Below are a few hooks I use for the different dev stack i work on:

## JS, Angular, Gulp, ESLint, NPM

### npm install after a change in the package.json

**hooks/post-merge**
```shell
#!/bin/sh
# MIT © Sindre Sorhus - sindresorhus.com

# git hook to run a command after `git pull` if a specified file was changed
# Run `chmod +x post-merge` to make it executable then put it into `.git/hooks/`.

changed_files="$(git diff-tree -r --name-only --no-commit-id ORIG_HEAD HEAD)"

check_run() {
	echo "$changed_files" | grep --quiet "$1" && eval "$2"
}

check_run package.json "npm install"
```

### gulp unit before pushing all your commits

**hooks/pre-push**
```shell
#!/bin/sh

# An example hook script to verify what is about to be pushed.  Called by "git
# push" after it has checked the remote status, but before anything has been
# pushed.  If this script exits with a non-zero status nothing will be pushed.
#
# This will run your unit test and sets the exit code base on failure or success
# 
# It will hide your unit test report and a regex is required to display the 
# line from the report, that would summarize your unit test result.
#
# This hook is called with the following parameters:
# 1. the unit test executable
# 2. line regex of the test summary

run_test() {
    report=$($1)
    result=$?
    echo "$report" | grep "$2"
    exit $result
}

echo -e "\e[33mRunning test before pushing...\e[0m"

run_test "gulp unit" "Executed [0-9].* of [0-9].*"
```
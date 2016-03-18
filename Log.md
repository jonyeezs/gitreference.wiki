# Find logs with filter
```git log --grep='<pattern>'```
limits to commits whose log message has a line that matches <pattern>

# Find all commits for a file

```git log --follow <filename>```

# Show files involved in the commit

```git log --name-status```

# Show all commits of a range

```git log <previous>..<tillnow>```

you can use this for **tag names** and **commit hashes**

# See recently used branches (i.e. branches ordered by most recent commit)
`git for-each-ref --sort=-committerdate refs/heads/ | head` Source: http://stackoverflow.com/q/5188320/1391963
Here few good stuff to do after installing a fresh Git.
These are base on my preferences.
* Ensure you have your git bin in your environmental variables first.


## Add in your SSH keys - to use SSH clone option
```
ssh-keygen -t rsa -C "your_email@example.com"
# Don't use a passphrase (just press enter)
# Choose the default file location.
```
Now you should have an rsa public key in your default file location to use.

## Set your Identity
  ```
git config --global user.name "John Doe"
git config --global user.email johndoe@example.com
  ```

## Using Atom as your core editor

Install [atom](https://atom.io/) version 1.7 and above.

Preference on this may vary over time. One of the peeves is the load time of atom to just edit something minor.

  ```
git config --global core.editor "atom --wait --safe"
  ```
`--safe` to not load all the packages (quicker loadtime) and `--wait` to return to your console when atom closes.

You can test how opening it in atom feels with this command `git config -e`

## Create global gitignore

1. Create the file `atom ~/.gitignore_global` (example using atom editor)
2. Copy the .gitignore from my [gitignore example](https://gist.github.com/jonyeezs/82ce2d65b5817927a03f)
3. Profit with command below
```
git config --global core.excludesfile ~/.gitignore_global
 ```

## Show the common ancestor when git merge
This allows you to visually understand the state was before your commit and the remote's commit. This will help you understand the difference.

Have a read of this [blog post](http://psung.blogspot.com.au/2011/02/reducing-merge-headaches-git-meets.html?m=1)

`git config --global merge.conflictstyle diff3`

## Setting up your mergetool. I use [meld](http://meldmerge.org/)

It's good to have meld in your environmental variable so you can just call it from console as well.
 ```
git config --global merge.tool meld
git config --global  diff.guitool meld
 ```

### Make alias to open your merge tool
 ```
git config --global alias.mg 'mergetool -y' 
 ```

## using meld to do you diffs
 ```
git config --global alias.df 'difftool -y'
 ```


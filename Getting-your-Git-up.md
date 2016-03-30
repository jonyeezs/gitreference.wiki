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

## Using [atom](https://atom.io/) as your core editor (with it installed)
********This actually doesn't work!********
  ```
git config --global core.editor "atom --wait"
  ```
`--safe` to not load all the packages (quicker loadtime) and `--wait` to return to your console when atom closes.

If you find that closing the editor doesn't bring you back to cmd, try this instead:
```
git config --global core.editor "'C:\Users\vagrant\AppData\Local\atom\bin\atom.cmd' --wait"
```
Where your atom.cmd would be. You can test it doing this: `git config -e`

## Create global gitignore and use my [gitignore example](https://gist.github.com/jonyeezs/82ce2d65b5817927a03f)
 ```
git config --global core.excludesfile ~/.gitignore_global
atom ~/.gitignore_global
 ```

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


When changes to the remote repository happen, that does not translate them being transmited to our repository localy.

This is where upadating the local repository manually comes into play.

> [!IMPORTANT]
> Your git-bash terminal has to point at the path of the main folder of the local repository!

* Make sure your active branch is `master` (indicated with cyan text). If not [switch to it](https://github.com/graphXDoses/Cinematrix/wiki/Branch-switching)!

* Paste the following git commands as shown here:
```bash
git fetch origin --prune
git pull --all
```

You should now be up-to-date with the remote repository and you can procede with your changes.

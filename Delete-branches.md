Branches that are stale and serve no purpose anymore, should be deleted localy as well to avoid cluttering.

> [!TIP]
> Keep the 2-3 most relevant branches localy.

* Initally, make sure your active branch is `master` (indicated with cyan text). If not [switch to it](https://github.com/graphXDoses/Cinematrix/wiki/Branch-switching)!

> [!IMPORTANT]
> The following notation `<>` represents only some value. It does not instruct to put the actual value inside symbols `<` and `>`!

To delete branches localy, you type the following:
```bash
git branch -D <branch-name>
```

Relevant messages confirming deletion should appear by git, but you can double-check it yourself by typing:
```bash
git branch
```
which will give a list of all local branches.

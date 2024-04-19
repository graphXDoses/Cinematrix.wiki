# Example case of resolving an issue
## Summary
In this mini example, a simple issue is created. Upon its creation a seperate branch of the repository is made to host all relative changes. The branch is then brought from github to the local version of the repository where the actual changes take place. After all changes, the local branch pushes its new contents to the remote version that lives on github. That immediatelly triggers a `pull request`, a request to effectivelly `pull` all changes of the branch to the master branch of the repository. If the request is approved and no errors occur (`conflicts` on git slang) then the process transforms to a `merge`. The merging converts the to branches into one.

## Step-By-Step Guide
1) An issue is created as follows:
![](https://github.com/graphXDoses/Cinematrix/blob/master/docs/help/issue_resolution_example/01_issue_setup.png)

2) The issue is then submitted normaly.
![](https://github.com/graphXDoses/Cinematrix/blob/master/docs/help/issue_resolution_example/02_issue_submit.png)

3) Creating a branch remotelly to handle the issue resolution.
![](https://github.com/graphXDoses/Cinematrix/blob/master/docs/help/issue_resolution_example/03_create_branch.png)

4) Github then gives a snippet of two commands to `fetch` all changes done remotely to the local repository and `checkout` makes that new branch, the active one.
![](https://github.com/graphXDoses/Cinematrix/blob/master/docs/help/issue_resolution_example/04_git_command_popup.png)

5) Navigating to the folder that contains the local repository on our machine, `right-click` to open the context menu and access the `GitBash` terminal on that path.
![](https://github.com/graphXDoses/Cinematrix/blob/master/docs/help/issue_resolution_example/05_local_context_menu.png)

6) Typing the first git command (with the `--prune` argument to ensure old/dead branches are deleted both locally and remotelly).
![](https://github.com/graphXDoses/Cinematrix/blob/master/docs/help/issue_resolution_example/06_git_fetch.png)

7) Then making the new branch active. (As shown with the cyan text).
![](https://github.com/graphXDoses/Cinematrix/blob/master/docs/help/issue_resolution_example/07_git_checkout.png)

8) After making all the neccessary changes we can manully see them appear on the terminal as follows:
![](https://github.com/graphXDoses/Cinematrix/blob/master/docs/help/issue_resolution_example/08_java_ready.png)

9) And that is also tracked by git. Git shows that with the `git status` command:
![](https://github.com/graphXDoses/Cinematrix/blob/master/docs/help/issue_resolution_example/09_git_status.png)

10) Accepting those changes is done by `staging` them, like so:
![](https://github.com/graphXDoses/Cinematrix/blob/master/docs/help/issue_resolution_example/10_git_add_all.png)

11) After that a commitment (or simply `commit`) can be made to solidify those changes, that comes with a label or message, as follows:
![](https://github.com/graphXDoses/Cinematrix/blob/master/docs/help/issue_resolution_example/11_git_commit.png)

12) Finally, with the commit ready a `push` to the remote branch is made.
![](https://github.com/graphXDoses/Cinematrix/blob/master/docs/help/issue_resolution_example/12_git_push.png)

13) Now back to the github page, on the remote repository, we see these changes.
![](https://github.com/graphXDoses/Cinematrix/blob/master/docs/help/issue_resolution_example/13_github_pull_request_popup.png)

14) By clicking on the `Compare & pull request` button, we see the details of the request. If all details are OK then we submit the pull request.
![](https://github.com/graphXDoses/Cinematrix/blob/master/docs/help/issue_resolution_example/14_show_pull_request.png)

15) Assuming the submitted request is approved by the reviewing person, a merging operation takes place.
![](https://github.com/graphXDoses/Cinematrix/blob/master/docs/help/issue_resolution_example/15_git_merge.png)

16) Finally, with a successful merge the created branch can now be deleted and the issue can be closed.
![](https://github.com/graphXDoses/Cinematrix/blob/master/docs/help/issue_resolution_example/16_issue_closed.png)

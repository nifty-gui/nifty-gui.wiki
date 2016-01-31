# Collaborators and Team-Member advice

## Apply pull requests without creating a merge commit

When applying a pull request with the GitHub Web-Frontend or with the commandline using the git commands that GitHub suggests an additional merge commit will be created and commited. This will happen even when git would apply a fast forward merge that would not create that additional merge commit by default.

This is helpful when one later wants to identify the source of a specific commit in respect to the original branch/fork it was created in. And there are probably situations where this is appropriate. However it can lead to the typical railroad diagram when looking at the git history.

I propose that we make sure that when integrating work of others in the form of pull requests that these commits can be fast-forwarded on the main branch and we reject commits that can't. This will provide us with a cleaner history.

To do this the git merge command that GitHub suggests needs to be changed from using `--no-ff` to `--ff-only`. The latter will make sure that the merge will fail when the merge can't be applied as fast-forward. In that case the original author of the pull request should use rebase to replay his changes on top of his branch and create a new pull request. One way to do that would be to use `git rebase nifty-gui 2.0` for the 2.0 branch of Nifty.

For completeness here is an example on how to apply a pull request from `mkaring 2.0 branch` without creating an additional merge commit in the main 2.0 branch: 

```bash
# Checkout current 2.0 branch and make sure it's up to date with the remote.
#
# We use the "--rebase" option here to make sure that eventual existing local
# commits (that haven't been pushed yet) end up on top of the history. This way
# existing other changes that have eventually been pushed by someone else in the
# meantime will end up before these local commits in the end.
git checkout 2.0
git pull --rebase origin 2.0

# Now checkout the source branch and pull changes in from there.
# Since we don't do any work in this branch "--rebase" is not required here.
git checkout -b mkaring-2.0 2.0
git pull https://github.com/mkaring/nifty-gui.git 2.0

# Switch back to the main 2.0 branch and merge the changes from the source
# branch using "--ff-only". This will make sure the merge will fail when
# a fast-forward branch is not possible. If the merge was successful the
# changes will be added to the main 2.0 branch without an additional merge commit.
git checkout 2.0
git merge --ff-only mkaring-2.0

# Finally push the changes to the remote.
git push origin 2.0
```
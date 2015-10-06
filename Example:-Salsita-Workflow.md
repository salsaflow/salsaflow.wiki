This document briefly describes the workflow being used at [Salsita](https://salsitasoft.com).

## Starting a Story ##

Not many options here. Simply call `salsaflow story start` to start working on a story. The developer is strongly advised to use a story branch.

## Posting a Code Review Request ##

The idea is simple. The developer keeps implementing the story on a story branch and once the story is basically implemented, the developer post a review request using `salsaflow review post -parent=develop`, marks the story as implemented and merges the branch into `develop` (all done via SF). In case there are some issues found during code review, the developer can either create and push a branch to use for fixing the issue or just fix the issue on `develop` in a single commit and then use `salsaflow review post` to post the last commit on the branch for code review. Please note that `develop` **should not be pushed** before running `review post` in this mode since the command will amend the last commit and try to push. Since SF is not using `push -f` when on `develop`, this will fail.

Other workflows are possible (e.g. pre-merge code review), just make sure you understand how `review post` works and make sure your colleagues also understand what you are doing.

Check the relevant code review module documentation to understand what the exact workflow for the given module is. The [GitHub](https://github.com/salsaflow/salsaflow/wiki/Module:-GitHub-Code-Review) module might be an example since that one is pretty popular.

## Handling Releases ##

There is again not much to say here. The release process is rather clear and straightforward. The important point is that every issue fixed on `develop` when a release is in progress needs to be cherry-picked onto `release` or `stage`.

## Hotfixes ##

There is no official support for hotfixes. In case there you need to hotfix a release, simply create `hotfix/vX.Y.(Z+1)` on top of `master` where `X.Y.Z` is the version as committed on `master`. Fix the issue there and then bump the version using `salsaflow version bump -commit X.Y.(Z+1)`. Once you are sure the issue is fixed and nothing else is broken (good to have the hotfix branch tested by the Continuous Integration server), just merge the branch into `master` and push:

```bash
git checkout master
git merge hotfix/vX.Y.(Z+1)
git tag vX.Y.(Z+1)
git push --tags origin master:master :hotfix/vX.Y.(Z+1)`
```

This moves `master` onto the hotfix branch, tags `master` and pushes, which updates `master` in the remote repository, pushes the tag and deletes the hotfix branch.
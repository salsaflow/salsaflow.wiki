# Init

..to be continued

# Stories

..to be continued

# Releases

## Git conflicts

SalsaFlow uses `release` branch which conflicts with GitFlow `release/*` branches.
So before trying to start a release, you need to remove all those branches, both locally and globally.

`git branch -d release/<VERSION>`

`git remote update --prune`

Afterwards you can start a release but then other team members won't even be able to
pull the repo because of the same conflict. They will have to do

`git branch -d --remotes origin/release/<VERSION>`

## Version numbers

Versions are managed automatically by SalsaFlow, but you need to bump the version manually on `develop` after first switching from GitFlow. This is because in SalsaFlow
`develop` version is always for the **next** release, so that when release branch is forked, nothing needs to be updated there, just the `develop` is bumped.
# Project Initialisation

To be able to start using SF on a project, you need to run `repo bootstrap` and commit the result into the repository, but only after filling in the generated `.salsaflow/config.yml` template, of course.

All important config is kept in the local and global configuration files, no need for `git config` stuff any more.

# Stories

..to be continued

# Releases

## Git conflicts

SalsaFlow uses `release` branch, which conflicts with GitFlow `release/*` branches.
So before trying to start a release, you need to remove all those branches, both local and remote.

Before deleting any branches, make sure you are not on any release branch. That would prevent that branch from being deleted.

To the remote branches, execute

```
git branch -a | grep '^[ *]\+remotes/origin/release/' | awk 'BEGIN { FS = "/"; } ; { print $3 "/" $4 }' | xargs git push --delete origin
```

To delete the local branches, execute

```
git branch | grep '^[ *]\+release/' | awk 'BEGIN { FS = "/"; } ; { print $1 "/" $2 }' | xargs git branch -d
```

Other people on the team then need to execute the same command to delete the local branches, then they need to call

```
git remote update --prune
```

to delete the records for the remote branches that no longer exist.

## Version numbers

Versions are managed automatically by SalsaFlow, but you need to bump the version manually on `develop` after first switching from GitFlow. This is because in SalsaFlow
`develop` version is always for the **next** release, so that when release branch is forked, nothing needs to be updated there, just the `develop` is bumped.

## Deploying a release

Salsaflow expects tip of the master branch to be tagged as vX.Y.Z when deploying
a release with `salsaflow release deploy`. So, do

`git checkout master && git pull && git tag`

and find the highest version number.
For example, let's say the latest version is 1.4.0. Then all you need to do is

`git tag -d 1.4.0 && git tag v1.4.0`
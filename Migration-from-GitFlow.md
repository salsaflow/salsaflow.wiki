# Init

..to be continued

# Stories

..to be continued

# Releases

## Git conflicts

SalsaFlow uses `release` branch, which conflicts with GitFlow `release/*` branches.
So before trying to start a release, you need to remove all those branches, both local and remote.

To the remote branches, execute

```
git branch -a | grep 'remotes/origin/release/' | awk 'BEGIN { FS = "/"; } ; { print $3 "/" $4 }' | xargs git push --delete origin
```

To delete the local branches, execute

```
git branch | grep 'release/' | awk 'BEGIN { FS = "/"; } ; { print $1 "/" $2 }' | xargs git branch -d
```

`git remote update --prune`

Afterwards you can start a release but then other team members won't even be able to
pull the repo because of the same conflict. They will have to do

`git branch -d --remotes origin/release/<VERSION>`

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
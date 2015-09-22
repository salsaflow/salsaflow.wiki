# Modelling the World #

SalsaFlow workflow is based on the idea that there are stories (or issues, or tickets, call these animals whatever you want) that people are working on to implement what is to be implemented.

These stories are then from time to time grouped into releases that can be, well, released and deployed. You need to make the client happy, right?

Anyway, on this page we describe a high-level overview of the development workflow. We mention various 3rd party services such as the issue tracker and the code review tool without giving too many details. That is because it actually depends on what module (= what issue tracker and what code review tool) you are using. Check the [modules](https://github.com/salsaflow/salsaflow/wiki/SalsaFlow-Modules) section for more details.

# Stories #

This subsection describes how to implement the stories listed in the issue tracker.

## Starting a Story ##

So, let's say that someone created a story in the issue tracker. Once such a story is there, people can call `salsaflow story start` to start working on the chosen story. This command asks a few questions and then it assigns you to the story and marks the story as started in the issue tracker. It will also create a feature branch for you unless you explicitly tell it not to.

## Posting a Code Review Request ##

Code review is a compulsory step in the development process right now. You cannot disable it. So, once your story is finished, you are expected to post a review request for your changes with `salsaflow review post`. On the other hand, nobody is really forcing you to use that command at all, right?

Well, it's not all that simple, but it's pretty reasonable.

SalsaFlow is a bit opinionated about how to do code review. It's commit based, which means that you will be creating a review request for every commit you created. There are a few basic ways how to post code review with SalsaFlow, not counting all the command flags:

1. `salsaflow review post -parent=BRANCH` will take all commits from the tip of the current branch up to `BRANCH` and create a review request for every commit in this range.
2. `salsaflow review post REFERENCE` will create a review request for `REFERENCE`.
3. `salsaflow review post` will create a review request for `HEAD`, i.e. the tip of the current branch.

See the command help for `review post` for all the flags available.

Also, the code review process actually largely depends on the module being used, so even though the idea behind SF is to do post-merge commit based review, the code review module can actually do anything. So consult the documentation of the module you are using in any case to understand what is actually happening.

### Commit Message Tags ###

Now, for a commit to be compatible with SalsaFlow, it must fulfil some requirements. Namely, there must be some special tags present in every commit message:

* `Change-Id` tag is automatically inserted by a `commit-msg` hook that is bundled with SalsaFlow and installed transparently, not need to care about this. Change ID is just being used to be able to recognise when a commit is cherry-picked. In that case the commit hash changes, but change ID doesn't.
* `Story-Id` tag must be inserted into the commit message to pair it with a story in the issue tracker. Every commit must contain this tag with a valid story ID. `unassigned` is a special valid tag value, but don't use it too often, please.

Now, to explain why this is being mentioned here. `review post` is checking for `Story-Id` tag and if it is not present in the commit message, it fetches stories from the issue tracker and asks the user to choose what story to assign the commit to. SalsaFlow then amends the commit message to include the right `Story-Id` tag. Only after all relevant commits are accompanied with a valid story ID are the review requests created.

Please note that `review post REFERENCE` will never attempt to insert the `Story-Id` tag since that is not always possible when specifying any Git reference. SalsaFlow needs to know that it is amending a branch tip (`review post` mode) or a continuous range of commits ending at a branch tip (`review post -parent` mode).

### To Merge or Not to Merge ###

Right now SalsaFlow requires the story branches to be pushed and also pushes the amended branches after the tags are inserted into commit messages during `review post`. You can decide, however, whether the story branch is to be merged into trunk. This allows for either pre- or post-merge code review process.

You are always asked by SalsaFlow what to do next once the code review request is created. Don't be afraid and simply answer all the questions it asks.

## Finishing a Story ##

The command line tool does not really dictate what it means to finish a story. There is no command for that. You can, however, mark the story as implemented, which is usually just a signal for the reviewer that they can close the review request once reviewed, i.e. you are not going to be adding any more commits to the story. You will be prompted during `review post` whether to mark the story as implemented or not.

# Releases #

This subsection describes how to handle releases.

## Versioning ##

Every release is associated with certain version string. This version string is being stored in the project repository. They way it is stored and retrieved depends on the project type and it can be configured using custom scripts.

## Starting a Release ##

`release start` can be used to start a new release. This means that a new release branch is cut off the trunk branch and the version string on the trunk branch is set to the version string of the future release. SalsaFlow also uses various version suffixes to distinguish the branches/environments.

So,

```
--- version 1.2.0-dev --- { trunk }
```

becomes

```
--- version 1.2.0-dev --- + --- version 1.3.0-dev --- { trunk }
                       \
                        + --- version 1.2.0-qa ---- { release }
```

after calling `salsaflow release start`.

`release start` auto-increments the version number when not told which one to use next. Incrementing a version number means that the patch part is reset to 0 and the minor part is incremented.

## Staging a Release ##

Staging a release means that the stories associated with the given release are tested and the release can be staged for (client) acceptance. During staging process, the staging branch is reset to point to the release branch, the release branch is deleted, a new version string is bumped into the staging branch and the staging branch is pushed to the remote repository to potentially trigger deployment to the staging environment.

So,

```
--- v: 1.2.0-dev --- + --- v: 1.3.0-dev --- { trunk }
                  \
                   + --- v: 1.2.0-qa --- { release }
```

becomes

```
--- v: 1.2.0-dev --- + --- v: 1.3.0-dev --- { trunk }
                  \
                   + --- v: 1.2.0-qa --- +
                                          \
                                           + --- v: 1.2.0-stage --- { stage }
```

after calling `review stage`.

## Finding an Issue in a Release ##

In case there is an issue that needs to be fixed on either the release or the staging branch, remember to always fix the issue on trunk first. Then you need to cherry-pick the fix onto other affected branches, which will be either the release branch or the staging branch.

## Deploying or Releasing the Release ##

`release deploy` does a pretty simple thing. It makes sure that the release is accepted by the client,
then resets the production branch to point to the staging branch, bumps the version string, tags the production branch with the right release tag and pushes everything.

So,

```
--- v: 1.2.0-dev --- + --- v: 1.3.0-dev --- { trunk }
                  \
                   + --- v: 1.2.0-qa --- +
                                          \
                                           + --- v: 1.2.0-stage --- { stage }
```

becomes

```
--- v: 1.2.0-dev --- + --- v: 1.3.0-dev --- { trunk }
                  \
                   + --- v: 1.2.0-qa --- +
                                          \
                                           + --- v: 1.2.0-stage --- { stage }
                                                                 \
                                                                  + --- v: 1.2.0 --- { tag: v1.2.0, master}
```

after calling `release deploy`.

## Hotfixes ##
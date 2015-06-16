# Modelling the World #

SalsaFlow workflow is based on the idea that there are stories (or issues, or tickets, call these animals whatever you want) that people are working on to implement what is to be implemented.

These stories are then from time to time grouped into releases that can be, well, released and deployed. You need to make the client happy, right?

Anyway, on this page we describe a high-level overview of the development workflow. We mention various 3rd party services such as the issue tracker and the code review tool without giving too many details. That is because it actually depends on what module (= what issue tracker and what code review tool) you are using. Check the [modules](https://github.com/salsaflow/salsaflow/wiki/SalsaFlow-Modules) section for more details.

# Stories #

This subsection describes how to implement the stories listed in the issue tracker.

## Starting a Story ##

So, let's say that someone created a story in the issue tracker. Once such a story is there, people can call `salsaflow story start` to start working on the chosen story. This command asks a few questions and then it assigns you to the story and marks the story as started in the issue tracker. It will also create a feature branch for you unless you explicitly tell it not to.

## Posting a Code Review Request ##

Code review is a compulsory step in the development process right now. You cannot disable it. So, once your story is finished, you are expected to post a review request for your changes with `salsaflow review post`.

Well, it's not all that simple, but it's pretty reasonable.

SalsaFlow is a bit opinionated about how to do code review. It's commit based, which means that you will be creating a review request for every commit you created. There are a few basic ways how to post code review with SalsaFlow, not counting all the command flags:

1. `salsaflow review post -parent=BRANCH` will take all commits from the tip of the current branch up to `BRANCH` and create a review request for every commit in this range.
2. `salsaflow review post REFERENCE` will create a review request for `REFERENCE`.
3. `salsaflow review post` will create a review request for `HEAD`, i.e. the tip of the current branch.

See the command help for `review post` for all the flags available. The following flags will be, however, needed in any case:

* `-update` can be used to update an existing review request before the code is pushed to the remote repository or merged to trunk. Use this flag only when you are able to amend the commit associated with the review request that is being updated. Post this amended commit when using `-update`, never post a new commit that you created to fix some issues after pushing to the remote repository. For this you should use the flag mentioned next.
* `-fixes` is to be used to fix issues when the code has already been pushed upstream and it is not possible to amend changes in place. This creates a new review request that is linked to the one specified using this flag. This flag will be most probably used to fix code review issues when doing post-commit (post-merge) code review.

### Commit Message Tags ###

Now, for a commit to be compatible with SalsaFlow, it must fulfil some requirements. Namely, there must be some special tags present in every commit message:

* `Change-Id` tag is automatically inserted by a `commit-msg` hook that is bundled with SalsaFlow and installed transparently, not need to care about this. Change ID is just being used to be able to recognise when a commit is cherry-picked. In that case the commit hash changes, but change ID doesn't.
* `Story-Id` tag must be inserted into the commit message to pair it with a story in the issue tracker. Every commit must contain this tag with a valid story ID. `unassigned` is a special valid tag value, but don't use it too often, please.

Now, to explain why this is being mentioned here. `review post` is checking for `Story-Id` tag and if it is not present in the commit message, it fetches stories from the issue tracker and asks the user to choose what story to assign the commit to. SalsaFlow then amends the commit message to include the right `Story-Id` tag. Only after all relevant commits are accompanied with a valid story ID are the review requests created.

### To Merge or Not to Merge ###

`review post` can but does not have to do any git manipulation except the fact that it rewrites the commit messages from time to time. This means that the changes staged in the code review tool does not have to be merged and/or pushed. This makes it possible to do either pre-commit (or rather pre-merge) or post-commit (or post-merge) review, i.e. the changes are reviewed before merging into trunk.

You are always asked by SalsaFlow what to do next once the code review request is created. Don't be afraid and simply answer all the questions it asks.

## Finishing a Story ##

The command line tool does not really dictate what it means to finish a story. There is no command for it. This step happens more in the code review tool and the issue tracker, and that is where it should be implemented, for example by using webhooks.

An exemplar scenario can be that when all story commits for the given story are reviewed, the story is passed on to the QA department, which then tests the implementation and either returns the story or passes it on for deployment/client acceptance.

But in any case, the command line tool is not handling this step.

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

## Deploying or Releasing the Release ##

Even though `release stage` effectively closes the release branch, it does not close the release. `release deploy` can be used to close the stories in the issue tracker and reset the production branch to point to git tag of your choice. The production branch is then pushed to the remote repository to potentially trigger deployment to the production.

So,

```
--- v: 1.2.0-dev --- + --- v: 1.3.0-dev --- { trunk }
                  \
                   + --- (...) --- v: 1.2.0-stage --- { stage }
                                                   \
                                                    + --- v: 1.2.0 --- { tag: v1.2.0, master }
```

becomes

```
-- v: 1.2.0 -- + -- v: 1.3.0 -------------------------------- + -- v: 1.4.0 -- { trunk }
                \                                              \
                 + -- v: 1.2.0 -- { tag: v1.2.0, master }       + -- v: 1.3.0 -- { tag: v1.3.0, stage }
```

after calling `release deploy`.

It is not possible deploy a tag that has not been accepted by the client yet, unless you force that explicitly using a command line flag.

## Hotfixes ##
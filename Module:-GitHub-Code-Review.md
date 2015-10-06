It is possible to use GitHub for post-merge code review. Just choose `salsaflow.modules.codereview.github` as the code review module.

The review process is not the typical GitHub one since this module implements the review process by using special review issues instead of pull requests. The module works in this way so that we don't need to group the commits for the given story on a single git branch and do pre-merge review.

## GitHub Review Issues ##

This module creates special issues (labeled `review` by default) which contain links to the commits to be reviewed. There is a checklist in the issue body that can be used to label the commits as reviewed. The reviewer is supposed to close the review issue to mark the commits as reviewed.

So, when `review post` is run, the selected commits are grouped by the `Story-Id` tag. The process can be described in the following way:

```
for every Story-Id group:
    if review issue for the given Story-Id exists:
        add the commits to the issue
        add a comment to the issue to trigger notifications
    otherwise:
        create a new story review issue linking the relevant commits

for every unassigned commit:
    if -fixes flag is specified:
        add the commit to the specified issue (specified by issue number)
        add a comment to the issue to trigger notifications
    otherwise:
        create a new commit review issue linking the relevant commit
```

### Code Review Process ###

The review issue description contains a checklist containing all commits associated with the given issue, be it a story or a commit review issue. There are two possible review workflow depending on whether the background daemon as mentioned below is being used.

#### Daemon Not Being Used ####

The review process is following:

1. Open an unchecked commit from the commit checklist.
2. Use the inline comments for the commit to ask the commit author to fix issues.
3. Once all found issues are fixed, mark the commit as checked in the commit checklist.
4. Once all commits in the checklist are checked, close the review issue.

In this workflow it is a bit more difficult to keep track of what needs to be fixed since the information is scattered across multiple emails sent by GitHub to the commit author. This is improved in the other workflow, which is following.

#### Daemon Being Used ####

The review process is following:

1. Open an unchecked commit from the commit checklist.
2. In case there is an issue found, use `!mustfix` to open a review blocker. See the daemon section at the bottom to understand how `!mustfix` works.
3. Once the review is done for the given commit, check the commit in the checklist. This doesn't mean that the commit is accepted in this case, but merely that it has been reviewed. The open issues are listed in the review blocker checklist.
4. Once a review blocker is fixed, it is checked in the blocker list by the commit author. The reviewer will review the commit fixing the blocker and in case there are still issues, they can open additional review blockers.
4. Once all commits are reviewed and all review blockers fixed, close the review issue.

#### Review Process Caveats ###

Be careful when checking a checklist item on GitHub. When you do that, the issue description is saved on the server as you see it. That means that any modifications done between you loading the page and checking the item are lost. This is a bug that is probably not going to be fixes any time soon. So please, **always reload the review issue page before checking a checklist item!**

### Review Milestones ###

SalsaFlow creates a special review milestone for every release during `release start` and closes the milestone during `release stage`. All review issues being created are then assigned into these milestones.

To find the right milestone for the given set of commits, the algorithm is as follows:

1. Get the most recent commit in the group.
2. Read the version string as stored at the chosen commit.
3. Use that version string to get the right milestone.

This algorithm is the best we can do, but it's not optimal. When creating review issues for a release that is already started (that should not be happening too often, though), the trunk version string will be used, even though you probably want to use the release branch version. This depends largely on when you started you story branch and other conditions, but in general it is good to check that the review issue being created is really assigned to the right milestone.

## SalsaFlow Daemon ##

It is possible to use a [daemon](https://github.com/salsaflow/salsaflow-daemon) that is able to react to various GitHub events associated with review issues, particularly

* it marks relevant stories as reviewed when a review issue is closed, and
* it processes `!mustfix` keywords in commit comments.

### Review Blockers ###

When the daemon detects a commit comment containing a line looking like

```
!mustfix This is totally broken
```

it will open a review blocker for the review issue that the commit is associated with. The `!mustfix` keyword must be on a standalone line, at the beginning of the line. The rest of the line following the keyword is used as the review blocker description and it is inserted into the review blocker list in the review issue description.
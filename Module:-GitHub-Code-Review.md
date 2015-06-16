It is possible to use GitHub for code reviews by specifying

```yaml
code_review_tool: "github"
```

in the local configuration file. That is all that must be specified.

The review process is not the typical GitHub one since this module implements the review process by using special review issues instead of pull requests. The module works in this way so that we don't need to group the commits for the given story on a single git branch and do pre-merge review.

## GitHub Review Issues ##

This module creates special issues (labeled `review` by default) which contain links to the commits to be reviewed. There is a checklist in the issue body that can be used to label the commits as reviewed. The reviewer is supposed to close the review issue to mark the commits as reviewed.

Unlike the Review Board module, this module is not entirely commit-based. It doesn't create a review issue for every commit, but rather for every story or for every unassigned commit (the commit not assigned to any story).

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

### Review Milestones ###

SalsaFlow creates a special review milestone for every release during `release start` and closes the milestone during `release stage`. All review issues being created are then assigned into these milestones.

To find the right milestone for the given set of commits, the algorithm is as follows:

1. Get the most recent commit in the group.
2. Read the version string as stored at the chosen commit.
3. Use that version string to get the right milestone.

This algorithm is the best we can do, but it's not optimal. When creating review issues for a release that is already started (that should not be happening too often, though), the trunk version string will be used, even though you probably want to use the release branch version. This depends largely on when you started you story branch and other conditions, but in general it is good to check that the review issue being created is really assigned to the right milestone.
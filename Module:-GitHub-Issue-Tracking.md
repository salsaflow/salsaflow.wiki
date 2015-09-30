**This is just a proposal, the module has not been implemented yet.**

The issue tracking module available as `salsaflow.modules.issuetracking.github` can be used to integrate SalsaFlow with GitHub Issues.

## Workflow ##

This section specifies how to represent the abstract story states SalsaFlow uses.

### Stories ###

All GitHub issues that this module works with must be labeled with a special story label that distinguishes them from other issues created for that repository, e.g. review issues. By default this label is simply `story`.

```
Abstract State    | GitHub Issue State
------------------+---------------------------
Approved          | label:approved
Being Implemented | label:"being implemented"
                  |   (label:approved removed when running `story start`)
                  |   (label:"being implemented" added when running `story start`)
Implemented       | label:implemented
                  |   (label:started removed when running `review post`)
                  |   (label:implemented added when running `review post`)
Reviewed          | label:reviewed
                  |   (label:implemented removed by the daemon)
                  |   (label:reviewed added by the daemon)
Passed Testing    | label:"passed testing"
                  |   (label added manually by the QA team)
Failed Testing    | label:"failed testing"
                  |   (label added manually by the QA team)
                  |   (then moved to Being Implemented by the daemon)
Staged            | label:staged
                  |   (label:reviewed removed when running `release stage`)
                  |   (label:"passed testing" removed when running `release stage`)
Accepted          | state:closed
                  |   (state set by the client)
                  |   (label:staged removed by the daemon)
Rejected          | label:rejected
                  |   (label added by the client)
                  |   (label:staged removed by the daemon)
```

#### Code Review ####

It could make sense to use the same GitHub issue to both specify the story and handle the code review process. On the other hand, having the issues separated (into story issues and review issues) makes it possible to later implement some tweaks to the process, e.g. post-release code review. Some projects don't manage to close all review requests before the release needs to be closed. Having standalone review issues makes it possible to close the story issue while leaving the review issue open for later. This should not be used often, but occasionally these is need for this.

### Releases ###

Every story issue should be assigned to a milestone. That is how issues are grouped into releases. No magic here. Relevant stories are assigned to a milestone during `release start` and the milestone is closed during `release deploy`.
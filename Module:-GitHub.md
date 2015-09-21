**This is just a proposal, the module has not been implemented yet.**

The issue tracking module available as `salsaflow.modules.issuetracking.github` can be used to integrate SalsaFlow with GitHub Issues.

## Workflow ##

This section specifies how to represent the abstract story states SalsaFlow uses.

### Stories ###

```
Abstract State    | GitHub Issue State
------------------+---------------------------
Approved          | label:approved
Being Implemented | label:started
                  |   (label:approved removed when running `story start`)
                  |   (label:started added when running `story start`)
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

### Releases ###
**This is just a proposal, the module has not been implemented yet.**

The issue tracking module available as `salsaflow.modules.issuetracking.github` can be used to integrate SalsaFlow with GitHub Issues.

## Workflow ##

This section specifies how to represent the abstract story states SalsaFlow uses.

### Stories ###

```
Abstract State    | GitHub Issue State
------------------+---------------------------
Approved          | state:unstarted
Being Implemented | state:started
                  |   (state set by running `story start`)
Implemented       | state:finished
                  |   (state set optionally when running `review post`)
Reviewed          | state:finished label:reviewed
                  |   (label:reviewed added by a daemon usually)
Passed Testing    | state:finished label:reviewed,qa+
                  |   (label:qa+ added manually by the QA team)
Failed Testing    | state:finished label:reviewed,qa-
                  |   (label:qa- added manually by the QA team)
                  |   (then moved to Being Implemented by the daemon)
Staged            | state:delivered
                  |   (state set by running `release stage`)
Accepted          | state:accepted
                  |   (state set by the client)
Rejected          | state:rejected
                  |   (state set by the client)
                  |   (workflow labels removed by the daemon)
```

### Releases ###
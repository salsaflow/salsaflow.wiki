**This module is obsolete, deleted, no longer in use.**

The issue tracker module available as `sprintly` can be used to integrate SalsaFlow with [Sprintly](https://sprint.ly). See the SalsaFlow README page for the SalsaFlow version you are using to learn how to enable it and set it up.

## Workflow ##

This section focuses on the details important for understanding how SalsaFlow interacts with Sprintly. Check the overall SalsaFlow [workflow](https://github.com/salsaflow/salsaflow/wiki/SalsaFlow-Workflow) to understand how these details fit into the big picture.

### Items ###

Let's start with a clear overview of the abstract states that every story must go through and how these states are actually implemented in Pivotal Tracker:

```
Abstract State    | Sprintly Item State
------------------+---------------------------
Approved          | state:backlog
Being Implemented | state:in-progress
                  |   (state set by running `story start`)
Implemented       | state:in-progress tag:implemented
                  |   (tag:implemented added manually by the developer)
Reviewed          | state:in-progress tag:reviewed
                  |   (tag:implemented removed by the daemon)
                  |   (tag:reviewed added by the daemon)
Passed Testing    | state:in-progress tag:reviewed,qa+
                  |   (tag:qa+ added manually by the QA team)
                  |   (then moved to Tested by the daemon)
Failed Testing    | state:in-progress tag:reviewed,qa-
                  |   (tag:qa- added manually by the QA team)
                  |   (then moved to Being Implemented by the daemon)
Tested            | state:completed
                  |   (set by the daemon, transition from Passed Testing)
Staged            | state:completed
                  |   (ping the deploy API?)
                  |   (add a tag or something?)
Accepted          | state:accepted
                  |   (state set by the client)
Rejected          | state:???
```

Now, some useful comments follow to make the situation more clear:

* TBD

**Note:** The code review and testing can be actually done in parallel, although it's not apparent from the sequence of abstract states. The implementation allows that, though.

#### Code Review Links ####

Item annotations are being used to keep track of the review request states. Every time an activity is detected in the code review tool, an activity annotation is added. It is the task of the daemon to evaluate all the activity records and decide what the state is and what action to carry out.

### Releases ###

Items are associated with a release by being labeled with `release-x.y.z` where `x.y.z` represents the release version string. You can either tag items manually to ensure they go into the specified release, or run `release start`, which appends the tag to all items that modified trunk since the previous release automatically.

To be able to execute `release stage`, all associated items must be **Tested**. When this command is executed successfully, the Deploys API is visited to announce the deployment to the staging environment.

To be able to execute `release deploy`, all associated stories must be **Accepted**. When this command is executed successfully, the Deploys API is visited to announce the deployment to the production environment.

### TBD ###

* How do we handle blocked stories, particularly considering the release commands?
The issue tracker module available as `pivotal_tracker` can be used to integrate SalsaFlow with Pivotal Tracker. See the SalsaFlow README page for the SalsaFlow version you are using to learn how to enable it and set it up.

## Workflow ##

This section focuses on the details important for understanding how SalsaFlow interacts with Pivotal Tracker. Check the overall SalsaFlow [workflow](https://github.com/salsaflow/salsaflow/wiki/SalsaFlow-Workflow) to understand how these details fit into the big picture.

### Stories ###

Let's start with a clear overview of the abstract states that every story must go through and how these states are actually implemented in Pivotal Tracker:

```
Abstract State    | Pivotal Tracker Story State
------------------+---------------------------
Approved          | state:unstarted
Being Implemented | state:started
                  |   (state set by running `story start`)
Implemented       | state:started label:implemented
                  |   (label:implemented added manually by the developer)
Reviewed          | state:started label:reviewed
                  |   (label:implemented removed by the daemon)
                  |   (label:reviewed added by the daemon)
Passed Testing    | state:started label:reviewed,qa+
                  |   (label:qa+ added manually by the QA team)
                  |   (then moved to Tested by the daemon)
Failed Testing    | state:started label:reviewed,qa-
                  |   (label:qa- added manually by the QA team)
                  |   (then moved to Being Implemented by the daemon)
Tested            | state:finished
                  |   (set by the daemon, transition from Passed Testing)
Staged            | state:delivered
                  |   (state set by running `release stage`)
Accepted          | state:accepted
                  |   (state set by the client)
Rejected          | state:rejected
                  |   (state set by the client)
                  |   (developer moves into Being Implemented by restarting)
```

Now, some useful comments follow to make the situation more clear:

* `story start` lists the stories that are _unstarted_. Once a story is picked up by the developer, it is moved into _started_, which corresponds to **Being Implemented** abstract state.
* The **Implemented** state is represented by a story label, `implemented`, that is supposed to be inserted manually by the developer once the story is implemented, i.e. finished from the developer's point of view, but not reviewed nor verified.
* When all review requests are accepted and the story is **Implemented**, another label, `reviewed`, is added to the story, thus moving it into **Reviewed**. A background server-side process takes care of this.
* Once a story is verified by the QA team, the story is supposed to be labeled with `qa+`, thus marking it ready to be marked as **Tested**. In case the story fails testing, `qa-` is to be added together with a comment explaining the reason behind rejecting the story. The background server-side process will take care of deleting both `qa-` and `reviewed` to move the story back into **Being Implemented**.
* In case the story is labeled with both `reviewed` and `qa+`, the background daemon will delete these labels and move the story into _finished_, which represents the **Tested** abstract state.
* `release stage` moves the relevant stories into _delivered_, which corresponds to the **Staged** abstract state. The command will succeed only if all relevant stories are **Tested**, naturally.
* In case the story is moved to _accepted_ by the client, the story is simply, well, **Accepted**.
* On the other hand, in case the story is moved into _rejected_ (or **Rejected**), the story stays in that state until restarted manually by the developer, which effectively moves it back into **Being Implemented**.

**Note:** The code review and testing can be actually done in parallel, although it's not apparent from the sequence of abstract states. The implementation allows that, though.

#### Code Review Links ####

The story description is being used by the daemon to keep the links to the code review requests associated with the given story. Please do not modify this links section in the description manually. You will definitely recognise the links section when you see it.

### Releases ###

Stories are associated with a release by being labeled with `release-x.y.z` where `x.y.z` represents the release version string. You can either label stories manually to ensure they go into the specified release, or run `release start`, which appends the label to all stories that modified trunk since the previous release automatically.

To be able to execute `release stage`, all associated stories must be **Tested**.

To be able to execute `release deploy`, all associated stories must be **Accepted**.
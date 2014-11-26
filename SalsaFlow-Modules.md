# About Modules #

All 3rd party integrations (API calls and checks) are implemented using so-called _modules_. These are nothing more than Go packages that are linked into the resulting executable and activated on demand depending on the local configuration file.

These modules take care of all service-specific functionality, which is not only API calls, but also checks whether particular release can be staged and so on. To make the long story short, every module is just a Go interface containing the methods that SalsaFlow needs to be able to operate.

## Module Types ##

There are a few modules that you need to specify to be able to use SalsaFlow. What you are basically doing is telling SalsaFlow what implementation to use for the given interface.

Right now there are the following module types available and required to be configured:

* `issue_tracker` (supported implementations: `jira`)
* `code_review_tool` (supported implementations: `review_board`)

Anything implementing the given interface can be linked into SalsaFlow and used for the given module type. If your favourite issue tracker is not supported yet, feel free to implement the relevant interface and contribute!

## Supported Modules ##

In this subsection we list the supported modules together with the additional configuration that is necessary to make them work.

### Type: Issue Tracker ###

The issue tracker module represents, guess what, the issue tracker the project is using. The relevant interface can be found in `modules/common/issue_tracker.go`.

#### JIRA ####

Implemented in `modules/jira`.

To activate this module, put the following config into the **local** configuration file:

```yaml
issue_tracker: "jira"
jira:
  server_url: "https://jira.example.com"
  project_key: "SF"
```

where

* `server_url` is the URL that can be used to access JIRA, and
* `project_key` is the JIRA project key that the repository is associated with.

The **global** configuration file must then contain the following additional config:

```yaml
jira:
  credentials:
    - server_prefix: jira.example.com
      username: "username"
      password: "secret"
```

where

* `server_prefix` is being used to bind credentials to JIRA instance.
   The URL scheme is not being used for matching, hence `jira.example.com`.
   You can specify multiple records, the longest match wins.
* `username` is the JIRA username to be used for the given JIRA instance, and
* `password` is the JIRA password to be used for the given JIRA instance.

As apparent from the example, there can be multiple server records in the file.

### Type: Code Review Tool ###

The code review module represents the code review tool the project is using. The relevant interface can be found in `modules/common/code_review_tool.go`.

#### Review Board ####

Implemented in `modules/reviewboard`.

To activate this module, put the following config into the **local** configuration file:

```yaml
code_review_tool: "review_board"
review_board:
  server_url: "https://review.example.com"
```

where

* `server_url` is the URL that can be used to access Review Board.
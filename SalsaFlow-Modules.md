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

#### JIRA ####

### Type: Code Review Tool ###

#### Review Board ####

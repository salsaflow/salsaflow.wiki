# About Modules #

All 3rd party integrations (API calls and checks) are implemented using so-called _modules_. These are nothing more than Go packages that are linked into the resulting executable and activated on demand depending on the local configuration file.

## Module Types ##

There are a few modules that you need to specify to be able to use SalsaFlow. What you are basically doing is telling SalsaFlow what implementation to use for the given interface.

Right now there are the following module types available and required to be configured:

* `issue_tracker` (supported implementations: `jira`)
* `code_review_tool` (supported implementations: `review_board`)
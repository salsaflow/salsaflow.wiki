# About SalsaFlow #

First of all, SalsaFlow is a command line utility that can be used by software developers to handle the boring parts of the development process. It simply tries to make the life of a developer easier wherever possible.

However, SalsaFlow is not only a command line utility, it also embodies a software development workflow. Since the command line tool communicates with multiple services (e.g. the issue tracker, the code review tool), these interactions must be specified and implemented as well and there is no other way than to do this in an opinionated way. SalsaFlow is modular, though, so there is nothing preventing people from coming up with their own opinions (and SalsaFlow modules).

# Branching Model #

Version control is one of the most important aspects of every development workflow. You always have to choose what branching model to follow.

In case of SalsaFlow, it is [Trunk Based Development](http://paulhammant.com/2013/04/05/what-is-trunk-based-development/) (or **TBD** for short). Don't even try to read further unless you understand what TBD is about. Although SalsaFlow is doing quite a bit more than just calling Git, the Git workflow is at the core of almost all SalsaFlow commands.

In case you are interested in how Facebook does things, you can watch Chuck Rossi giving a very interesting talk at [InfoQ](http://www.infoq.com/presentations/Facebook-Release-Process).

Git interactions are not really pulled out into a module right now, this part is hard-coded in SalsaFlow for now so there is no way how to use some other VCS or branching model. Sorry.

# Integrations #

SalsaFlow is not only calling Git commands, it also interacts with various 3rd party services. These integrations are implemented as [modules](https://github.com/salsaflow/salsaflow/wiki/Modules). Since SalsaFlow is written in Go, all available modules are always compiled and linked into the executable, but only one module for every kind of integration is instantiated at a time depending on the local configuration file.

# SalsaFlow Workflow #

To learn more about how to actually use SalsaFlow to develop software, check [SalsaFlow Workflow](https://github.com/salsaflow/salsaflow/wiki/Salsaflow-Workflow).
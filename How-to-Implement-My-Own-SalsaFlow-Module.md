## Introduction ##

SalsaFlow was architected in a way that makes it very simple to add integrations with various 3rd party services. All interactions with these services are encapsulated in what we call a *module*.

There are 3 module types as of now:

* issue tracking modules (e.g. Pivotal Tracker),
* code review modules (e.g. GitHub review issues), and
* release notes modules (e.g. GitHub Releases).

## Implementing a New Module ##

Each of these module types is represented by a Go interface. So, adding a new module of the chosen type is as simple as implement the given interface (that can be found in `modules/common` package) and registering the module with SalsaFlow by adding it to the module list in `modules/loader_modules.go`.

## Registering a New Module ##

As apparent, there is no run time plugin architecture. In case you add a new module, you need to re-compile SalsaFlow for the module to be included. This may change in the future.
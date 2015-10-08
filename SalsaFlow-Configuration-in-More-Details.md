This article adds more insight into how SalsaFlow handles configuration. Configuration from the user's perspective is explained in the [README](https://github.com/salsaflow/salsaflow/blob/develop/README.md), so make sure you read it first. This article goes into more implementation details.

## Configuration Specifications ##

When any package needs to load configuration, it should call `Load()` method from `config/loader`. The only argument to the function is a specification that basically tells the loader how to find, unmarshal and validate the configuration, and in case the configuration is somehow broken, how to prompt the user to insert the information required.

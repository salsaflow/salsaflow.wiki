This article adds more insight into how SalsaFlow handles configuration. Configuration from the user's perspective is explained in the [README](https://github.com/salsaflow/salsaflow/blob/develop/README.md), so make sure you read it first. This article goes into more implementation details.

## Configuration Specifications ##

When any package needs to load configuration, it should call `Load()` method from `config/loader`. The only argument to the function is a specification that basically tells the loader how to find, unmarshal and validate the configuration, and in case the configuration is somehow broken, how to prompt the user to insert the information required.

The spec has two methods among others, `GlobalConfig()` and `LocalConfig()`, which both return a `ConfigContainer`. These containers represent the logic specific to either the global or local configuration file. When one of these functions returns `nil`, it means the the spec is not interested in the configuration file of the given type and the loading procedure is skipped.

### How to Find ###

Every spec specifies a configuration key, which is usually equal to the module ID in case the spec is associated with a module. This key is used to look up the associated configuration section in the right configuration file. In case the section is found, the content is used when unmarshalling the section.

### How to Unmarshal ###

By default the loader will use the spec object itself for unmarshalling, i.e. it will fill the spec object itself with the data as found in the configuration section for the given key. The spec can

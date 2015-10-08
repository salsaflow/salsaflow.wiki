This article adds more insight into how SalsaFlow handles configuration. Configuration from the user's perspective is explained in the [README](https://github.com/salsaflow/salsaflow/blob/develop/README.md), so make sure you read it first. This article goes into more implementation details.

## Configuration Specifications ##

When any package needs to load configuration, it should call `Load()` method from `config/loader`. The only argument to the function is a specification that basically tells the loader how to find, unmarshal and validate the configuration, and in case the configuration is somehow broken, how to prompt the user to insert the information required.

The spec has two methods among others, `GlobalConfig()` and `LocalConfig()`, which both return a `ConfigContainer`. These containers represent the logic specific to either the global or local configuration file. When one of these functions returns `nil`, it means the the spec is not interested in the configuration file of the given type and the loading procedure is skipped for that particular configuration file.

You can check e.g. the [GitHub Issues](https://github.com/salsaflow/salsaflow/blob/develop/modules/issue_tracking/github/config.go) module config and see how things are done there when reading this document.

### How to Find ###

Every spec specifies a configuration key, which is usually equal to the module ID in case the spec is associated with a module. This key is used to look up the associated configuration section in the right configuration file. In case the section is found, the content is used when unmarshalling the section.

### How to Unmarshal ###

By default the loader will use the `ConfigContainer` object itself for unmarshalling, i.e. it will fill the object itself with the data as found in the configuration section for the given key. The container can, though, implement `Unmarshaller` interface to implement some custom logic.

### How to Validate ###

After unmarshalling, the config container is validated. That by default means that all public fields have to set to a non-zero value. This procedure can be again customized by implementing `Validator` interface.

### But the Data is Broken! ###

In case the section for the given key is missing or is invalid, the loader uses another method from the config container, `PromptUserForConfig`, which is expected to prompt the user for necessary data and fill the config container itself. The loader then takes care of marshalling the container and storing it in the given configuration file.

### How to Marshal ###

The loader by default just takes the config container and marshals it and stores the result in the configuration section for the given config key. Marshalling can be again customized by implementing `Marshaller` interface for the given config container.

### Modules ###

When handling modules, the loader also sets the active module ID for the given module kind when storing the configuration section in the configuration file.

## Configuration Generation ##

The same configuration specs are actually used for both bootstrapping when calling `repo bootstrap` and configuration loading when other commands are being executed. The only difference is that it is only possible to generate local configuration during `repo bootstrap`, in other words, when the local configuration is not valid or incomplete, the user will be prompted during `repo bootstrap`, but an error will be returned when some other command is executed. The loading works like that so that SF is not modifying the local configuration file automatically but rather requires the user to go to fix it manually so that it is not that easy to forget to commit the new configuration file.

The same limitation **does not** apply to the global configuration file, so the user will be prompted for let's say the GitHub token in case it is needed during `review post` and it is not set yet.
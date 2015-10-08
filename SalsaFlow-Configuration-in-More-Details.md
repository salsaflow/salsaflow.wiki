SalsaFlow is using two configuration files to assemble the complete configuration:

1. The global configuration file, and
2. the local configuration file.

## Global Configuration ##

The global configuration file usually resides in `$HOME/.salsaflow.json` unless the path is not specified explicitly by using `-config` command line flag when running SalsaFlow. The file contains the user-wide configuration, i.e. the configuration not specific to any particular project. What we are talking about here are mostly authentication data, like API tokens and such.

## Local Configuration ##

The local configuration file resides in `$REPOSITORY_ROOT/.salsaflow/config.json`. This file contains the configuration that is specific for that particular repository (and project), e.g. the names of the core git branches, but also what modules are being used for that particular repository and their associated configuration.

## Bootstrapping a Repository for SalsaFlow ##
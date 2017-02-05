# Overview
In this page, we draft out the direction in which we want to go in each of the features we will build for webpack-cli. 
This document will serve to guide us through the feature building.

# Initial draft for tasks definition.

# Compiler cli
Goal: Have the current compiler cli options in the webpack-cli repo, living together with the new features.

## Next steps
* Write tests.
* Add documentation in webpack.js.org

## Transformations: 
Goal: Read a given JS file, parse into AST, run transformations, write again into JS.

## Next steps
* [Non-Coding] Write them in a FP approach, so they can be used by init and migrate
* Add documentation in webpack.js.org
* Write tests
* Integrate it on the CLI
* Require the configs to migrate for the transformations.

# Schema
Goal: Have a defined schema for webpack 1 and 2, that allows the init and migrate features to build the config.

## Next steps
* Define schema of Webpack 1
* Define schema of Webpack 2
* Define schema for config settings to be used in init

# Init
Goal: Get user's answers, read predefined ASTs for settings, write JS

## Next steps
* [Non-Coding] Define best practices for setups
* [Non-Coding] Each setup added, need to have its comments to explain it
* [Non-Coding] Define approach to allow frameworks to plug in their init settings to the cli
* Write ASTs that will be transformed into code
* If a config file is already existing in the given path, the init command should prompt the user if they want to overwrite the current config, or to specify a new filename for the config file.
* Add documentation in webpack.js.org

# Testing
* Write tests for current existing code.


# High level overview of features and dependencies

```asciidoc
                                       Webpack-Cli
    Webpack                     +-------------------------------------------------------------------------------------------------+
+------------------------+      |                                                                                                 |
|                        |      |                                                                                                 |
|     +---------+        |      |                                        +---------+            +---------+                       |
|     | Schema  |        |      |         Shared Code->                  |  Parser +--+         |  Utils  +--------------+        |
|     +---------+        +------+                                        +---+-----+  |         +-+------++              |        |
|                        |      |                                            |        |           |      |               |        |
|    +--------------+    |      |                                            |        |           |      |               |        |
|    |  Validation  |    |      |                                            |        +----------------+ |               |        |
|    +--------------+    |      |                                            |                    |    | |               |        |
|                        |      |         Main Features ->                   |     +---------+    |   ++-+--------+   +--+-----+  |
+------------------------+      |                                            +-----+ Migrage +----+   |   Init    |   |Compiler|  |
                                |                                                  +-+-------+        +-+--+------+   +--------+  |
                                |                                                    |                  |  |                      |
                                |                                 +------------------+   +--------------+  |                      |
                                |                                 |                      |                 |                      |
                                | +-------+              +--------+---------+       +----+---+    +--------+-+                    |
                                | | Utils +--------------+  Transformations |       |Inquire |    | Generate |                    |
                                | +-------+              ++---+-------------+       +--------+    +--+-+----++                    |
                                |                         |   |                                      | |    |                     |
                                |                         |   |                                      | |    |                     |
                                |                         |   |                         +------------+ +----+--------------+      |
                                |          +---------+----+---+--+                      | basicSetup | || frameworkSetup   |      |
                                |          | Loaders |   |Plugins|                      +------------+ |-------------------+      |
                                |          +---------+   +-------+                             +----------+                       |
                                |                                                              | envSetup |                       |
                                |                                                              +----------+                       |
                                |                                                                                                 |
                                |                                                                                                 |
                                +-------------------------------------------------------------------------------------------------+
```
Source of diagram: http://asciiflow.com/#0B0GSsVdGpyRiVFE2c1dqSjZiYUk


# Feedback from users

https://github.com/webpack/webpack-cli/issues/38

> "it were good when you can summarize the effective used configuration in a human readable manner."

* **Action:** Request the user for more information to understand what he meant

> "Some configuration keys in the webpack config are only for CLI. Like devServer, stats etc. This can be really confusing to. Maybe this could be a documentation improvement."

* **Action:** Read and understand this better. How the new cli will affect the webpack settings? Does it make sense to place the CLI settings of the config in a separate key?

> "The native webpack CLI command should really implement a way to output how much time the different loaders/plugins/resolvers have consumed This is fundamental to understand, especially before you can find bottlenecks and build up a good and fast development environment."

* **Action:** Plan for a milestone.

## Most requested feature:
* cli-doctor: Add a help cli that explains in user language what each stuff is doing. 
* >"You should use this if... and ... and ... - not use this if...". "
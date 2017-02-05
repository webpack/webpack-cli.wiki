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
GoalL Get user's answers, read predefined ASTs for settings, write JS

## Next steps
* [Non-Coding] Define best practices for setups
* [Non-Coding] Each setup added, need to have its comments to explain it
* [Non-Coding] Define approach to allow frameworks to plug in their init settings to the cli
* Write ASTs that will be transformed into code
* If a config file is already existing in the given path, the init command should prompt the user if they want to overwrite the current config, or to specify a new filename for the config file.
* Add documentation in webpack.js.org

# Testing
* Write tests for current existing code.
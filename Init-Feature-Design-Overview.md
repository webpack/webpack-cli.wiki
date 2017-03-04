<img src="https://github.com/webpack/media/blob/master/logo/icon.png" align="left" height="80"></img>
<h1>Design Overview - Init</h1>


-----------

1. [Summary](#summary)
2. [Goals](#goals)
3. [Architecture](#architecture)
5. [Webpack-Addons]()
6. [Webpack-Addons-Package]()
7. [Future]()

---------
## Summary

This is the design overview for the `webpack --init` feature. It will provide with everything you need to know about how this feature is built up. 

## Goals

Creating a webpack configuration is hard. Boilerplates are often used to simplify workflows. The `init` feature aims to assist users to create new boilerplates easily. These boilerplates would then be used to start a project without having to hazzle with a brand new webpack configuration file. Default behaviour of creating a new project using the `init` feature is to get an `Inquirer prompt` with questions added through an addon, with prefix `webpack-addons`. A valid command would be `webpack-cli --init webpack-addons-ylvis`. The goal of having users create an addon that will determine the configuration file, is to allow flexibility of how the configuration file is built up, without the user having to deal with the complexity of it directly. 

The main intent for the `init` feature is to allow authors to create flexible webpack configuration files. Complex or not, the process of initiating a package should be a fluid process. This is why we chose to use [Inquirer](https://github.com/SBoudrias/Inquirer.js) that makes the process a better experience for beginners. For more agile developers, we are later planning to let users skip the `Inquirer` process if wanted. 

## Architecture

[![webpack-init.png](https://s22.postimg.org/ez381oklt/webpack_init.png)](https://postimg.org/image/nhco60r4d/)

</hr>
 
###### This is the the overview of the `init` feature, divided into what it roughly looks like. We will now go into how each major component is built up. 
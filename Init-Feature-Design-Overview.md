<img src="https://github.com/webpack/media/blob/master/logo/icon.png" align="left" height="80"></img>
<h1>Design Overview - Init</h1>


-----------

1. [Summary](#summary)
2. [Goals](#goals)
3. [Architecture](#architecture)
5. [Webpack-Addons](#webpack-addons)
6. [Webpack-Addons-Package](#webpack-addons-package)
7. [Future](#future)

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

### Initialize
--------
###### - Location: `lib/initalize.js`
###### - Architecture Integration: In-between `webpack-init` & `<Parser|PackageValidation>`
###### - Behaviour: `Shared`
###### - Circular: `false`
--------
This module is our starting point where we decide if we should reuse the parser multiple times or not. If the user doesn't provide packages supplied as arguments*, it will assume there is no packages. 

If there's packages to find, it will find one or more `addons` and pull the questions out from the addon. If the user doesn't specify an addon, we will only provide a basic prompt with our predefined `Inquirer questions`.

After running this module, we either run the parser module, or run the parser for each given package, after we've validated and installed the package. The parser will rerun as many times as it needs to build up an `Inquirer prompt`. When the user has answers the respective questions, we are building up a `webpackOptions` object based on the prompted questions, that will be used for `AST Transformations`, that later turns into a `webpack config`. 

</hr>

>There's two choices we are making in this module. Should we provide a basic webpack configuration file, or should we scaffold?

</hr>

_*webpack-cli --init webpack-addons-ylvis_

---------

> Note: This section is not relative to `Initialize` directly, but the architecture overview.

The great thing about this approach, is that `webpackOptions` gets gradually populated for each package, and that we have a compact source code, that is both flexible, and effective. Below is the advantages and disadvantages we get, regards to how we chose to design the scaffolding system.

#### Pros
 * Flexible
   - How we choose to scaffold is dynamic
 * Generalistic and broad
    - Allows us to cover both multiple `addons`, and a single `addon`
 * Circular
   - Catches errors for an `addon` quicker
   - Reusable for building up an `webpackOptions` and the `Inquirer-Prompt`

#### Cons
 
 * Circular
   - Errors are verbose and may be deep down the stack
 * Recursive
   - Initiating with multiple `addons` is slow
   - Unneeded work is done by the parser

</hr>

### npmPackagesExists

--------
###### - Location: `lib/utils/npm-packages-exists.js`
###### - Architecture Integration: `<PackageValidation>`
###### - Behaviour: `With Package`
###### - Circular: `false`
--------

Checks if a given package is prefixed right and in the correct format. If everything is OK, it will go to `lib/utils/resolve-packages` and install it. Assuming the package is installed and ready to be handled by our parser, it finds the module and sends it to our most important component, the parser.

</hr>

### Parser

--------
###### - Location: `lib/parser/index.js`
###### - Architecture Integration: `<Parser>`
###### - Behaviour: `Shared`
###### - Circular: `true`
--------

The parser is our overhead module for handling an addon. It makes sure to exit when we've recursed through all the packages and it will then output a webpack configuration file after the recursion is done. Along with this, `inquirer-prompt.js` is circular. On paper, it isn't circular at all, but in the word circular, we're meaning that parser will rerun `x` number of times(as recursion) before finishing. It's circular because we need to add the questions to our scaffolding application gradually. This is not optimal, as the parser is rerun until there's no more questions to be asked. If we supply the parser with `opts`, it will return a webpack configuration after the inquirer instance is done. If there's no options supplied, we assume we need to resolve another package. Multiple packages are not yet supported, look at the end of the page for more information about that. 

</hr>

### Resolve Transform

--------
###### - Location: `lib/parser/resolve-transform.js`
###### - Architecture Integration: `<Resolve Packages>`
###### - Behaviour: `Shared`
###### - Circular: `Depends`
--------

This module gets called if the parser finds out there's another package to pull questions out of. In the parser right now, we are outputting the configuration file right after it finds out our `WebpackOptions` have been populated.

</hr>

### ValidateOptions

--------
###### - Location: `lib/parser/validate-options.js`
###### - Architecture Integration: `<Answer Validations>`
###### - Behaviour: `Shared`
###### - Circular: `false`
--------

This module should not validate all our options, only those of which have a path they need to resolve to. In the future, this will be moved to the transformations folder, as it's more of a custom functionality, than a general one. It should also be renamed to `ValidateOptionPaths`, outside the parser.

</hr>

### WebpackOptionValidation

--------
###### - Location: `lib/parser/utils`
###### - Architecture Integration: `<Configuration Validation>`
###### - Behaviour: `Shared`
###### - Circular: `false`
--------

It will throw an error if something is wrong with our generated configuration file. Useful for making sure our created webpack configuration file is indeed valid.

</hr>

## Webpack-Addons

--------
###### - Location: `N/A`
###### - Architecture Integration: `<Utility Suite>`
###### - Behaviour: `With Package`
###### - Circular: `false`
--------

Webpack-Addons is the utility suite for creating an addon. At the end of this page you can get involved around how it should be designed and what we should support in userland. Right now we are only giving users two options:

* config
  - `<Object>`
* Inquirer
 - `<Array>`

The config prop, must match the inquirer type, in order for us to know how to use it in our AST rules. For now this is pretty strict, but we are planning to evolve the pattern. If you create a npm package that is prefixed with `webpack-addons` that exports those, you're basically set. 

</hr>

## Webpack-Addons-Package

--------
###### - Location: `N/A`
###### - Architecture Integration: `<External Dependency>`
###### - Behaviour: `With Package`
###### - Circular: `false`
--------

We are still planning on how to roll an `addon` out and that is why we aren't promoting any "best practise" cases just yet. You can however try the feature by downloading or cloning the source code for the CLI and do:
`webpack-cli --init webpack-addons-ylvis` 

Right now, we have disabled all other options other than entry and output(we add these by default). You can however, get the question prompted. 

####Example

[![Skjermbilde 2017-03-05 kl. 16.49.43.png](https://s17.postimg.org/tp01ttpu7/Skjermbilde_2017_03_05_kl_16_49_43.png)](https://postimg.org/image/kh7td4irv/)

</hr>

## Future

##### There's still work left for `-init`.

* Allow multiple packages
 - This is being done by adding a `if` statement in parser, that looks like this:
 ```js
 if(pkg && opts) {/* we still got packages left, but we've done some work already */ }
 ```
* Add Transformation Rules
 - We need to add transformation rules, so we can make a webpack configuration file that matches what we get
   from our populated `webpackOptions`(happends in `parser` after an inquirer prompt)
* Support Webpack-Chain
 - This is a nitty library from [Mozilla](https://github.com/mozilla-rpweb/webpack-chain)
 - We plan to attach our AST transformations to this, making our work easier
* Merge Packages before running Parser
 - This allows us to save some execution time and gain some performance boosts
 - Should be done by creating respective folders and modules, hooking them up together
* Support custom Webpack-Addons Variables
 - One concern, is that users want to have their own variables for an inquirer question. Right now, we are       expecting the question type in inquirer to be something like `entry` or `output`, so we know what to do. What if the user wants to edit something else than these?
* Run Parser in Paralell 
 - Doing this helps us gain performance. If we can't merge some packages, we should switch to this behaviour.  If we install packages, that should be done in parallel with each other, or similar.

* Cache Packages
 - If we cache already installed packages, we can shorten the time it takes to run `--init`  

* Define Scope of Webpack-Addons
 - Discussion in [this thread](https://github.com/webpack/webpack-cli/issues/42)


 
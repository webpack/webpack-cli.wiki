# Webpack CLI
 
## Current Status
* Even and Pavithra are doing transformations and a parser

## Talked ideas
* Ken: Suggest to split features into tasks, to avoid collisions
* Even: Suggest to have sprints. Concern about slowliness
* Ken: I've worked so far: Monday standUps, have a Kanban board, and update it. End of the week, have a retrospective
* The goal is to have a way to check with the others.
* Sean: It should be enjoable, so no pressure to take too much. In open source 1h a week is also good
* Sean: List items that need to be tackled, and place the dependencies between each other.
* Ken: First step is a formal scope definition
* Pavithra: It is quite slow to apply the transformations. I am not sure about that this is the right approach. Takes 3s to apply.
* Even: Recast would be better to have applied.
* Pavithra: perhaps even babel is better, has more support
* Ken: codeshift does pretty good job. Running the migrate or init is more like a one time thing, so we could live with slowliness.
* Sean: made it work, then made it better.
* Sean: main requirement is to extract everything that is at the moment in webpack, and place it in webpack-cli.
* Ken: it is quite important to have an scope definition.
* Pavithra: What are the expectations of webpack init? Defining a base. Add different environments (prod, dev), these are the main things people are having from webpack, adding loaders, plugins.
* Even: entry, output, then inquire the user with questions about what the user wants.
* Daniela: would be great if we could design the code to enable users of frameworks to add their own configurations, something like extend the cli.
* Sean - Even: that would be great.
* Sean: we could use the plugin system of webpack, the learning curve is not the easiest way but is an option.
* Ken: We could use the react one.
* Daniela: Let us make tasks as small as possible, so people can do stuff quicker and also are forced to create small functions and testable.
* Sean: good idea, alistair is a guy who was done lots of testing for webpack, he can help a lot.
* Evan: Let us place the tests next to their source code
* Ken: I would say that we add them where the convention more people are familiar with. In the case of Jest, people place them under a Jest folder.
* Sean: Whatever decision we make, let's create an issue for it so we document it.
* Sean: Once we define the scope, let us place it in the readme.

## Status of the migrate
* Working on the transformations.
* At the moment instruments can go anyway
* There could be improvements
* We can add more transformations independently

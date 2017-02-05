* Agree on file naming convention
 * **decision**: Inherit convention from webpack: Camel Case, unless you're writing a class, in which case, the first letter is upper case.
* Enhance ESLint config. Decide over a preset.
 * **decision**: Webpack-contrib team is working on a shareable config. We will wait for it.
* If we use Functional Programming: lodash? Ramda? Underscore? Immutable?.
 * **decision**: If we need a lib, we use lodash, otherwise we keep  native JS
* Define acceptance criteria for PRs.
 - Tested: Add codecov to get it automated
 - Coverage
 - Have at least one assignee for a PR. No self merges.
 - Documented
 - Code style followed
 * **decision**: We should start applying this as soon as we can.
* Use ES2015 only?.
 * **decision**: The code should run on node v4>. We don't want to add an extra step of transpilation. Engine enforcing and checking done in [PR #46](https://github.com/webpack/webpack-cli/pull/46)
* Add jsDocs for functions right after writing them.
 * **decision**: We will add it right away, unless we are adding a feature that is changing a lot.
* How do we consume code from webpack (validation, schema)? How is going to integrate the cli with webpack? How will the be binded together?.
 * **decision**: Open a discussion ticket in github. Issue: [#53](https://github.com/webpack/webpack-cli/issues/53)
* Define folder structure. Something like the example below.
 * **decision**: Open a discussion ticket in github. Issue: [#52](https://github.com/webpack/webpack-cli/issues/52)

```
/
|- migrate: JS->AST->JS
|-- ...
|- transformations
|-- loaders
|-- utils
|-- ...
|- init: Inquirer + AST -> JS
|-- basicSetup (entry, output, loaders: css, scss, less, etc)
|-- FrameworksSetup
|-- environmentSetup (prod/dev)
|-- ...
|- parser: JS<->AST
|- validation (for init and migrate)
|-- ...
|- schema
|- compiler (functionality of webpack cli)
|-- ...
|- utils
|-- ...
```

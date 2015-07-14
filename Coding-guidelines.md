# JavaScript

## ESLint

.js code has to conform to the checked in `.eslintrc` files. Configure your environment accordingly, see here for Webstorm: [WebStorm-IDE-Settings](WebStorm-IDE-Settings)

## John Papa AngularJS Style Guide

Follow the [John Papa AngularJS Style Guide](https://github.com/johnpapa/angular-styleguide).

See the usecase controller for an example of how we want to structure our controllers and components in general conforming to this Styleguide: https://github.com/scenarioo/scenarioo/blob/develop/scenarioo-client/app/scripts/controllers/usecase.js

This usecase controller complies to following controller structure in this strict order:

0. general guideline: no inlined anonymous functions --> instead named functions, e.g. see UseCaseCtrl, resetSearchField etc.
1. `var vm = this;` - vm as an abreviation for "view model" (first line of controller code!)
2. then initialize all properties that are available on the view model, e.g. `vm.labelConfigurations = {};`
3. then assign all public functions (only the public ones!) on the view model, e.g. `vm.resetSearchField = resetSearchField;`
4. then call the activate function, which is responsible to initialize the controller / view model: `activate()`
5. all other initialization logic belongs inside the activate function (never directly inlined inside the controller function)
6. finally define all other controller logic functions (ordered top-down by their dependencies, as most comfortable for developers)

Our prefix for directives is `sc` (e.g. `scMetadataTree`)

## Don't write 'use strict';

Our gulp build adds this automatically to each *.js file.

# CSS
* The prefix for our own CSS classes is `sc`.
  * Examples: `sc-tree`, `sc-node-label`

# Java
* Formatting and code style must conform to the Eclipse settings defined here: https://github.com/scenarioo/scenarioo/wiki/Eclipse-IDE-Settings
* Follow the clean code reccommendations from the "Clean Code" book
* Order in a Java class:
  1. Fields
  2. Constructors
  3. Factory methods
  4. Getters / setters for properties
  5. Other methods
  6. hashCode / equals / toString
* Use constructor dependency injection. Make sure that classes with "business logic" get their dependencies injected, so that they are easily testable.
* Do not add the `serialVersionUID` to classes.

# C&#35;
* Formatting and code style must be conform with settings defined here:
https://github.com/scenarioo/scenarioo-cs/blob/master/scenarioo-cs.sln.DotSettings

# Licence Headers
In every sourcefile (*.java, *.gradle, *.js, *.css, *.html,...) the correct licence header must be contained. In the versioned eclipse project the settings have been adjusted accordingly and new Java file while automatically contain the correct headers (depending on the module -server, -api and -docu-generation-example) for all other files (e.g. gradle files or properties) please always make sure that the correct header is included before adding to version control.

For the scenarioo-client module the code template settings (for *.js, *.css and *.html) in your favourite IDE must be configured by yourself (for WebStorms see below).
![Code templates in WebStorms](https://raw.github.com/scenarioo/scenarioo/gh-pages/images/code_templates_in_webstorms.png)
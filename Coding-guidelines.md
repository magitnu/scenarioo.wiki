# JavaScript
* .js code has to conform to versioned **`.jshintrc`**
  * Configure your environment accordingly, see here for Webstorm: https://github.com/scenarioo/scenarioo/wiki/Use-.jshintrc-in-WebStorm
* The prefix for angular-components (directives, controllers, filters, etc.) is `sc`.
  * Examples: `scFilterArray`, `scBreadcrumb`

# CSS
* The prefix for our own CSS classes is `sc`.
  * Examples: `sc-tree`, `sc-node-label`

# Java
* Formatting and code style must conform to the Eclipse settings defined here: https://github.com/scenarioo/scenarioo/wiki/Eclipse-IDE-Settings
* Further guidelines:
  * Getters and setters come directly after the constructor

# C&#35;
* Formatting and code style must be conform with settings defined here:
https://github.com/scenarioo/scenarioo-cs/blob/master/scenarioo-cs.sln.DotSettings

# Licence Headers
In every sourcefile (*.java, *.gradle, *.js, *.css, *.html,...) the correct licence header must be contained. In the versioned eclipse project the settings have been adjusted accordingly and new Java file while automatically contain the correct headers (depending on the module -server, -api and -docu-generation-example) for all other files (e.g. gradle files or properties) please always make sure that the correct header is included before adding to version control.

For the scenarioo-client module the code template settings (for *.js, *.css and *.html) in your favourite IDE must be configured by yourself (for WebStorms see below).
![Code templates in WebStorms](https://raw.github.com/scenarioo/scenarioo/gh-pages/images/code_templates_in_webstorms.png)
AngularJS is very test driven and provides nice e2e capabilities combined with a neat command-line integration (and thus CI enabled).

To write your own e2e tests, check our example e2e scenarios in scenarioo-client\test\protractorE2E\specs. To learn more about the protractor api/dsl, read https://github.com/angular/protractor

### Run all e2e tests ###

Prerequisites:

 * Have a running Scenarioo server (running with the data from scenarioo-docu-generation-example)

 * understand the 'grunt-way' to run the Scenarioo app

 * have protractor installed (done in quickstart, by **npm install**)

 * have the chrome webdriver installed (make sure your chromebrowser is up-to-date, > v30.x)
 
  ```
  ./node_modules/protractor/bin/webdriver-manager update --chrome
  ```

 * Copy the file 'protractor-e2e.conf.js.sample' to 'protractor-e2e.conf.js' and adjust the 'seleniumServerJar' and 'chromeDriver' paths.


Steps:

Open your console and change into the client directory.

  ```
  cd scenarioo-client
  ```

Use grunt to start your server

   ```
   grunt server
   ```

Open a 2nd console and run the tests (also generates scenarioo docu files)

   ```
   grunt test:scenariooe2e
   ```

If you do not want to generate a scenarioo docu from the tests, run this:

   ```
   grunt test:e2e
   ```

Grunt runs karma (testacular) according to the config file: *protractor-e2e-scenarioo.conf.js* / *protractor-e2e.conf.js*
This should open a new browser window, run all tests and log test-information to the console.

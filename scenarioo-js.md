**scenarioo-js ist still beta. Work is in progress.**

### Howto use scenarioo-js in your protractor e2e tests

1. Add scenarioo-js as dev dependency to your package.json

 ```javascript
 {
    "name": "mySuperWebapp",
    "version": "0.0.0",
    "dependencies": {},
    "devDependencies": {
        "grunt": "~0.4.1",
        "protractor": "~0.14.0",
 .
 .
 .
        "scenarioo-js": "~0.1.0"
    },
    "engines": {
        "node": ">=0.8.0"
    }
 }
 ```
2. Run npm install

3. Configure scenarioo-js
 You have to set some parameters in your protractor configuration.
 ```javascript
    params: {
        // set this to false to disable scenarioo recording
        recordUserScenarioDocu: true,
        // this will be the output directory for the scenariodocu
        scenariooTargetDirectory: './scenariodocu'
    },
 ```

4. In your protractor/jasmine specs

 ```javascript
 var scenarioo = require('scenarioo-js');

 scenarioo.describeUseCase('MySuperUseCase', function () {

    scenarioo.describeScenario('User can do awesome stuff with my webapp', function () {

        browser.get('some/path/in/my/webapp');
        scenarioo.docuWriter.saveStep('webform in my webapp shown');

        // doing some clicks, enter some date

        scenarioo.docuWriter.saveStep('form filled in');

        // submit form

        scenarioo.docuWriter.saveStep('confirmation page in my webapp shown');
    });
 });
 ```

### Development Guide
```
run npm install within the scenarioo-js directory
run grunt nodeunit to run the tests
```

 
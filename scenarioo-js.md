**scenarioo-js ist still beta. Work is in progress.**

### Development Guide
```
run npm install within the scenarioo-js directory
run grunt nodeunit to run the tests
```

### Use scenarioo-js in your protractor e2e tests
```javascript
var scenarioo = require('./../scenarioo/scenarioo.js');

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
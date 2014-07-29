Before you push changes to the `master` or the `develop` branch, you have to always run the following tests:

* Java unit tests
* JavaScript unit tests (`grunt test:unit`)
* JsHint checks (included in `grunt test:unit`, but only executed once at the beginning when using `grunt test:unitwatch`)
* Protractor end to end tests (see [e2eTesting](e2e Testing))
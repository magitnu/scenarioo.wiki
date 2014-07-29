Before you push changes to the `master` or the `develop` branch, you have to always run the following tests:

* Java unit tests
* JavaScript unit tests (`grunt test:unit`)
* JsHint checks (included in `grunt test:unit`, but only executed once at the beginning when using `grunt test:unitwatch`)
* Protractor end to end tests (see [e2e Testing](e2eTesting))

If you are working on a private feature branch, we don't really care about whether your tests run or not. But as soon as you are collaborating with somebody else on your feature branch or if you setup a CI build for your branch, all the tests have to pass.

It is highly recommended to also ensure that on your feature branches all those tests are kept green, and that you regularly merge with others changes on develop or master branch to make sure your feature branch integrates with other's changes (continuous integration principle to prevent merging and integration hell in the end).
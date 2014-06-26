The scenarioo Javat API is a simple Java libary that helps you to produce correct scenarioo documentations in your file system, out of your UI tests, such that the scenarioo webapplication can read those documentations and present them to your stakeholders and let them browse it.

## Getting the Java library as a JAR

To simply use the Scenarioo-API as a dependency in your Java project (with Maven, Gradle, Ivy, etc.) we recommend to simply get the packaged library from our Maven-Repo:
https://github.com/scenarioo/mvn-repo 

We always recommend to use the latest version of the API with same major version as the web application of scenarioo you have installed in your project.

The following example shows the correct gradle dependency for using scenarioo in your Java project:
TODO

You can also find the latest releae of the Java API as JAR here for download:
TODO

## Example Sources

In the scenarioo github repository there is an extensive and detailed example on how to produce the same documentation content data, that you can browse in the demo scenarioo application, using the Java API of scenarioo. The example is no real UI test, the application and the testing toolkit is just simulated to demonstrate the concept, how you would use the scenarioo API in a usual JUnit-UI-Test-Setup (mo matter which UI testing toolkit you are using).

You can find the full example here: [scenarioo-docu-generation-example](https://github.com/scenarioo/scenarioo/tree/master/scenarioo-docu-generation-example) 

Following sections will describe most important aspects of this example.

## Integrate Scenarioo in JUnit tests

... TODO ...

Have a look at the class () which demonstrates a simple example of a UI test class with several UI testing scenarios. 

and from there browse through the other example classes to learn how to use the Scenarioo API in Java.



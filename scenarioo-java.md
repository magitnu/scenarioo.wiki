The scenarioo Javat API is a Java libary that helps you to produce correct scenarioo documentations in your file system, out of your UI tests, such that the scenarioo web application can read those documentations and present them to your stakeholders and let them browse it.

## Getting the Java library as a JAR

To use the Scenarioo-API as a dependency in your Java project (with Maven, Gradle, Ivy, etc.) we recommend to get the packaged library from our Maven-Repo:
https://github.com/scenarioo/mvn-repo 

We recommend to always use the latest version of the API with same major version as the web application of scenarioo you have installed in your project.

The following example shows the correct gradle dependency for using scenarioo in your Java project:
 
      repositories {

         maven {
            url "https://raw.github.com/scenarioo/mvn-repo/master"
           }
         mavenCentral()
      }

      dependencies {
         compile 'org.scenarioo:scenarioo-java:0.1.30'
         compile 'org.apache.commons:commons-lang3:3.0.1'
         compile 'commons-io:commons-io:1.3.2'
         compile 'commons-codec:commons-codec:1.2'
         compile 'log4j:log4j:1.2.17'
         testCompile 'junit:junit:4.11'
      }

You can also see it here: https://github.com/scenarioo/scenarioo/blob/develop/build.gradle

You can also find the latest releae of the Java API as JAR here for download:
https://github.com/scenarioo/scenarioo-java/releases

## Example Sources

In the scenarioo github repository there is an extensive and detailed example on how to produce the same documentation content data, that you can browse in the demo scenarioo application, using the Java API of scenarioo. The example is no real UI test, the application and the testing toolkit is just simulated to demonstrate the concept, how you would use the scenarioo API in a usual JUnit-UI-Test-Setup (mo matter which UI testing toolkit you are using).

You can find the full example here: [scenarioo-docu-generation-example](https://github.com/scenarioo/scenarioo/tree/master/scenarioo-docu-generation-example) 

Following sections will describe most important aspects of this example.

## Integrate Scenarioo in JUnit tests

Have a look at the class [FindPageUITest](https://github.com/scenarioo/scenarioo/blob/develop/scenarioo-docu-generation-example/src/test/java/org/scenarioo/uitest/example/testcases/FindPageUITest.java) which demonstrates a simple example of a UI test class with several UI testing scenarios.

The important part is in its base class [UITest](https://github.com/scenarioo/scenarioo/blob/develop/scenarioo-docu-generation-example/src/test/java/org/scenarioo/uitest/example/infrastructure/UITest.java). In there you can see the setup of some JUnit rules to intercept the execution of each test class and each test scenario, such that each time a new use case description or scenario description is written using the scenarioo java API. 

## Capturing step data in your UI tests

Capture step data from UI tests using one of three strategies

* **Capture steps from UI Toolkit events**: Given your UI toolkit has some kind of event listening mechanism, you could listen for any click event, and simply record a step on each such click event. This is for example possible using Selenium's [EventFiringWebDriver](http://www.google.ch/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&cad=rja&uact=8&ved=0CBwQFjAA&url=http%3A%2F%2Fselenium.googlecode.com%2Fgit%2Fdocs%2Fapi%2Fjava%2Forg%2Fopenqa%2Fselenium%2Fsupport%2Fevents%2FEventFiringWebDriver.html&ei=TrisU8DuK-3n7Aa18oD4Aw&usg=AFQjCNHNlEkBp02XLMHIg4wkw5e5pRlOQQ&sig2=wvJ_AYBCvQSqGlLK5-9uHA&bvm=bv.69837884,d.ZGU). 
* **Use a UI toolkit abstraction layer**: As in the example you could define your own abstraction layer for your UI toolkit. You can then hook yourself into this abstraction layer and record a step with a screenshot in side each method where a click is done, see all click-methods in class [UITestToolkitAbstraction](https://github.com/scenarioo/scenarioo/blob/develop/scenarioo-docu-generation-example/src/test/java/org/scenarioo/uitest/example/infrastructure/UITestToolkitAbstraction.java).
* **Explicitly add some record-Step-statements into your test code** to record a step explicitly, only when you want to record a step. This is not recommended, as test writers should not always have to think and care about it, when to take a screenshot and record a step. This should be the responsibility of some cross cutting testing infrastructre code to take care that on each click or other important interaction of the test, a recording of a step is done.

## More ...

Just study the example code, there are a lot of comments in the code, that should help you a lot!

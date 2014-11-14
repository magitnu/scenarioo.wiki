# What is Scenarioo?

A development tool to produce and publish a "Living Documentation" of an application out of UI tests.
Scenario lets you generate and browse a so called "User Scenario Documentation", which documents all user scenarios of your application as a series of screenshots, just like a storyboard or a photo book, where you can jump through your user scenarios from step to step, almost like a cangoroo.

For a more detailed introduction, please consider our web page under http://www.scenarioo.org

The Scenarioo project mainly provides the following major building parts for your "Living Documentation" of your application:

1. **User Scenario Documentation File Format**: A defined file format for "User Scenario Documentations". The format is defined as a directory in the filesystem with several sub-directories to contain all screenshots (as PNG or JPEGs) of all application's tested user scenarios, together with additional informations about the steps, scenarios, usecases etc. as XML files in a defined format.

2. **Scenarioo-APIs for different languages (Java, C#, Javascript)**:
Each API is a library that you can use in your UI tests to generate user scenario documentations in the defined scenarioo format. The API is independent of any UI testing technology (could be used in your Selenium tests as well as in Robotium or SWTBot or any other UI Testing technology). 
Currently there are versions for Java, Javascript and C#, but only the Java version is considered to be the most stable feature complete master implementation.
There are more such similar API libraries planned for other languages, please feel free to contact us to contribute an API for any other language to produce the same file format output.

3. **A web application for browsing such generated User Scenario Documentations**: This is the major part of Scenarioo that helps you comfortably browsing your generated User Scenario Documentations that you generated using the API or just the defined file format. The webapplication is very helpful to share the documentation with all the stakeholders of your project.

Maybe we will also provide some UI technology dependent (more powerful) APIs later that will help you to structure your UI tests right from the beginning (especially something for webtests using selenium could be very interesting and helpful, and we might start such a sub project).

But hey, the journey from automated testing to automated documentation using Scenarioo has just started and we have many ideas to be realized ...

Just have a look at our backlog:
https://github.com/scenarioo/scenarioo/issues

# Demonstration

We recommend the following demonstration of a scenarioo documentation to see all features of latest released Scenarioo version.

http://demo.scenarioo.org/scenarioo-master

There are different demo links for next release candidates of scenarioo, see under [Downloads & Links](wiki/Scenarioo-Downloads-&-Links).

# Use Scenarioo in your project

If you are interested how you can use Scenarioo in your own project, have a look here:

[How to use Scenarioo](How to use Scenarioo)

# Contribute to Scenarioo

**If you want to contribute to Scenarioo please carefully read and follow the guidelines you find on this page:**

[Information for Scenarioo Contributors](wiki/Contributor-Information)

# Information for API writers

The Java API is a core part of Scenarioo. Furthermore we maintain a C# and a JavaScript Protractor API. If you want to contribute to one of the APIs or want to start a new API in a different language, you will find all the required information on the following page.

[Information for API writers](wiki/API-Developer-Information)
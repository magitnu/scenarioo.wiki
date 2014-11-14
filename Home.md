# What can Scenarioo do for me?

Scenarioo is a tool that helps you create an up-to-date software documentation leveraging existing UI tests. This can be an essential part of a "living documentation system" as described by Gojko Adzic in his book "Specification by Example".

With Scenarioo you can document your frontend application from a business and user perspective. Each UI test scenario is documented as a flow of screens. For a better overview, these scenarios are grouped into use cases. This gives a good high level picture of what an application is capable of and what typical scenarios we had in mind when implementing it.

The Scenarioo web application lets you browse the documentation easily and lets you jump from screen to screen, almost like a cangaroo (therefore our logo).

For a more detailed introduction, visit our web page under http://www.scenarioo.org

# What does Scenarioo consist of?

These are the parts of which Scenarioo is made of.

1. **User Scenario Documentation File Format**: A defined file format for "User Scenario Documentations". The format is defined as a directory in the filesystem with several sub-directories to contain all screenshots (as PNG or JPEGs) of all application's tested user scenarios, together with additional informations about the steps, scenarios, usecases etc. as XML files in a defined format.

2. **Scenarioo-APIs for different languages (Java, C#, Javascript)**:
Each API is a library that you can use in your UI tests to generate user scenario documentations in the defined scenarioo format. The API is independent of any UI testing technology (could be used in your Selenium tests as well as in Robotium or SWTBot or any other UI Testing technology). 
Currently there are versions for Java, Javascript and C#, but only the Java version is considered to be the most stable feature complete master implementation.
There are more such similar API libraries planned for other languages, please feel free to contact us to contribute an API for any other language to produce the same file format output.

3. **A web application for browsing such generated User Scenario Documentations**: This is the major part of Scenarioo that helps you comfortably browsing your generated User Scenario Documentations that you generated using the API or just the defined file format. The webapplication is very helpful to share the documentation with all the stakeholders of your project.

# See Scenarioo in Action

Have a look at our demo:

http://demo.scenarioo.org/scenarioo-master

There are different demo links for next release candidates of scenarioo, see under [Downloads & Links](wiki/Scenarioo-Downloads-&-Links).

# Use Scenarioo in your project

If you are interested how you can use Scenarioo in your own project, have a look here:

[How to use Scenarioo](How to use Scenarioo)

# Contribute to Scenarioo

If you want to contribute to Scenarioo please carefully read and follow the guidelines you find on this page:

[Information for Scenarioo Contributors](wiki/Contributor-Information)

# Information for API writers

The Java API is a core part of Scenarioo. Furthermore we maintain a C# and a JavaScript Protractor API. If you want to contribute to one of the APIs or want to start a new API in a different language, you will find all the required information on the following page.

[Information for API writers](wiki/API-Developer-Information)
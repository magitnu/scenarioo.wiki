# What is Scenarioo?

For a management summary, please see http://www.scenarioo.org

The Scenarioo project mainly provides the following major building parts to your puzzle for automated documentation using UI tests:

1. **User Scenario Documentation File Format**: A defined file format for "User Scenario Documentations", which are automated documentations of your software produced out of your ui tests. This format is language independent and could even be used from any other language to produce functional documenations of any software as step by step descriptions of user scenarios of the usecases your software supports.

2. **Scenarioo-API (currently for Java, also planned for other languages ...)**: A Java-API helping you to produce such documentations out of your Java-UI-tests. The API is independent of any UI testing technology (could be used in your Selenium tests as well as in Robotium or SWTBot or any other Java UI Testing technology). 
There are more such similar API libraries planned for other languages, please feel free to contact us to contribute an API for any other language to produce the same file format output (work in progress: java-script API, planned: C# for .NET API).

3. **A web application for browsing such generated User Scenario Documentations**: This is the major part of Scenarioo that helps you comfortably browsing your generated User Scenario Documentations that you generated using the API or just the defined file format.

Maybe we will also provide some UI technology dependent (more powerful) APIs later that will help you to structure your UI tests right from the beginning (especially something for webtests using selenium could be very interesting and helpful, and we might start such a subproject).

But hey, the journey from automated testing to automated documentation using Scenarioo has just started and we are full of plenty ideas.

Just have a look at our backlog:
https://github.com/scenarioo/scenarioo/issues

## Demo

Just check out the current features of the Scenarioo Webapplication on our test server under:
http://forkch.dyndns.org/scenarioo

# Getting started - most important links

## User Information

### Downloads

You can download the latest development build from this location:
[Download Scenarioo JAR and WAR as ZIP](http://forkch.dyndns.org/jenkins/job/scenarioo/lastSuccessfulBuild/artifact/*zip*/archive.zip)

We will provide latest stable builds milestones as soon as the project has produced the first stable version. Currently only the API and the file format can be assumed to be more or less stable (except for some fields in the entities that are deprecated and will be removed in future versions).

### Maven-Repo for Scenarioo-API

To simply use the Scenarioo-API as a dependency in your Java project (with Maven, Gradle, Ivy, etc.) you can simply get the packaged library from our Maven-Repo:
https://github.com/scenarioo/mvn-repo see also: [Maven Setup](wiki/Maven-Setup)

The deployed libraries to the maven repo are usually considered to be more stable than the one provided from CI server in the ZIP. We are working on clearly defined milestones for both the ZIP and the library in the Maven-Repo and will publish them here on this page.

### Configuration & Usage

The JAR-file provides the API for Java to use in your Java UI tests to produce documentation content for the scenarioo webapplication: see [scenarioo-docu-generation-example](https://github.com/scenarioo/scenarioo/tree/master/scenarioo-docu-generation-example) in the github repository for example on how to use it.

The webapplication is contained in a WAR file that can be simply deployed to a Java web container (like tomcat). Use the webapplication frontend to configure the documentation directory where the webapplication will read your generated documentation content files from.

Additional information on how to configure and use scenarioo will be added soon here. Please contact us, if you have questions.

## Developer Information
Developers should read the following information before starting:
* [Development Environment - Setup and Usage](wiki/Development-Environment)
* [Code of Conduct: Rules & Guidelines](wiki/code-of-conduct)
* [Coding Guidelines](wiki/Coding-Guidelines)
* [Documentation Model and Architecture](wiki/Documentation Model and Architecture)
* [Maven Setup](wiki/Maven-Setup)

### Technologies
Scenarioo is based on following technologies:
* [AngularJS](wiki/angularjs)
* [RESTful Webservices with "JBoss resteasy"](REST-services-with-RESTeasy)

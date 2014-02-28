# What is Scenarioo?

For a management summary, please see http://www.scenarioo.org

The Scenarioo project mainly provides the following major building parts to your puzzle for automated documentation using UI tests:

1. **User Scenario Documentation File Format**: A defined file format for "User Scenario Documentations", which are automated documentations of your software produced out of your ui tests. This format is language independent and could even be used from any other language to produce functional documenations of any software as step by step descriptions of user scenarios of the usecases your software supports.

2. **Scenarioo-API (currently for Java and JavaScript, also planned for more languages ...)**: A Java-API/JavaScript-API helping you to produce such documentations out of your UI-tests. The API is independent of any UI testing technology (could be used in your Selenium tests as well as in Robotium or SWTBot or any other Java UI Testing technology). 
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

### Installation and Setup of Scenarioo Webapplication

1. Install a tomcat webserver or any other favourite Java webserver.
2. Deploy the WAR file into it (e.g. simply copy the WAR file into the webapps folder on tomcat).
3. Configure a configuration directory for Scenarioo on your webserver where Scenarioo can store its configuration, by adding the following line to context.xml (set an appropriate value), otherwise you will get the `no valid system configuration directory` exception on server startup:  
`<Parameter name="configurationDirectory" value=">>>path to a directory where your scenarioo config.xml will be or is stored<<<" override="true" description="Location of scenarioo config.xml file"/>`
The context.xml file is usually located in the `conf` folder of your tomcat installation. The scenarioo webapp will automatically create a default config.xml file there for the scenarioo webapplication, if not present on startup.
4. Startup scenarioo through your browser using following URL: http://{your-ip-address-and-port-or-host-url}/scenarioo (e.g. http://localhost:8080/scenarioo )
5. Configure your scenarioo webapplication (especially the directory where you want to generate the documentation content into) on the "Configuration" page in the scenarioo webapplication.

### Using Java API for generating documentation content

#### Maven-Repo for Java Scenarioo-API

To simply use the Scenarioo-API as a dependency in your Java project (with Maven, Gradle, Ivy, etc.) you can simply get the packaged library from our Maven-Repo:
https://github.com/scenarioo/mvn-repo see also: [Maven Setup](wiki/Maven-Setup)

The deployed libraries to the maven repo are usually considered to be more stable than the one provided from CI server in the ZIP. We are working on clearly defined milestones for both the ZIP and the library in the Maven-Repo and will publish them here on this page.

#### Using Java Scenarioo API

The JAR-file provides the API for Java to use in your Java UI tests to produce documentation content for the scenarioo webapplication: see [scenarioo-docu-generation-example](https://github.com/scenarioo/scenarioo/tree/master/scenarioo-docu-generation-example) in the github repository for example on how to use it.

### Using Javascript API for generating documentation content

See [scenarioo-js](wiki/scenarioo-js)

### Using C# API for generating documentation content

Coming soon ...

### Generating documentation files in scenarioo file format directly (for any other programming language)

Scenarioo defines a simple structured directory and files format for storing Scenarioo documentations in.

We will soon describe this format here, such that anybody could create those files without having to use one of our APIs and therefore could create documentations in any programming language.
Unless it is decribe here, the only reference provided is the following example: TODO
And the XML Schema: TODO

Please contaxt us, if you plan to write such a file generator for any other langauge. In this case it would be great if you could contribute this generator as an API for your language to our community.

### Additional Usage Informations

Additional information on how to configure and use scenarioo will be added soon here. Please contact us, if you have questions or think that some explanations are missing here.

## Developer Information
Developers should read the following information before starting:
* [Development Environment - Setup and Usage](wiki/Development-Environment)
* [Branching and Release strategy](wiki/Branching-and-Release-Strategy)
* [End to End Testing](wiki/e2eTesting)
* [Code of Conduct: Rules & Guidelines](wiki/code-of-conduct)
* [Coding Guidelines](wiki/Coding-Guidelines)
* [Scenarioo File Structure](wiki/file-structure)
* [Documentation Model and Architecture](wiki/Documentation Model and Architecture)

### Technologies
Scenarioo is based on following technologies:
* [AngularJS](wiki/angularjs)
* [RESTful Webservices with "JBoss resteasy"](REST-services-with-RESTeasy)

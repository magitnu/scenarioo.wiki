# What is Scenarioo?

For a management summary, please see http://www.scenarioo.org

The Scenarioo project mainly provides the following major building parts to help you build your own "Living Documentation" using UI tests:

1. **User Scenario Documentation File Format**: A defined file format for "User Scenario Documentations", which are automated documentations of your software produced out of your UI tests. The format is defined as a directory in the filesystem with several sub-directories to contain all screenshots (as PNG or JPEGs) of all application's tested user scenarios, together with additional informations about the steps, scenarios, usecases etc. as XML files in a defined format.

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

Currently the following demonstration is recommended to see all implemented and stable features of Scenarioo:

https://forkch.dyndns.org/scenarioo-rc

(currently you have to accept a security exception, because we have no proper https certificates on our demo server, we apologize!)

# Different versions: Demos, Downloads and CI builds

The following table contains links to different versions of scenarioo.
For each version there is a continuous integration build, that always builds the latest version of scenarioo, a deployed demonstration for each latest build and a download link where the latest built version can be downloaded.


| Tables        | Are           | Cool  |
| ------------- |:-------------:| -----:|
| col 3 is      | right-aligned | $1600 |
| col 2 is      | centered      |   $12 |
| zebra stripes | are neat      |    $1 |




|                                                                                                                                                                                                                                                                                           | Latest stable release:                                                     | Release-Candidate next Release:               | Development Release:                                                                                                          |
|                                                                                                                                                                                                                                                                                           | Version 0.1                                                                | Version 1.0                                   | Latest and greatest development for Version 1.1                                                                               |
|                                                                                                                                                                                                                                                                                           |                                                                            |                                               |                                                                                                                               |
|                                                                                                                                                                                                                                                                                           | This is the latest release that is considered as stabilized and released.  | planned to be released 27.6.2014              | If you like to live dangerous and want to use the latest bleeding edge release of current development state for next version. |
|                                                                                                                                                                                                                                                                                           |                                                                            |                                               |                                                                                                                               |
|                                                                                                                                                                                                                                                                                           | Use this if you want to life save, also includes latest released bugfixes. | considered stable                             |                                                                                                                               |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------|-----------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------|
| Demo:                                                                                                                                                                                                                                                                                     | Demo 0.1                                                                   | Demo Release Candidate 1.0                    | Demo Development                                                                                                              |
| Demonstration of a scenarioo documentation example.                                                                                                                                                                                                                                       |                                                                            |                                               |                                                                                                                               |
| Download webapplication as WAR:                                                                                                                                                                                                                                                           | Download Webapplication 0.1                                                | Download Webapplication Release Candidate 1.0 | Download Webapplication Development                                                                                           |
| You can get the most latest build artifacts for this verison from this download link. It only contains the WAR for the webapplciation. For downloading and using the scenarioo APIs see separate links below, in the sections about the different scenarioo APIs for different languages. |                                                                            |                                               |                                                                                                                               |
|                                                                                                                                                                                                                                                                                           |                                                                            |                                               |                                                                                                                               |
| CI Build:                                                                                                                                                                                                                                                                                 | CI Build Version 0.1                                                       | CI Build Release Candidate 1.0                | CI Build Development                                                                                                          |
| Use the CI build to see whether the latest build was successful (all tests passed?) and the release can be considered as useful.                                                                                                                                                          |                                                                            |                                               |                                                                                                                               |


### Demo - Current Stable
Just check out the current stable features of the Scenarioo Webapplication on our test server under:
https://forkch.dyndns.org/scenarioo

### Demo - Release Candidate for Release 1.0

https://forkch.dyndns.org/scenarioo-rc

### Demo - Development for Release 1.1

If you are interested in the bleeding edge, yet possibly unstable, version of the Scenarioo Webapplication containing all features planned to be released in the next version of scenarioo:
https://forkch.dyndns.org/scenarioo-develop

# Getting started - most important links

## User Information

### Downloads

Use `scenarioo-latest.war` from the linked pages.

#### Latest Stable Release

The latest master build can be assumed as stable:
[Latest Master Build](http://forkch.dyndns.org/jenkins/job/scenarioo-master/lastSuccessfulBuild/artifact/scenarioo-server/build/libs)

#### Release Candidate for 1.0.0 

Will be released June 27, 2014: [Latest 1.0.0-RC Build]
(https://forkch.dyndns.org/jenkins/view/scenarioo/job/scenarioo-release-1_0_0/lastSuccessfulBuild/artifact/scenarioo-server/build/libs)

#### Latest Development Build

For stabilization testing and experimenting:
[Latest Development Build](http://forkch.dyndns.org/jenkins/job/scenarioo-develop/lastSuccessfulBuild/artifact/scenarioo-server/build/libs)


### Installation and Setup of Scenarioo Webapplication

1. Install a tomcat webserver or any other favourite Java webserver.

2. Deploy the WAR file into it (e.g. simply copy the WAR file into the webapps folder on tomcat).

3. In case your web server is runnining under a username that has no write access to its "user.home"-Directory, you have to change the following settings in the web server's configuration to point to a directory on your system where the web server and therefore the running webapplication has write access (otherwise you will get the `no valid system configuration directory` exception on server startup or when you once try to save some changed configuration in scenarioo webapplication):
  * add the following line to context.xml in your webserver's installation directory (usually located in folder 'conf' of your tomcat installation):  
`<Parameter name="scenariooConfigurationDirectory" value=">>>path to a directory where your scenarioo config.xml will be or is stored<<<" override="true" description="Location of scenarioo config.xml file"/>`
  * Optional: By setting the parameter 'scenariooConfigurationFilename' in the same way you can override optionally the default configuration filename (config.xml) if needed:
`<Parameter name="scenariooConfigurationFilename" value=">>>the overriding config file name (instead of config.xml)<<<" override="true" description="Special config file name (instead of config.xml)"/>`
  * the file will be created for you automatically by the Scenarioo webapplication, when you do some configuration changes inside the webapplication for the first time and save it.
4. start the tomcat server (or whatever java server you are using)
5. Startup scenarioo through your browser using following URL: http://{your-ip-address-and-port-or-host-url}/scenarioo (e.g. http://localhost:8080/scenarioo )
6. Configure your scenarioo webapplication (especially the directory where you want to generate the documentation content into, which must also be a directory where the webapplication has write access) on the "Configuration" page (see top right "Manage" link) in the scenarioo webapplication.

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

See [scenarioo-cs](wiki/scenarioo-cs)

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
* [Branching strategy](wiki/Branching-strategy)
* [End to End Testing](wiki/e2eTesting)
* [Code of Conduct: Rules & Guidelines](wiki/code-of-conduct)
* [Coding Guidelines](wiki/Coding-Guidelines)
* [Scenarioo File Structure](wiki/file-structure)
* [Documentation Model and Architecture](wiki/Documentation Model and Architecture)

### Technologies
Scenarioo is based on following technologies:
* [AngularJS](wiki/angularjs)
* [RESTful Webservices with "JBoss resteasy"](REST-services-with-RESTeasy)

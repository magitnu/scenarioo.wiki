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

# Getting started

## User Information

### Scenarioo Webapplication Download

The latest stable Scenarioo client JAR file can be downloaded here:
[Latest stable release]
(http://ci.scenarioo.org/job/scenarioo-master/lastSuccessfulBuild/artifact/scenarioo-server/build/libs/scenarioo-latest.war)

Scenarioo requires Java 6 or higher.

For other versions, please see under [Downloads & Links](wiki/Scenarioo-Downloads-&-Links).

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

See [scenarioo-java](wiki/scenarioo-java)

### Using Javascript API for generating documentation content

See [scenarioo-js](wiki/scenarioo-js)

### Using C# API for generating documentation content

See [scenarioo-cs](wiki/scenarioo-cs)

### Generating documentation files in scenarioo file format directly (for any other programming language)

Scenarioo defines a structured directory and files format for storing Scenarioo documentations in.

We will soon describe this format here, such that anybody could create those files without having to use one of our APIs and therefore could create documentations in any programming language.

Unless it is decribe here, the only reference provided is the following example: 

1. the example documentation file structure (as produced by the Java-API example): https://github.com/scenarioo/scenarioo/tree/develop/scenarioo-docu-generation-example/src/test/resources/example/documentation/scenarioDocuExample

2. the belonging XML schema: https://github.com/scenarioo/scenarioo-java/blob/develop/src/main/resources/scenarioo-schemas/scenarioo-api.xsd

Please contaxt us, if you plan to write such a file generator for any other langauge. In this case it would be great if you could contribute this generator as an API for your language to our community.

## Configuration

Most of the features that are configurable in Scenarioo can be configured directly through the Configuration pages inside the Scenarioo webapplication. Just use the link "Manage" in the upper right corner.

This section describes some very special configurations that are not yet possible through the Scenarioo configuration pages directly.

### Custom Object Tabs

By adding custom object tabs to your scenarioo home page, you can enable browsing all objects of some type(s) (almost the same way as use cases can be browsed on the entry page). 

This feature currently has to be enabled by adding some XML fragment to your Scenarioo configuration file.

The following XML fragment added to your configuration file, will make all your objects in your scenarioo documentation of the types listed as `<objectTypesToDisplay>` browsable in one searchable object tree inside a new tab called "Calls" on the home page of Scenarioo. This example lists all objects of type "service", "businessOperation" and "uiAction" in one tree, just as you can see it in the Demo of Scenarioo. Also the details properties "description" and "realName" are displayed in the resulting tree table as columns.

```
    <customObjectTabs>
        <id>calls</id>
        <tabTitle>Calls</tabTitle>
        <objectTypesToDisplay>service</objectTypesToDisplay>
        <objectTypesToDisplay>businessOperation</objectTypesToDisplay>
        <objectTypesToDisplay>uiAction</objectTypesToDisplay>
        <customObjectDetailColumns>
            <columnTitle>Description</columnTitle>
            <propertyKey>description</propertyKey>
        </customObjectDetailColumns>
        <customObjectDetailColumns>
            <columnTitle>Real Name for Service</columnTitle>
            <propertyKey>realName</propertyKey>
        </customObjectDetailColumns>
    </customObjectTabs>
```
This example is an extract from the demo configuration, for full example configuration file see [config.xml](https://github.com/scenarioo/scenarioo/blob/develop/scenarioo-server/src/main/resources/config-for-demo/config.xml)

**IMPORTANT Remarks**: 

1. Changing the configuration file manually always needs a server restart such that the changes take effect.

2. Defining a new tab in the configuration, needs reimport of your builds to generate the data for the configured tabs. Just go to the "Manage" page and click on the refresh icons behind each build in the tab "Builds" to trigger a reimport.

You can also define more than one such tab, and a tab can also only list objects of one type (just as a list, no tree then).

The default configuration since scenarioo version 2.0 already comes with two such simple object tabs predefined: Labels and Pages, to list all pages and labels in your documentation. If you upgrade from version 1.x you have to manually enable this two tabs by adding the following to your configuration:

```
     <customObjectTabs>
        <id>pages</id>
        <tabTitle>Pages</tabTitle>
        <objectTypesToDisplay>page</objectTypesToDisplay>
     </customObjectTabs>
     <customObjectTabs>
        <id>labels</id>
        <tabTitle>Labels</tabTitle>
        <objectTypesToDisplay>label</objectTypesToDisplay>
     </customObjectTabs>
```
In case you are using the default version 2.0 configuration and you do not want to see "Labels" and "Pages" in your documentation, you can remove those tabs by removing this configuration part from your config.xml file and restart the server.

# Use Scenarioo in your project

If you are interested how you can use Scenarioo in your own project, have a look here:

[How to use Scenarioo](How to use Scenarioo)

# Contribute to Scenarioo

**If you want to contribute to Scenarioo please carefully read and follow the guidelines you find on this page:**

[Information for Scenarioo Contributors](wiki/Contributor-Information)

# Information for API writers

The Java API is a core part of Scenarioo. Furthermore we maintain a C# and a JavaScript Protractor API. If you want to contribute to one of the APIs or want to start a new API in a different language, you will find all the required information on the following page.

[Information for API writers](wiki/API-Developer-Information)
This page describes the setup and important usage information about the development environment.

# Setting up your own development environment

Some of the core developers use a virtual machine with all the required tools for Scenarioo development.
Contact the core development team if you want to use the same virtual machine to start more quickly.

As this is an open source project, we would like to encourage contributions from any willing developer. Therefore this chapter tells you exactly what you need to get started with working on Scenarioo.

> More specific setup instructions for Ubuntu see [Development Environment Setup on Ubuntu](Development Environment Setup on Ubuntu).

## General

* As the code is hosted on GitHub, you need **[git](http://git-scm.com/download)**. Keep in mind to **always commit with Unix style line endings**, also if you are working on Windows.
* Our build uses Gradle, but you **do not need to install Gradle**, as we use the [Gradle Wrapper](http://www.gradle.org/docs/current/userguide/gradle_wrapper.html)

## Client Development

For the client side of Scenarioo, you need to install these tools:

### Node.js

Official Download: http://nodejs.org/download (Windows, Mac, Linux Source)

Install gulp, bower, PhantomJS globally:
`npm install -g gulp bower phantomjs`

### IDE for web development

You can use your favourite Web IDE. It's best to use one that can check your JavaScript code against our `.eslintrc` file. We use [WebStorm](http://www.jetbrains.com/webstorm/).

> See also [WebStorm IDE Settings](WebStorm-IDE-Settings).

## Server Development

For the server side, you need to install these tools:

* **JDK 7**
* **[Eclipse IDE for Java EE Developers](http://www.eclipse.org/downloads/)** (Kepler) with these additional Plugins:
  * **Gradle IDE** (only pick this one!) from update site `http://dist.springsource.com/release/TOOLS/gradle`. Import the scenarioo root folder and all sub-projects into Eclipse using "Import Gradle Project".
  * All developers have to use same formatting and other java settings in eclipse, as explained here: https://github.com/scenarioo/scenarioo/wiki/Eclipse-IDE-Settings
* **[Tomcat 7](http://tomcat.apache.org)** (running on port 8080)
  * Add the server to the _Servers_ view in Eclipse and publish the _scenarioo-server_ under the path _/scenarioo_ (should be correct by default).
 
> See [Eclipse IDE Settings](Eclipse-IDE-Settings)

# Developer Guide: Update, build, test, start, configure and browse 

This process describes how you clean update all your sources and build everything needed to properly run the demo locally and to run tests:

1. update and build the writer library and install the newest SNAPSHOT in local maven repo  
(only needed for develop and feature branches to use the newest development SNAPSHOT)
     ```
     cd scenarioo-java
     git pull
     gradle clean build test install
     ```

2. build the server
    ```
    cd ~/scenarioo
    git pull
    gradle clean build test
    ```

3. Refresh and build in your IDE (Eclispe or IntelliJ)
   * choose "refresh" on all projects (in Eclipse!)
   * choose ">Gradle>Refresh all" on 'scenarioo' project, and if needed on all other projects
   * if needed, choose ">Gradle>Refresh dependencies" (e.g. if some dependency is not found or automatic dependency management in turned off) on all server and example-data-generator projects.

4. Generate the dummy test data:
   * choose to run the `AllTests` JUnit test suite (Exlipse run configuration `scenarioo-docu-generation-example-all-webtest`) in project 'scenarioo-docu-generation-example`: this builds all dummy data of the 'wikipedia-docu-example' that you need for testing the Scenarioo web app (and running e2e tests later).

5. Start up the `scenarioo-server` in Tomcat (usually done in your IDE).

6. Build, serve and browse the client of the web app:
    ```
    cd ~/scenarioo/scenarioo-client
    npm install
    bower install
    gulp serve
    # then open the browser to browse the application 
    # on given URL, usually http://localhost:9000
    # if you change files in the client the browser will refresh automatically
    ```
    Some remarks about this:
    * `npm install`: Installs node.js modules (mainly needed tools) as configured in `package.json`. They are placed in the folder `node_modules`.
    * `bower install`: Installs client dependencies (e.g. angular, bootstrap) as configured in bower.json. They are placed in `app/components`.

7. Configure webapp correctly (if not yet) and browse it:
   * Go to the configuration page (under _Manage_ in the top right corner, then choose tab _General Settings_). You should see some preconfigured values, which means the client was able to reach the server.
   * Set the text field "Documentation Data Directory Path" to the path, were your dummy documentation data was generated (`<scenarioo-root>\scenarioo-docu-generation-example\build\scenarioDocuExample`) and save it. This will create or update your config.xml file in the folder that you specified in context.xml of the server.   
   * In the _Builds_ tab on the _Manage_ page of Scenarioo you can click on the _Import & Update Builds_ link in the top right corner. You should see then that Scenarioo is either currently importing the build (state = PROCESSING) or already done with it (state = SUCCESS).
   * Reload the page, as soon as the state of the builds are SUCCESS the Branch _wikipedia-docu-example_ and it's builds should be selectable in the Scenarioo navigation bar. Select the build and navigate the example documentation. If you see a list of use cases, everything should be okay.

8. Before you start to develop, you should check that all unit tests and E2E test are successful, before you start to break them ;-) Make sure to run these tests regularly when you develop and to keep them successful:
  * run all unit tests:
    * run all java unit tests inside scenarioo-java
    * run all java unit tests inside scenarioo/scenarioo-server
    * run all java-script unit tests inside scenarioo/scenarioo-client:
      `gulp test`
      or use following command to run them everytime a file changes:
      `gulp test-watch`
      for running javascript tests from inside WebStorm see also [Webstorm](./Development-Environment#webstorm)
  * run all E2E tests: see [E2E Tests](e2eTests)

**Well done, now you're ready to code!**

Now have fun improving and extending Scenarioo, we are awaiting for your first pull request soon ;-)


# Build WAR file for Server deployement

The following command creates a war file which contains the server and the client code.  
  ```
  gradlew war
  ```

# GIT Usage Guide

As a repository we use GIT on github.

Our repository is located here:
https://github.com/scenarioo/scenarioo

> We do not recommend the Eclipse git integration EGit but instead use the git support of WebStorm, which is very good.

However the best way to get used to work with git is to use the command line.

Please refer to [branching strategy](Branching-strategy) about how we use branches and create releases.

## Important GIT commands
Please refer to the very good (and free) book at http://git-scm.com/book to get started with git. 

## Useful Git settings for bash
see https://github.com/forkch/dotfiles/blob/develop/git-settings.sh
(make sure to download the files 'git-prompt.sh' and 'git-completion.sh' as well)

## Graphical GIT-Tools
After execution of the appropriate VM-Updatescript there are three graphical git tools installed
  * gitk : Very rich functionality
  * git gui : gui to stage, stash, commit and push your changes 
  * gitg : Simple git interface (very nice git history tree)
  * giggle : more of a git viewer to review changes in the files graphically

# Develop using the scenarioo virtual machine
[see here](Scenarioo-development-virtual-machine)
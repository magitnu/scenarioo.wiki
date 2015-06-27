This page describes the setup of the development environment.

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



# Developer Guide

How to build, test, start, configure and browse the Scenarioo Viewer Web app locally, please refer to the [Developer Guide](Developer Guide)


# Develop using the scenarioo virtual machine
[see here](Scenarioo-development-virtual-machine)
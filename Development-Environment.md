This page describes the setup and important usage information about the development environment.

# Setting up your own development environment

Some of the core developers use a virtual machine with all the required tools for Scenarioo development. As this is an open source project, we would like to encourage contributions from any willing developer. Therefore this chapter tells you exactly what you need to get started with working on Scenarioo.

**General**

* As the code is hosted on GitHub, you need **[git](http://git-scm.com/download)**. Keep in mind to **always commit with Unix style line endings**, also if you are working on Windows.
* Our build uses Gradle, but you **do not need to install Gradle**, as we use the [Gradle Wrapper](http://www.gradle.org/docs/current/userguide/gradle_wrapper.html)

**Client Development**

For the client side of Scenarioo, you need to install these tools:

* **[node.js](http://nodejs.org/download)** (also contains _npm_, the _node package manager_)
  * **yoman, grunt, bower, PhantomJS**: `npm install -g yo grunt-cli bower phantomjs`
* Web-IDE (we use [WebStorm](http://www.jetbrains.com/webstorm/)) or your favourite text editor

**Server Development**

For the server side, you need to install these tools:

* **JDK 7**
* **[Eclipse IDE for Java EE Developers](http://www.eclipse.org/downloads/)** (Kepler) with these additional Plugins:
  * **Gradle IDE** (only pick this one!) from update site `http://dist.springsource.com/release/TOOLS/gradle`. Import the scenarioo root folder and all sub-projects into Eclipse using "Import Gradle Project".
  * All developers have to use same formatting and other java settings in eclipse, as explained here: https://github.com/scenarioo/scenarioo/wiki/Eclipse-IDE-Settings
* **[Tomcat 7](http://tomcat.apache.org)** (running on port 8080)
  * Add the server to the _Servers_ view in Eclipse and publish the _scenarioo-server_ under the path _/scenarioo_ (should be correct by default).
  * Add this line to context.xml (set an appropriate value), otherwise you will get the `no valid system configuration directory` exception on server startup:
    `<Parameter name="configurationDirectory" value=">>>path to where your scenarioo config.xml should be stored<<<" override="true" description="Location of scenarioo config.xml file"/>`

**First startup of server and client**

Now that you have all the tools for development installed, you probably want to get started running the server and the client.

  * Run the _scenarioo-docu-generation-example_ Project in Eclipse as a JUnit test. This will generate some dummy documentation data.
  * Start Apache Tomcat with the scenarioo server deployed.
  * Run `grunt server` in the folder `scenarioo-client`, this should fire up a browser showing the Scenarioo UI. In case of missing AngularJS resources, run 'bower install' first.
  * Go to the configuration page (linked in the top right corner). You should see some preconfigured values, which means the client was able to reach the server.
  * Set the text field "Path to documentation data" to the path, were your dummy documentation data is stored (`<scenarioo-root>\scenarioo-docu-generation-example\build\scenarioDocuExample`) and save it. This will create the config.xml file in the folder that you specified in context.xml.
  * Click the _Inport_ link in the top right corner and go to the _Builds_ tab on the _Home_ page of Scenarioo. You should see that Scenarioo is either currently importing the build (state = PROCESSING) or already done with it (state = SUCCESS).
  * As soon as the state of the build is SUCCESS, reload the page. Now the Branch _example-branch_ and it's build are selectable in the Scenarioo navigation bar. Select the build and navigate the example documentation.

**Well done, now you're ready to code!**

Now have fun improving and extending Scenarioo, we are awaiting for your first pull request soon ;-)

# Creating a new API release
Make sure you have cloned out the scenarioo maven repository as `../mvn-repo` relative to your scenarioo-java directory (scenarioo-java has been extracted out of the scenarioo-repository in issue #150)

1. From your scenarioo-java directory `cd ../mvn-repo` 
2. Run `git pull` to fetch all changes in the maven repository
3. `cd ../scenarioo-java`
4. Set final version number in `build.gradle` and remove the `SNAPSHOT` tag
5. run `gradle clean build publish`
6. `cd ../mvn-repo`
7. Commit and push new files and directories to repository with the the following commit message format
    
    new scenarioo-java version x.y.z
8. Bump version in `build.gradle` to next patch release and add `SNAPSHOT` tag (used to mark that this API release is not a final version when published to the maven repository)

**Development release**
If your API is only for the current development branch, push a snapshot release to the maven repository.

# GIT Usage

As a repository we use GIT on github.

Our repository is located here:
https://github.com/scenarioo/scenarioo

The eclipse installation has EGit as plugin installed for checkouts and commits directly from the IDE.
But this is not recommended to use since we had a lot of problems with using it.

Better is the integration of GIT in the WebStorms development IDE, it is recommended to use this, also for commiting changes outside of the client.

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

# Howto develop and start the REST server

TODO

# Howto use Yeoman, Grunt, Bower, Karma for Angular JS client

For installations see: http://yeoman.io/ (on our VM just run the update script)
For usage with angular JS see the following recommended tutorial:
http://newtriks.com/2013/06/11/automating-angularjs-with-yeoman-grunt-and-bower/

## How to build, test and run the client

Go to the client directory ~/Code/scenarioo/scenarioo-client

### Download needed node.js modules
Installs dependencies (mainly tools) as configured in `package.json`. They are placed in the folder `node_modules`.
> npm install

### Download client dependencies
Installs client dependencies (e.g. angular, bootstrap) as configured in bower.json. They are placed in `app/components`.
> bower install

Make sure you execute this line the first time you check out the code or after moving the client directory:
> grunt build --force

### Run unit tests
Run them once:
> grunt test:unit

Run them every time a file changes:
> grunt test:unitwatch

see also [Webstorm](./Development-Environment#webstorm)

### Start client for development
If you use this command, each client file change is monitored and the browser is automatically updated.
> grunt server

### Webstorm
Run unit tests every time a file changes:
```
File/Settings ... / External Tools / +
Name: grunt test:unitwatch
Program: grunt
Parameters: test:unitwatch
Working directory: <scenarioo-client>

run unitwatch by: Tools / grunt test:unitwatch
```

# Build WAR file for Server deployement
The following command creates a war file which contains the server and the client code.

> gradlew war

# Develop using the scenarioo virtual machine
[see here](Scenarioo-development-virtual-machine)
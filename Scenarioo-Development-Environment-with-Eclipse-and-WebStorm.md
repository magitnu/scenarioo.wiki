Currently we try to migrate to a new developer setup using IntelliJ Ultimate, as described here:


This page contains the old development environment setup instructions (until the new setup is tested and accepted).


## General

* As the code is hosted on GitHub, you need **[git](http://git-scm.com/download)**. Keep in mind to **always commit with Unix style line endings**, also if you are working on Windows. See more hints about git usage below at the end of this this page.
* Our build uses Gradle, but you **do not need to install Gradle**, as we use the [Gradle Wrapper](http://www.gradle.org/docs/current/userguide/gradle_wrapper.html)

## Client Development

For the client side of Scenarioo, you need to install these tools:

### Node.js

Official Download: http://nodejs.org/download (Windows, Mac, Linux Source)

Install gulp, bower, PhantomJS globally:
`npm install -g gulp bower phantomjs`

_Use the latest versions of nodejs / npm / bower and you should be fine. If you discover that something does not work with the latest version and you have to fix it, please inform the community about it so that they have a chance to upgrade their tools.



### IDE for web development (old)

You can use your favourite Web IDE. It's best to use one that can check your JavaScript code against our `.eslintrc` file. We use [WebStorm](http://www.jetbrains.com/webstorm/).

> See also [WebStorm IDE Settings](WebStorm-IDE-Settings).

## Server AND Java library Development (old)

For the server side and for working on the java writer library, that also defines the scenarioo documentation format, you need to install these tools:

* **JDK 7** (currently we try to be backward compatible with 1.7 for those projects that can not yet use java 1.8)
* **[Eclipse IDE for Java EE Developers](http://www.eclipse.org/downloads/)** (Kepler) with these additional Plugins:
  * **Gradle IDE** (only pick this one!) from update site `http://dist.springsource.com/release/TOOLS/gradle`. Import the scenarioo root folder and all sub-projects into Eclipse using "Import Gradle Project".
  * All developers have to use same formatting and other java settings in eclipse, as explained here: https://github.com/scenarioo/scenarioo/wiki/Eclipse-IDE-Settings
* **[Tomcat 7](http://tomcat.apache.org)** (running on port 8080)
  * Add the server to the _Servers_ view in Eclipse and publish the _scenarioo-server_ under the path _/scenarioo_ (should be correct by default).
 
> See [Eclipse IDE Settings](Eclipse-IDE-Settings)

# GIT Usage, Settings and Tools

As a repository we use GIT on github.

Our major repositories are located here:
https://github.com/scenarioo/scenarioo
https://github.com/scenarioo/scenarioo-java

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
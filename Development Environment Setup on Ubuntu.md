# Git

```
sudo npm install git
```

# NPM

Install node.js from Chris Leas PPA repository (see also [http://askubuntu.com/a/83290](http://askubuntu.com/a/83290)):

```
sudo add-apt-repository ppa:chris-lea/node.js
sudo apt-get update
sudo apt-get install nodejs
```

To prevent problems with access rights of globally installed node modules (the ones where use use `npm install -g`) we suggest to create your own folder for storing global modules. One way to achieve this is to create a folder in your home directory and set it as the prefix for global npm installs. The idea is inspired by this [Stackoverflow post](http://stackoverflow.com/a/21712034/581553).

```
mkdir ~/.npm_global
sudo npm config set prefix ~/.npm_global -g
```

If you did this, the binaries that npm installs globally (typically `grunt` for example) will be linked from `~/.npm_global/bin`. Therefore you have to add this path to your `PATH` variable. You can do this by adding the following line to `~/.bash_aliases`.

```
export PATH="$PATH:$HOME/.npm_global/bin"
```

Now you are ready to install the few global node modules that we need for Scenarioo.

```
npm install -g yo grunt-cli bower phantomjs
```

If you did not clone the Scenarioo repo yet, do so now:

```
git clone https://github.com/scenarioo/scenarioo.git scenarioo
```

Next, install the local modules needed by the Scenarioo client. For this, you have to navigate to the `scenarioo/scenarioo-client` folder that you checked out. Then execute:

```
npm install
```

# Build with Bower and Grunt

If this worked so far without ugly error messages, it looks all fine. Install the bower dependencies now:

```
bower install
```

Now you are ready to run the grunt build. Quickly test whether this works by running the unit tests as follows:

```
grunt test:unit
```

Also have a look at the [client build section](https://github.com/scenarioo/scenarioo/wiki/Development-Environment#howto-use-yeoman-grunt-bower-karma-for-angular-js-client) of the Develpment Environment page.

# Java Development Kit

```
sudo apt-get install openjdk-6-jdk
```

# Tomcat

```
sudo apt-get install tomcat7
```

Also add Tomcat as a server in Eclipse. You will probably find it under `/usr/share/tomcat7`. In case of any trouble, have a look [here](http://gridlab.dimes.unical.it/lackovic/eclipse-tomcat-ubuntu-jersey/).

# IDEs and Browsers

If you want to use the same tools that the Scenarioo core developers use, install these:

* Eclipse Luna
  * Add the Gradle plubing (http://dist.springsource.com/release/TOOLS/gradle, only select Gradle IDE).
  * Import the project using `File` -> `Import...` -> `Gradle` -> `Gradle Project`. Browse to the location where you checked out the Scenarioo repository. Click `Build Model`. Then select all projects except `scenarioo-client` and import them.
* WebStorm 9
* Firefox and Google Chrome

This Page describes setup and important usage information about development environment.

# Setting up your own development environment

Install these tools, if you don't have them yet on your machine:

**General**

* **[git](http://git-scm.com/download)** (always commit with Unix style line endings)

**Client Development**

* **[node.js](http://nodejs.org/download)** (also contains _npm_, the _node package manager_)
  * **yoman, grunt, bower, PhantomJS**: `npm install -g yo grunt-cli bower phantomjs`
* **Ruby** (will probably be removed with Issue #105)
  * **Compass**: `gem install compass`

**Server Development**

* **[Eclipse IDE for Java EE Developers](http://www.eclipse.org/downloads/)** (Kepler) with these additional Plugins:
  * **Gradle IDE** (only pick this one!) from update site `http://dist.springsource.com/release/TOOLS/gradle`. Import the scenarioo root folder and all sub-projects into Eclipse using "Import Gradle Project".
  * **lombok**: by running the lombok.jar that you'll find here: http://projectlombok.org/download.html
* Web-IDE, i.e. WebStorm or your favourite text editor ;-)
* ... what else?

Note that you do not need to install gradle, as we use the [Gradle Wrapper](http://www.gradle.org/docs/current/userguide/gradle_wrapper.html)


# Using our virtual machine
##  VM Installation

We develop in an Ubuntu VM.
Setup by: Benjamin Müller and Sandra Weber

1. Download and install Oracle VM VirtualBox:
https://www.virtualbox.org/wiki/Downloads

2. Copy the VM from:
TODO currently there is no actual image available for download, please ask one of the other developers to hand you a VM over.

**IMPORTANT note to all developers when copying a VM to somebody else:** 
Make sure that the VM copy does not contain any private passwords or other confidential data!
For example check and clean the following places before copying your VM:
  * directory ~/.ssh: remove it, could contain keys or even passwords

##  VM Configuration (Personalization)

After copying the VM and starting it you have to personalize your VM as follows:

1. Setting your GIT account username and email to use, type the following in the command line:

  > git config --global user.name "yourgitusername"

  > git config --global user.email "youremail@yourdomian.com"

That's it so far. You can check the config settings with `git config -l`.

That should be everything.

## VM/IDE Updates shared between Developers

Important changes to the VM will be shared between developers as VM update scripts, you can find these in our git repository under ~/Code/scenarioo/vm-update-scripts. To run newly added update scripts after each update, you should consider the following steps:

1. this step is only necessary, if you do not have a file ".updatevm.log" in your home directory on your VM yet:
if this file is missing (check it!) you first have to decide on your own, which of the update scripts have not yet been executed for your VM installation and execute the appropriate scripts. After that you can run the script scenarioo/helper-scripts/updatevm-add-previously-executed.sh. This will mark all the currently available scripts as already executed in the file .updatevm.log in your home directory.

2. From now on you are prepared to simply call scenarioo/helper-scripts/updatevm.sh after each repository update to bring you VM to the appropriate updated/changed state to happily continue developing.

Please make sure, that if you make an important change in the development environment to document it on this WIKI page and to provide an appropriate update script to the other developers by checking it in under scenarioo/vm-update-scripts. 

### Rules / Guidelines / Checklist for VM Update Scripts

#### VM-Update-Scripts Directory Switching Guidelines
The scripts should not switch to a different directory and have to be written in such a way that they work no matter from which directory they are called (or assume "~/Code/scenarioo" as the working directory, because the updatevm.sh-Script starts from this directory. But this might be error-prone, because a preceeding script might have changed this directory location, even though a script should not do that).

Therefore please adhere to the following directory switching guidelines in your script:
1. Do not assume any directory location the script must be running in. If the directory location is important to your script, then start with a "cd"-Command switching to the appropriate directory.
2. If your script had to switch the directory location, then let your script finally switch back to "~/Code/scenarioo" when finished, just in case that a following script assumes to be in that directory (where updatevm.sh is starting).

#### VM-Update-Scripts Naming Guidelines
Adhere to the naming used in previous update scripts:
 * Always start with "update_yyyy_mm_dd_nnn"
   * where yyyy_mm_dd is the current date (today, when you created the update script) 
   * and nnn is the number of the update script on that day (starting with '001', increased by one for each new update script on that same day).
 * After the unique name prefix "update_yyyy_mm_dd_nnn", a short description should follow describing what the update script does.

#### VM-Update-Scripts Checkin Guidelines
Finally do not forget to change the execution flag of your script and to check that it runs properly using "updatevm.sh" from helper-scripts, before committing your script to the repository

# GIT Usage

As a repository we use GIT on github.

Our repository is located here:
https://github.com/forkch/ngUSD

The eclipse installation has EGit as plugin installed for checkouts and commits directly from the IDE.
But this is not recommended to use since we had a lot of problems with using it.

Better is the integration of GIT in the WebStorms development IDE, it is recommended to use this, also for commiting changes outside of the client.

Sometimes we probably will also have to use command line GIT tooling.

## Important GIT commands
We will document important GIT commands that we need here.

### Checkout latest changes from repository

  > git pull

### Commit your changes to the repository

1. adding/removing files to the index:

  > git add <dateiname>
  > git add *
  > git rm <dateiname>

2. commiting your changes

  > git commit -m "some description of your commit"

3. pushing all your commits to the remote repository
 
  > git push origin master 

## Graphical GIT-Tools
After execution of the appropriate VM-Updatescript there are three graphical git tools installed
  * gitk : Very rich functionality
  * gitg : Simple git interface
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
The following command creates a war file under `~/Code/ngUSD/ngUSD-server/build/libs` which contains the server and the client code.
> cd ~/Code/ngUSD/ngUSD-server

> gradle war
This Page describes setup and important usage information about development environment.

# VM Installation

We develop in an Ubuntu VM.
Setup by: Benjamin Müller and Sandra Weber

1. Download and install Oracle VM VirtualBox:
https://www.virtualbox.org/wiki/Downloads

2. Copy the VM from:
TODO URL ergänzen

# VM Configuration (Personalization)

After copying the VM and starting it you have to personalize your VM as follows:

1. Setting your GIT account username and email to use, type the following in the command line:

  > git config --global user.name "yourgitusername"

  > git config --global user.email "youremail@yourdomian.com"

That's it so far.

Remark: As soon as this procedure becomes more difficult, we should introduce a script for personalising the VM.

# VM Updates

Important changes to the VM will be shared between developers as VM upodate scripts, you can find these in our git repository under ~/Code/ngUSD/vm-setup-scripts. Just update the folder and run all scripts in alphabetical/temporal-order.

# GIT Usage

As a repository we use GIT on github.

Our repository is located here:
https://github.com/forkch/ngUSD

The eclipse installation has EGit as plugin installed for checkouts and commits directly from the IDE.
Sometimes we probably will also have to use command line GIT tooling.

## Important GIT commands
We will document important GIT commands that we need here.

### Checkout latest changes from repository

  > git pull

### Commit your changes to the repository

1. adding/removing files to the index::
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

# Howto use Yeoman, Grunt, Bower, Karma for Angular JS client

For installations see: http://yeoman.io/ (on our VM just run the update script)
For usage with angular JS see the following recommended tutorial:
http://newtriks.com/2013/06/11/automating-angularjs-with-yeoman-grunt-and-bower/

## How to build, test and run the client

Go to the client directory ~/Code/ngUSD/ngUSD-client

### Download needed node.js modules
Use following command on command line
> npm install

### Build the client
Use following command on command line
> bower install

### Running e2e webtests with karma
Use following command on command line
> grunt karma

### Start webserver with client
Use following command on command line
> grunt server


# REST implementation
## compilation problems, wadl modifications, execute in eclipse:
1. select ngUSD-server/Run As/Maven clean
2. select ngUSD-server/Run As/Maven generate-sources
3. done

 - manual test: http://localhost:8080/ngUSD-server/rest/echo?resourceParam=x&methodParam=y 
 - request/response monitoring: use Eclipse/Window/Preferences/Run-Debug/TCP-IP Monitor

## Files:
Files:
 - /ngUSD-server/src/main/wadl/examples.wadl defines our REST services -> 
 - /ngUSD-server/src/main/resources/rest/xsd/examples.xsd defines data structure for POST requests and responses
 - /ngUSD-server/src/main/java/org/ngusd/rest/examples/EchoImpl.java rest service implementation
 - /ngUSD-server/target/generated-sources/cxf/org/ngusd/rest/generated/examples/Echo.java generated service interface
 - /ngUSD-server/target/generated-sources/cxf/org/ngusd/rest/generated/examples/model/EchoItem.java generated data structure, from examples.xsd
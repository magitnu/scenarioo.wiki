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

That's it so far. You can check the config settings with `git config -l`:

Remark: As soon as this procedure becomes more difficult, we should introduce a script for personalising the VM.

# VM Updates

Important changes to the VM will be shared between developers as VM update scripts, you can find these in our git repository under ~/Code/ngUSD/vm-setup-scripts. Just update the folder and run all scripts in alphabetical/temporal-order.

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

Go to the client directory ~/Code/ngUSD/ngUSD-client

### Download needed node.js modules
Use following command on command line
> npm install

### Build the client
Use following command on command line
> bower install

Make sure you execute this line the first time you check out the code or after moving the client directory:
> grunt build --force

### Run unit tests
Run them once:
> grunt test:unit

Run them every time a file changes:
> grund test:unitwatch

Or create a run-target in webstorm:
http://blog.jdriven.com/2013/05/integrating-karma-testacular-test-runner-in-webstorm-idea/

### Start webserver with client
Use following command on command line
> grunt proxy server

The proxy is needed to proxy the REST calls to the tomcat server where the REST services are running.

# Build WAR file for Server deployement

The following command creates a war file under `~/Code/ngUSD/ngUSD-server/build/libs` which contains the server and the client code.
> cd ~/Code/ngUSD/ngUSD-server

> gradle war
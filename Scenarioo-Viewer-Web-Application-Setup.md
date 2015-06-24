# Use as docker image

Instead of installing the Scenarioo Viewer web app by yourself (as described below) you can simply run scenarioo as a docker image: See [Scenarioo Viewer Docker Image](Scenarioo-Viewer-Docker-Image) for instructions.

# Download as WAR

The latest stable Scenarioo web application WAR file can be downloaded from the release section:
[Scenarioo Webapplication Releases](https://github.com/scenarioo/scenarioo/releases)

Scenarioo requires Java 6 or higher.

# Installation and Setup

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
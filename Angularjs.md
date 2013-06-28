# Basic Information
www.angularjs.org

# Configuring grunt
Grunt is the build tool in the yeoman suite. It also includes a webserver which can be started with **grunt server** on the command line.

Cross domain problems occur when using the grunt webserver (which runs e.g. on port 9000) and trying to consume REST-services which run e.g on port 8080. The following tutorial recommends using a proxy mechanism to circumvent these problems. 
http://exposure101-development.blogspot.de/2013/04/complete-end-to-end-setup-google-app.html

The proxy redirects all URLs with **/ngUSD-server/rest** in the path to the tomcat on port 8080 and all other requests to the grunt server on port 9000.

Using this approach the grunt webserver has to be started using **grunt proxy server** and the application will be available under http://localhost:8050


# Accessing RESTful resources
To access RESTful resources from the client use the ngResource service provided by angular.

http://docs.angularjs.org/api/ngResource.$resource

# Use YO to generate new components
Enter **/yo/** and select the generator you need (e.g. controller).
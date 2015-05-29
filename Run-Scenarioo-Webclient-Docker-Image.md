# Webclient as Docker Image

Scenarioo provides a Docker Image to run the Scenarioo Webclient on your local machine, on a server or somewhere in the cloud. This page describes, how to build the image, how to run it and how to publish it. The documentation about Docker can be found on [here](https://docs.docker.com/).

To either build or run the Scenarioo docker image it is necessary to install Docker. Visit the [installation page](https://docs.docker.com/installation/) for installation guides. The following instructions are valid and tested in an Ubuntu environment.

## Run Scenarioo
You want to set up the scenarioo infrastructure and run the Scenarioo webapp? It's a one-liner:

1. Run `sudo docker run -it --rm --name scenarioo -p 8080:8080 -v $(pwd)/scenarioDocuExample:/doku scenarioo/webapp:2.0.1`  
_--name_ - defines a name for the container (= running image)  
_-p_ - maps a port of your host OS to the container internal port.  
_-v_ - defines where the Sceanrioo-Docu-Directory is located (watch out: if you use $(pwd) you have to run the command in a specific directory)  
2. Access [http://localhost:8080/scenarioo/](http://localhost:8080/scenarioo/) to verify the running webclient.
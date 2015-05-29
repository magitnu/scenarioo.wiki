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

## Build Scenarioo Image
Creating a Docker image means to create a ready-to-run-artifact. This contains setting up the infrastructure, install the scenarioo-war and configure the webapp. This process can be made manually or can be registered as a task on your CI.

1. Checkout the Scenarioo Repository. You find the necessary Dockerfile in the root-directory 'scenarioo-deploy'.
2. Locate the scenarioo.war you want to deploy
3. Asure that the Dockerfile and the scenarioo.war are located in the same directory. The names of the file have to be exactly as described.
4. Open a bash and move to the directory, which contains the files (`cd ./?/?`)
5. Now run the following command:  
`sudo docker build -t scenarioo/webapp:2.0.1 .`  
build is the docker command and the -t options allows to tag/name the created image (repository/artifact:tag). For more options view the docs.
6. Use `sudo docker images` to verify the existens of the created image
7. Now your are ready to run (see "Run Scenarioo") or push (see "Push image to Dockerhub") your image.

## Push image to Dockerhub
To make an image public available it is necessary to push it to the Dockerhub. As soon an images is public available on Dockerhub it can be run from everywhere without even pulling it in advance. Just run it as described (see "Run Scenarioo").  
  
1. Open a bash an check that the docker image is listed on the working machine:  
`sudo docker images`
2. Run `sudo docker login` for authentication. You will be asked for the username (scenarioo) and the password.
3. Run the command: `sudo docker push scenarioo/webapp:2.0.1`
4. Check [Dockerhub](https://hub.docker.com) to verify the image.

Check the docs for furthermore actions like deleting, tagging and other commands on images.
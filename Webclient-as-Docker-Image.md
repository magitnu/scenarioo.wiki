# Webclient as Docker Image

Scenarioo provides a Docker Image to run the Scenarioo Webclient on your local machine or somewhere in the cloud. This page describes, how to build the image and how to run it. The documentation about Docker can be found on [https://docs.docker.com/](https://docs.docker.com/).

To either build or run the Scenarioo Docker Image it is necessary to install Docker. Visit the [installation page](https://docs.docker.com/installation/) for installation docs. The following instructions are valid and tested on an Ubuntu environment.

## Run Scenarioo


## Build Scenarioo Image
1. Checkout the Scenarioo Repository. You find the necessary Dockerfile in the root-directory 'scenarioo-deploy'.
2. Locate the scenarioo.war you want to deploy
3. Asure that the Dockerfile and the scenarioo.war are located in the same directory. The names of the file have to be exactly as described.
4. Open a bash and move to the directory, which contains the files (cd ./?/?)
5. Now run the following command:  
`sudo docker build -t scenarioo/webapp:2.0.1 .`  
build is the docker command and the -t options allows to tag/name the created image (repository/artifact:tag). For more options view the docs.
6. Use `sudo docker images` to verify the existens of the created image
7. You now ready to run (see "Run Scenarioo") or push (see "Push image to Dockerhub") your image.

## Push image to Dockerhub
1. Open a bash an check that the docker image is listed on the working machine: `sudo docker images`
2. Run `sudo docker login` for authentication. You will be asked for the username (scenarioo) and the password.
3. Run the command: `sudo docker push scenarioo/webapp:2.0.1`
4. Check [Dockerhub](https://hub.docker.com) to verify the image.

Check the docs for furthermore actions like deleting, tagging, etc.
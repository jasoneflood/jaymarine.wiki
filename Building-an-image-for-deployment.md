# Connecting to docker

To push images to Docker Hub, you will need to sign in with a Docker account.

Open the Docker Dashboard.

Select Sign in at the top-right corner.

If needed, create an account and then complete the sign-in flow.

Once you're done, you should see the Sign in button turn into a profile picture.

## Create an image repository

Go to [Docker Hub](https://hub.docker.com/).

Select Create repository.

On the Create repository page, enter the following information:

Repository name - getting-started-todo-app
Short description - feel free to enter a description if you'd like
Visibility - select Public to allow others to pull your customized to-do app
Select Create to create the repository.

## Build and push the image

Now that you have a repository, you are ready to build and push your image. An important note is that the image you are building extends the Node image, meaning you don't need to install or configure Node, yarn, etc. You can simply focus on what makes your application unique.

A Dockerfile is a text-based script that provides the instruction set on how to build the image. For this quick start, the repository already contains the Dockerfile


## CLI
To get started, either clone or [download the project as a ZIP file](https://github.com/docker/getting-started-todo-app/archive/refs/heads/main.zip) to your local machine.

` 
git clone https://github.com/docker/getting-started-todo-app


`
And after the project is cloned, navigate into the new directory created by the clone:

`
cd getting-started-todo-app
`

Build the project by running the following command, swapping out DOCKER_USERNAME with your username.

`
 docker build -t DOCKER_USERNAME/getting-started-todo-app .
`

To verify the image exists locally, you can use the docker image ls command:

` docker image ls`

To push the image, use the docker push command. Be sure to replace DOCKER_USERNAME with your username:

` docker push DOCKER_USERNAME/getting-started-todo-app`

## Publishing ports

Publishing a port provides the ability to break through a little bit of networking isolation by setting up a forwarding rule. As an example, you can indicate that requests on your host’s port 8080 should be forwarded to the container’s port 80. Publishing ports happens during container creation using the -p (or --publish) flag with docker run. The syntax is:

`docker run -d -p HOST_PORT:CONTAINER_PORT nginx`

HOST_PORT: The port number on your host machine where you want to receive traffic
CONTAINER_PORT: The port number within the container that's listening for connections

### Publishing All Ports

When creating a container image, the EXPOSE instruction is used to indicate the packaged application will use the specified port. These ports aren't published by default.

With the -P or --publish-all flag, you can automatically publish all exposed ports to ephemeral ports. This is quite useful when you’re trying to avoid port conflicts in development or testing environments.

For example, the following command will publish all of the exposed ports configured by the image:

`docker run -P nginx`

## Use Docker compose

Create a new directory and inside that directory, create a compose.yaml file with the following contents:

`
services:
  app:
    image: docker/welcome-to-docker
    ports:
      - 8080:80
`

he ports configuration accepts a few different forms of syntax for the port definition. In this case, you’re using the same HOST_PORT:CONTAINER_PORT used in the docker run command.

Open a terminal and navigate to the directory you created in the previous step.

Use the `docker compose up` command to start the application.

# Createing a Jay Marine Image

This Dockerfile contains instructions for building an image based on the openjdk:17 image from [Docker Hub](https://hub.docker.com/). When you run a container from this image, Docker copies the contents of your project's output directory to the /tmp directory in the container (in this case, the output directory contains the main class HelloWorld.class). Then Docker sets the current working directory to /tmp and runs java HelloWorld. As a result, you should see Hello, World! printed to the container log.

`
FROM openjdk
ADD . /dir
WORKDIR /dir
COPY ./test-1.0.1.jar /dir/test-1.0.1.jar
ENTRYPOINT ["java", "-jar", "/dir/test-1.0.1.jar"]
`





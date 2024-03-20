# Dockerfile
A Dockerfile is a set of instructions for creating Docker images, which are self-contained packages enabling easy deployment and execution of applications in consistent environments.

## Definition

> A Dockerfile is a set of instructions for creating Docker images, which are self-contained packages enabling easy deployment and execution of applications
in consistent environments.

This short sentence describes Dockerfiles pretty well. However there is more to it. A Dockerfile is a plain text file that serves like a blueprint for building a Docker image. It contains series of instructions, each representing a discrete action. For this, instructions are used, like `CMD`. `CMD` instructs the Dockerfile to execute a default command automatically when the line is read and executed. This command defines the primary process that runs within the container. All these instructions are executed by the Docker daemon. This allows the encapsulation of an application or service with the goal being, to generate a reproducible and self-contained image. 

## Instructions

As mentioned, before the Dockerfile contains a series of instructions. These instructions allow the Docker daemon to execute certain tasks/commands and access files. I've only mentioned one instruction so far, that being `CMD`, which allows the Docker daemon to execute default commands. There are many more and I will list some of them here:

Instructions in a Dockerfile are the building blocks used to define the steps needed to create a Docker image. Each instruction serves a specific purpose in configuring the image and defining its behavior when containers are instantiated from it. Here are some common instructions used in Dockerfiles:

1. **FROM**: Specifies the base image to use for the Docker build, for example `portainer`. Every Dockerfile must start with a `FROM` instruction, this `FROM` instruction indicates the start for the image build process.

2. **RUN**: Executes commands inside the Docker image during the build process. It's commonly used for installing packages, setting up dependencies, and performing other build-time tasks.

3. **COPY** / **ADD**: Copies files and directories from the host machine into the Docker image. `COPY` is preferred for copying local files, while `ADD` can handle URLs and automatically unpack compressed files.

4. **WORKDIR**: Sets the working directory inside the Docker image where subsequent instructions will be executed. It's similar to the `cd` command in shell scripts.

5. **CMD**: Specifies the default command to run when a container is started from the image. It defines the primary process for the container. Only the last `CMD` instruction in a Dockerfile is effective.

6. **EXPOSE**: Documents which network ports the container listens on during runtime. It does not actually publish the ports, but it's used to inform users about the intended network ports for the container.

7. **ENV**: Sets environment variables inside the Docker image. These variables can be used to configure the behavior of applications running inside the container or to pass runtime configuration.

8. **ENTRYPOINT**: Similar to `CMD`, but it provides a way to configure a container that will run as an executable. The specified command or script is the entry point for the container, and `CMD` values are treated as arguments to `ENTRYPOINT`.

9. **VOLUME**: Creates a mount point with the specified name and marks it as externally mountable. It's used to allow persistent storage or to share data between containers or between a container and the host system.

These instructions, along with others, allow developers to define the environment, dependencies, and behavior of their applications within Docker containers, providing a standardized and portable way to package and deploy software.

## Usecases
## Examples
## Basic setup: Docker environment over Dockerfile
# Dockerfile
A Dockerfile is a set of instructions for creating Docker images, which are self-contained packages enabling easy deployment and execution of applications in consistent environments.

## Definition

> A Dockerfile is a set of instructions for creating Docker images, which are self-contained packages enabling easy deployment and execution of applications
in consistent environments.

This short sentence describes Dockerfiles pretty well. However there is more to it. A Dockerfile is a plain text file that serves like a blueprint for building a Docker image. It contains series of instructions, each representing a discrete action. For this, instructions are used, like `CMD`. `CMD` instructs the Dockerfile to execute a default command automatically when the line is read and executed. This command defines the primary process that runs within the container. All these instructions are executed by the Docker daemon. This allows the encapsulation of an application or service with the goal being, to generate a reproducible and self-contained image. 


## Usecases
## Examples
## Basic setup: Docker environment over Dockerfile
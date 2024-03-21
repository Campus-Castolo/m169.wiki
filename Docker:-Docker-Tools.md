# Docker Tools
Here I will just list some useful Docker Tools.

## Docker Management Tool: Portainer
### What is Portainer:
Portainer is a lightweight management UI which allows you to easily manage your Docker environments, clusters, containers, images, volumes, networks, and more through a web-based interface.

### What does Portainer do:
Portainer provides a user-friendly interface for managing Docker containers, making it easier to deploy, monitor, and manage containerized applications. It allows users to perform tasks such as creating and managing containers, inspecting container logs, managing volumes and networks, and even deploying and managing containerized applications across multiple Docker hosts or clusters.

### Portainer Setup
```
docker run -d -p 9000:9000 --name=portainer --restart=always -v /var/run/docker.sock:/var/run/docker.sock portainer/portainer
```
This command runs Portainer as a Docker container with a persistent volume mapping to the Docker socket, allowing it to manage the Docker environment. It exposes Portainer's web interface on port 9000 of the host machine.

## Docker Management Tool: Shipyard
### What is Shipyard:
Shipyard is an open-source, web-based user interface for managing Docker resources. It provides a graphical interface for managing Docker containers, images, volumes, networks, and more, making it easier to deploy and manage containerized applications.

### What does Shipyard do:
Shipyard allows users to manage Docker containers and resources through a user-friendly web interface. It provides features such as container visualization, resource monitoring, container lifecycle management, and multi-host management. Users can deploy, scale, and monitor containerized applications across multiple Docker hosts or clusters using Shipyard.

### Shipyard Setup
```
docker run -d --name shipyard --privileged -v /var/run/docker.sock:/var/run/docker.sock shipyard/shipyard:latest server
```
This command runs Shipyard as a Docker container with access to the Docker socket, allowing it to manage Docker resources. Shipyard's web interface can be accessed through a browser after running this command.
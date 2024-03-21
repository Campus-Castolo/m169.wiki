# Docker Tools
Here I will just list some useful Docker Tools.

## Docker Management Tool: Portainer
### Portainer: What is Portainer
Portainer is a lightweight management UI which allows you to easily manage your Docker environments, clusters, containers, images, volumes, networks, and more through a web-based interface.

### Portainer: What does Portainer do
Portainer provides a user-friendly interface for managing Docker containers, making it easier to deploy, monitor, and manage containerized applications. It allows users to perform tasks such as creating and managing containers, inspecting container logs, managing volumes and networks, and even deploying and managing containerized applications across multiple Docker hosts or clusters.

### Portainer: Setup
```
docker run -d -p 9000:9000 --name=portainer --restart=always -v /var/run/docker.sock:/var/run/docker.sock portainer/portainer
```
This command runs Portainer as a Docker container with a persistent volume mapping to the Docker socket, allowing it to manage the Docker environment. It exposes Portainer's web interface on port 9000 of the host machine.

---

## Docker Management Tool: Shipyard
### Shipyard: What is Shipyard
Shipyard is an open-source, web-based user interface for managing Docker resources. It provides a graphical interface for managing Docker containers, images, volumes, networks, and more, making it easier to deploy and manage containerized applications.

### Shipyard: What does Shipyard do
Shipyard allows users to manage Docker containers and resources through a user-friendly web interface. It provides features such as container visualization, resource monitoring, container lifecycle management, and multi-host management. Users can deploy, scale, and monitor containerized applications across multiple Docker hosts or clusters using Shipyard.

### Shipyard: Setup
```
docker run -d --name shipyard --privileged -v /var/run/docker.sock:/var/run/docker.sock shipyard/shipyard:latest server
```
This command runs Shipyard as a Docker container with access to the Docker socket, allowing it to manage Docker resources. Shipyard's web interface can be accessed through a browser after running this command.

---

## Docker Management Tool: Docker Machine

### Docker Machine: What is Docker Machine
Docker Machine is a tool that automates the process of creating Docker hosts (virtual machines with Docker installed). It enables users to provision and manage multiple Docker hosts on local or remote environments, allowing for easy deployment of containerized applications across different infrastructure providers.

### Docker Machine: What does Docker Machine do
Docker Machine simplifies the process of setting up Docker environments by automating the creation of Docker hosts. It supports various virtualization and cloud platforms, including VirtualBox, VMware, Hyper-V, AWS, Azure, and more. Docker Machine allows users to create, manage, and connect to Docker hosts with a single command, enabling them to quickly deploy and manage containerized applications across different environments.

### Docker Machine: Setup
To install Docker Machine, you can use the following command:
```
curl -L https://github.com/docker/machine/releases/download/v0.16.2/docker-machine-$(uname -s)-$(uname -m) >/tmp/docker-machine && \
chmod +x /tmp/docker-machine && \
sudo cp /tmp/docker-machine /usr/local/bin/docker-machine
```
This command downloads the Docker Machine binary and installs it into the `/usr/local/bin` directory, making it available system-wide. After installation, you can use Docker Machine commands to manage Docker hosts.

---

### Docker Management Tool: Rancher
### Rancher: What is Rancher:
Rancher is an open-source platform that provides a complete solution for managing Kubernetes and containerized applications across multiple environments. It enables users to deploy, manage, and scale containerized applications with ease, offering features such as centralized management, multi-cluster orchestration, monitoring, and security.

### Rancher: What does Rancher do:
Rancher simplifies the deployment and management of Kubernetes clusters and containerized applications. It provides a user-friendly interface for provisioning and managing Kubernetes clusters on various infrastructure providers, including on-premises data centers, cloud providers, and hybrid environments. Rancher offers features such as centralized authentication, role-based access control (RBAC), monitoring, logging, and integrated CI/CD pipelines, making it easier for teams to collaborate and deploy applications efficiently.

### Rancher: Setup:
To deploy Rancher, you can use the following Docker command:
```
docker run -d --restart=unless-stopped -p 80:80 -p 443:443 rancher/rancher
```
This command runs Rancher as a Docker container, exposing its web interface on ports 80 and 443. Rancher can then be accessed through a web browser to set up and manage Kubernetes clusters and containerized applications.
# Docker
Docker is a platform that enables developers to package, distribute, and run applications and their dependencies in isolated containers, providing consistency across different environments.

## Definition
Docker is an open-source platform designed to simplify the process of deploying and managing application within isolated containers. Containers encapsulate all necessary components, such as libraries, dependencies and configuration files. This enables application to run consistently across different environments. Docker uses containerization technology in order to be lightweight, portable and scalable when deploying containers/services. This allows developers to package their own applications with everything they need to run efficiently.

## Functionality
As previously mentioned, Docker uses containerization technology to be lightweight, portable, and scalable when deploying containers/services. Let me go into more detail on how Docker really works.

Docker leverages operating system-level virtualization features, primarily relying on the Linux kernel's capabilities such as cgroups (control groups) and namespaces. These technologies enable Docker to create isolated environments called containers, each with its own filesystem, network interface, and process space. By utilizing these kernel features, Docker can efficiently allocate and manage system resources, ensuring that each container operates independently and securely without interference from other containers or the host system. This approach allows Docker to achieve lightweight virtualization, enabling rapid deployment, efficient resource utilization, and consistent behavior across diverse computing environments.

<img src="https://github.com/Campus-Castolo/m169/assets/125958687/0dc84b0d-4da7-47bf-8776-7f2394724ac3" alt="image" width="700" height="470">


- **libcontainer**: Docker's container runtime engine, managing process isolation, resource allocation, and network setup.
- **libvirt**: An API for managing virtual machines, enabling Docker to deploy containers on KVM-based virtual machines.
- **LXC (Linux Containers)**: An older containerization technology compared to Docker, providing container functionalities.
- **systemd-nspawn**: A command-line tool for creating and managing Linux namespaces, used by Docker to establish container isolation.
- **Linux kernel**: The core of the Linux OS, providing services like memory and process management, essential for Docker's operations.
- **cgroups (control groups)**: Linux kernel feature used by Docker to allocate and control resource usage among containers.
- **namespaces**: Linux kernel feature utilized by Docker to create isolated environments for processes, ensuring container separation.
- **Netlink**: Netlink sockets facilitating communication between user-space processes and the Linux kernel networking subsystem.
- **SELinux (Security-Enhanced Linux)**: Linux security module employed by Docker to enforce mandatory access control.
- **Netfilter**: Linux kernel framework utilized by Docker for packet filtering and network manipulation within containers.
- **capabilities**: Linux privileges granted to processes by Docker to enable specific actions within containers.
- **AppArmor**: Linux security framework used by Docker to enforce resource access policies and restrict container actions.

## Installation: Linux

**Installation:**

1. **Update Package Index:**
   Before installing Docker, it's recommended to ensure that your system's package index is up-to-date. Run the following command:
   ```
   sudo apt update
   ```

2. **Install Dependencies:**
   Docker requires a few dependencies to be installed. Install them by running:
   ```
   sudo apt install apt-transport-https ca-certificates curl software-properties-common
   ```

3. **Add Docker's Official GPG Key:**
   Docker provides packages signed with a GPG key for verification. Add this key to your system with:
   ```
   curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
   ```

4. **Add Docker Repository:**
   Add Docker's official repository to your system's package sources:
   ```
   sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
   ```

5. **Install Docker Engine:**
   Update your package index again, then install Docker:
   ```
   sudo apt update
   sudo apt install docker-ce
   ```

6. **Start Docker Service:**
   Once Docker is installed, start the Docker service and enable it to start on boot:
   ```
   sudo systemctl start docker
   sudo systemctl enable docker
   ```

7. **Verify Docker Installation:**
   Check if Docker is installed correctly by running:
   ```
   sudo docker --version
   ```

**Verification that it Works:**

1. **Run Docker Hello World:**
   Test your Docker installation by running the hello-world container:
   ```
   sudo docker run hello-world
   ```

   If Docker is configured correctly, you should see a message confirming that your installation is working.

2. **List Docker Images:**
   Check for any Docker images that are available locally:
   ```
   sudo docker images
   ```

   This command should list the hello-world image you just pulled, as well as any other images you may have.

3. **List Running Containers:**
   Verify that there are no running containers:
   ```
   sudo docker ps
   ```

If Docker is correctly installed and configured, this command should return an empty list since the hello-world container has already completed its execution.

## Installation: Windows

1. **Installation:**
   
   a. **Download Docker Desktop:** 
      - Go to the official Docker website at [https://www.docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop).
      - Click on the "Download Docker Desktop for Windows" button.
   
   b. **Run Installer:** 
      - Once the download is complete, run the Docker Desktop installer.
      - Follow the installation wizard instructions.
      - Accept the license agreement and choose the installation location.
   
   c. **Enable Hyper-V (if required):** 
      - Docker Desktop for Windows requires Hyper-V to be enabled.
      - If Hyper-V is not enabled, you'll be prompted to enable it during installation.
      - Follow the prompts to enable Hyper-V and restart your system if necessary.
   
   d. **Start Docker Desktop:** 
      - Once installation is complete, Docker Desktop will launch automatically.
      - If it doesn't, you can find and launch Docker Desktop from the Start menu.
   
   e. **Sign in (optional):**
      - Sign in with your Docker ID to access additional features like Docker Hub and Kubernetes integration.

2. **Verification:**

   a. **Check Docker Version:**
      - Open Command Prompt or PowerShell.
      - Type `docker version` and press Enter.
      - This command will display the installed Docker Engine version along with other relevant information.

   b. **Run Docker Hello World:**
      - In the same Command Prompt or PowerShell window, type `docker run hello-world` and press Enter.
      - Docker will pull the "hello-world" image from Docker Hub if it's not already available locally.
      - Once pulled, Docker will run a container with this image and display a "Hello from Docker!" message if everything is set up correctly.

   c. **Check Docker Containers:**
      - To verify that Docker is working properly, you can list all running containers.
      - Type `docker ps` and press Enter.
      - If Docker is running correctly, you should see the "hello-world" container listed in the output.
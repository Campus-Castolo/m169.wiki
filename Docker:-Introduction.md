# Docker
Docker is a platform that enables developers to package, distribute, and run applications and their dependencies in isolated containers, providing consistency across different environments.

## Definition
Docker is an open-source platform designed to simplify the process of deploying and managing application within isolated containers. Containers encapsulate all necessary components, such as libraries, dependencies and configuration files. This enables application to run consistently across different environments. Docker uses containerization technology in order to be lightweight, portable and scalable when deploying containers/services. This allows developers to package their own applications with everything they need to run efficiently.

## Functionality
As previously mentioned, Docker uses containerization technology to be lightweight, portable, and scalable when deploying containers/services. Let me go into more detail on how Docker really works.

Docker leverages operating system-level virtualization features, primarily relying on the Linux kernel's capabilities such as cgroups (control groups) and namespaces. These technologies enable Docker to create isolated environments called containers, each with its own filesystem, network interface, and process space. By utilizing these kernel features, Docker can efficiently allocate and manage system resources, ensuring that each container operates independently and securely without interference from other containers or the host system. This approach allows Docker to achieve lightweight virtualization, enabling rapid deployment, efficient resource utilization, and consistent behavior across diverse computing environments.

<img src="https://github.com/Campus-Castolo/m169/assets/125958687/0dc84b0d-4da7-47bf-8776-7f2394724ac3" alt="image" width="300" height="200">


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

## Use Cases

## Installation
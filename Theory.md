# Microservice architecture
![image](https://github.com/Campus-Castolo/m169/assets/125958687/a93278fe-910e-4050-b466-15e70d5f4e53)

## Definition Microservice
A microservice is a architecture type that has been packages into a container, those services are often used to provide a platform for an application. Good examples for microservices are Monitoring Software, DBMS Software and Serving Software like Apache or unicorn. 

So in short, microservices are independent, loosely coupled services centered around a product or business capability.

## Advantages of utilizing Microservices architecture
Utilizing microservices offers numerous advantages, providing a considerable degree of flexibility, redundancy, and monitoring capabilities, particularly when leveraging orchestration tools such as Red Hat OpenShift or Kubernetes. Allow me to illustrate this with an example: suppose you have a web application responsible for serving data from a database. If you observe that the application is not functioning correctly, you can investigate by checking the logs. In this scenario, you may discover that the database is not operating as expected. With microservices architecture, you can pinpoint the issue, navigate to the specific Database Container, and initiate a restart. Following the restart, the database resumes normal operation. This process showcases the simplicity and efficiency that microservices, coupled with orchestration tools, bring to system maintenance and troubleshooting.

## Drawbacks of Utilizing Microservices architecture
The drawbacks associated with microservices vary based on the scale of delivery, product, or business capability. However, there is a consistent challenge of increased complexity and a higher skill ceiling when it comes to managing and monitoring multiple microservices. Data management becomes more intricate as the delivery grows, and tests become more extensive. Additionally, security risks are heightened, as many microservices exhibit vulnerabilities in terms of security. Costs may also escalate due to the necessity for additional software for effective monitoring, management, and the overall lifecycle process of microservices, which is inherently expensive.

---

# Monolithic Service
![image](https://github.com/Campus-Castolo/m169/assets/125958687/5356b798-e60c-4c94-a871-3f4731b92f28)

## Definition Monolithic architecture
A Monolithic architecture means to have a giant unified codebase, with all functionality incorporated into one. So called All-in-one applications use monolithic architecture.

## Advantages of utilizing Monolithic architecture
With less complexity comes the benefit of simplicity; monolithic architecture is straightforward and unified in development structure, simplifying the overall application design and maintenance. Making the development and overall structure simpler comes with easier debugging and testing as well as performance optimization, because all services are running in one runtime environment.

## Drawback of utilizing Monolithic architecture
Utilizing a monolithic architecture can present challenges such as limited scalability, making it cumbersome to scale specific components independently; difficulties in maintenance and updates, requiring the redeployment of the entire monolith and causing potential disruptions; dependencies on a single technology stack, hindering the adoption of new technologies and making upgrades complex; development bottlenecks arising from the need for multiple teams to coordinate efforts on different parts of the application; limited deployment flexibility as monolithic applications are deployed as a single unit, posing challenges for organizations adopting continuous integration/continuous deployment practices; the risk of single points of failure due to tight coupling between functionalities, making the system less resilient; resource utilization inefficiencies, with the entire monolith requiring allocation of resources even if only a small part requires intensive processing; onboarding challenges for new developers due to the complexity of understanding the entire architecture and component interactions; limited technology diversity, restricting the use of different technologies within the system; and reduced agility in adapting quickly to changes in business requirements, as adding or modifying features may demand more time and effort compared to modular architectures.

---

# Services packages as containers
## How are services packages as containers
How are services packages as containers. How can I make a container myself. I will answer this here.

Before you can create a container, yourself you'll need to understand how a container is built up.
A container is built up of each dependency of your service/application, meaning runtime environment, libraries and configuration files. This containerization process provides a consistent and isolated environment for the application to run, irrespective of the underlying architecture.

Now you begin with creating a docker file; a docker file is written in yaml a language used for configuration files. In this file there are the underlying instructions for building a docker image. The Docker File includes information such as the base image, application code, dependencies, environment variables and any other configuration needed for the application.

You then build the docker image, this is done by using the docker engine to build the Docker File. The build process involves pulling all necessary dependencies (base images etc.).

The built docker image then gets pushed to a docker registry. A docker registry is a centralized platform/repository for storing and managing docker images.

You can then use these docker images as all-in-one services or based on the type of application you've written as a microservice.

---

# Infrastructure Automation
For a production environment automation is important, for example if a hot-fix or a patch for one of your applications has been released it's convenient for you to have a CI/CD Pipeline or something that can automate your environment. I will explain everything important about infrastructure automation.

* Cloud Computing
* Code Automation

## Cloud Computing
Cloud docker orchestration tools like RedHat OpenShift or AWS ECR (Elastic Container Repository) of course there are more but these are just to name a few. I will explain which aspects of cloud computing impact "Infrastructure automation" the most:

### Load Balancing and Performance Scaling
Load Balancing and Perfomance Scaling are one of the key-selling points for cloud computing, especially AWS or MS Azure. AWS is notorious for its easy to implement load balancing and performance scaling.

Since you can simply incorporate a load balancer into your infrastructure and let it distribute the load based on values like traffic, visitors or other miscellaneous values. Performance scaling is a little more difficult however still simple in its complexity it just needs more steps to setup.

### Monitoring and Alerting 
Same thing goes for monitoring resources in the cloud. AWS makes this immensely easy given you only focus your monitoring on resources based in the cloud and not for example external services.

Here you can just setup some metrics you want to monitor like traffic, RAM usage, CPU usage, etc. All of this can be configured in AWS Health or Cloud Watch. You can also directly configure alerts if a value/metric exceeds a certain threshold. You can set it up like so that it contacts you via email and even calls you on your phone directly

## Code Automation

### CI/CD
CI/CD stands for Continuous Integration/Continuous Deployment meaning that when new versions of one of your used applications you used for your infrastructure comes out it automatically pulls the new image from the designated container registry (Docker Hub, GCR) and deploys it onto your platform.

### Version Control
Version Control can be achieved by using a Git Version Control. You can use GitLab or GitHub (one of the most prominent) or alternatively you can use Bitbucket or Liquibase. I'd highly recommend GitHub because it makes CI/CD more intuitive since it has prefabricated workflows for AWS and Azure. Version Controlling code can be beneficial because if you made a mistake and accidentally pushed it to a repository you can go back and revert the change.

---

# Infrastructure Security
Especially in a production environment infrastructure security is one of the most important aspects. It's here to keep integrity, availability and protect user data. Here I will go over the essential key-points:

## Firewall & Reverse Proxy
Firewalls and Reverse Proxys are staple in securing your internet traffic and infrastructure from foreign interference. Here I will explain what they are and what they do.

### Firewall
A Firewall is software or hardware that checks packets for malicious contents. Initially, firewalls could only check up to OSI-layer 4, meaning that they could only operate on the transport layer. However, with next-gen firewalls (NGFWs), firewalls can operate in layers 3, 4, 5, 6, and 7. This means that NGFWs can operate on five layers in parallel, depending on the physical resources available. Additionally, a firewall is not only software; it is also a physical network device that you can place between the WAN and LAN to monitor and regulate internet traffic.

### Reverse Proxy
A Reverse Proxy acts as an intermediary. It directs traffic from source Any/0 to a specific address inside a protected network. For example, if you have a Web Server in a DMZ and you want it to access a DB Server inside a private subnet that is not directly accessible from the outside, you place a reverse proxy between them (logically speaking). Configure the reverse proxy to point to the destination address 192.168.0.0/32:[Port].


- User & Rights Management (optional)
- SSH
- Authentication & Authorization (optional)
- Reflection
- Questions
- References
- Examples

# User & Rights Management
User and rights management often done through a centralized IAM system like AWS IAM or AD DS. Used for restricting access to certain files, directories and physical locations.

## Concepts
User & Rights Management is a big area of expertise, hence people have created a rule of thumb of sorts. I will explain them here real quick:

### Least User Privilege
Users should always be assigned minimal permissions to everything only to an extent to which is doesn't pose a significant hinderance in work productivity. Meaning avoid giving users excessive privileges or additional ones, if really need be only give them provisional(temporary).

### RBAC 
RBAC is a principle that is also called `Role Based Access Control´. Giving a user/employee the appropriate access to what their role within the company represents. To really drive this home let me make an example: IAM (Identity Access Management) provided Jeremy with full control on his drive and only allows him to access the necessary tools he's qualified to deal with. Jeremy works in Human Resources and he only has access to Time Management tools and the employee database which has the employee's personal information in it and Jira for his tickets.

### User Lifecycle Management

User Lifecycle Management involves providing new employees/users with onboarding on compliance guidelines and the basic code of conduct. During this process, they are instructed on how to use their tools effectively to perform their jobs. 

Similarly, when users/employees exit the ecosystem/firm/company, an offboarding process is initiated. In this process, the user/employee's data is erased from the storage associated with their account, and their access privileges are revoked. According to company policy, personal employee data may be archived for up to 10 years. After this period, the employee's data may be permanently deleted. 

User Lifecycle Management also encompasses changes that users/employees undergo during their tenure in the firm/company. For instance, if Pascal, initially working in administration, transitions to becoming the head of client communications in the firm's client communications unit, he will experience a role change. In such cases, adjustments to privileges are made, granting additional access or restricting previous privileges as needed.
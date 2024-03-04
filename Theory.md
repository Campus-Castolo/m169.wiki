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

## SSH
SSH is a widely used remote access technology. Here I will explain it in detail

### Purpose
Secure Shell (SSH) stands as a stalwart in network security, functioning as a communication protocol tailored for managing and accessing network devices over unsecured networks. It ensures a shielded pathway for sensitive interactions, crucial in an era where data security is paramount. SSH's primary role is to fortify remote access to servers and systems, imparting a heightened layer of protection compared to conventional password-centric logins.

### Authentication
At the heart of SSH lies a sophisticated authentication mechanism leveraging cryptographic keys. This dual-key authentication involves a public key, shared openly, and a private key, guarded like a classified document. This not only surpasses the security of traditional password systems but also establishes a robust means of verifying user identities. With encryption technologies safeguarding the entire communication session, SSH lays the foundation for a trustworthy and resilient authentication process.

### Encryption
The bedrock of SSH's security architecture lies in its comprehensive encryption capabilities. It renders the entire communication session impervious to prying eyes, effectively neutralizing the threat of unauthorized access and eavesdropping. This encryption extends beyond mere data protection; it embodies a commitment to creating a secure communication channel over potentially insecure network. By implementing strong encryption protocols, SSH ensures the confidentiality and integrity of transmitted data.

### Port
While the default port for SSH is 22, its versatility extends to allowing users to configure alternative ports. This flexibility in port selection adds an extra layer of security, as it becomes a deterrent against automated attacks targeting the default port. By strategically choosing a non-default port, users can enhance their system's resilience to common cybersecurity threats, contributing to a more robust defense against potential unauthorized access.

### Key Pairs
SSH's authentication mechanism relies on the symbiotic relationship between public and private key pairs. The public key, shared openly, facilitates identification, while the private key, securely retained, authenticates the user. This dynamic interplay between keys elevates the security posture, reducing reliance on easily compromised passwords. As the cornerstone of SSH's security, proper management of these key pairs becomes imperative, emphasizing the need for stringent controls and access restrictions to safeguard against unauthorized use.

### User Access
In the realm of secure remote administration, SSH serves as a linchpin, allowing users to execute commands and transfer files with an assurance of confidentiality and integrity. Its capability to establish secure connections over potentially untrusted networks positions it as an indispensable tool for managing systems and servers from a distance. By facilitating secure user access, SSH engenders a seamless and protected experience, mitigating the risks associated with unauthorized interceptions or malicious activities during remote interactions. Its widespread adoption in diverse computing environments attests to its efficacy in providing a reliable conduit for users to access and administer systems securely.

### Tunneling
One of SSH's distinctive features is its support for tunneling, enabling the creation of secure channels for various applications. This functionality extends its utility beyond traditional remote administration, allowing users to establish secure connections for purposes such as port forwarding. SSH's ability to encapsulate and protect data during transit enhances the overall security posture, ensuring that information traversing the network remains shielded from potential threats. This tunneling capability is a testament to SSH's adaptability and versatility, as it seamlessly integrates into various use cases where secure communication channels are paramount.

### Host-Based Access Control
SSH incorporates robust access control mechanisms, allowing administrators to finely tune and regulate which hosts or IP ranges can connect to the server. This feature provides a granular level of control over the accessibility of SSH services, enhancing security by restricting entry points to authorized entities. Host-based access control is a pivotal component in the defense against unauthorized access attempts, fortifying the overall security of systems utilizing SSH. By strategically defining access parameters, administrators can proactively manage and safeguard their network infrastructure, aligning SSH with the broader organizational security strategy.

### Common Tools
The ubiquity of SSH is further accentuated by the availability of common tools that simplify its usage across diverse operating systems. Tools such as OpenSSH, PuTTY, and WinSCP cater to different user preferences and environments. OpenSSH, being an open-source implementation, provides a cross-platform solution, while PuTTY serves as a popular choice for Windows users. WinSCP, with its graphical user interface, facilitates file transfers over SSH. These tools collectively contribute to SSH's accessibility and ease of use, making it a versatile and widely adopted solution for secure remote access and data transfer.

### Key Management
Ensuring the security of cryptographic keys is paramount within the SSH ecosystem. Effective key management involves safeguarding private keys against unauthorized access and implementing secure practices for key generation and distribution. The compromise of private keys can lead to severe security breaches, emphasizing the critical nature of robust key management practices. By meticulously controlling access to private keys, regularly updating them, and incorporating industry best practices, organizations can fortify the integrity of their SSH-based authentication, thereby enhancing the overall security of their systems and data.

### User Access:
SSH seamlessly facilitates remote access to servers and systems, empowering users to execute commands and transfer files securely across diverse network landscapes. Acting as a virtual gateway, it empowers administrators and authorized personnel to interact with systems, fostering efficiency and flexibility in managing resources. Through its encrypted communication channel, SSH mitigates the risks associated with unauthorized access during remote sessions, ensuring that only authenticated users can leverage its capabilities. This universal access extends to a myriad of operating systems, creating a versatile solution for organizations with diverse technological ecosystems. Whether for routine system administration or critical file transfers, SSH's user access functionality stands as a linchpin for secure and efficient remote operations.

### Tunneling:
SSH goes beyond conventional secure communication; it introduces a robust tunneling feature, enabling the creation of secure channels for various applications. This strategic capability, known as port forwarding, allows users to securely transfer data between local and remote systems, circumventing potential security pitfalls associated with unsecured networks. Through this tunneling prowess, SSH emerges as a versatile tool for securely extending network services and accessing resources that might otherwise be vulnerable to threats. This feature enhances the overall utility of SSH, making it an invaluable asset for organizations seeking secure and efficient data transfer mechanisms. Whether for accessing databases or navigating internal networks securely, SSH's tunneling capabilities solidify its role as a multifaceted security solution.

### Host-Based Access Control:
A cornerstone of SSH's security strategy is host-based access control, offering administrators granular control over which hosts or IP ranges can establish connections with the server. This nuanced control ensures that only trusted entities gain access, fortifying the server against potential unauthorized intrusions. By delineating specific hosts or IP ranges that are permitted to connect, organizations can tailor their security policies to align with their unique network architecture and operational requirements. This feature serves as a proactive defense mechanism, adding an additional layer of protection to SSH's robust authentication and encryption foundations. Host-based access control contributes to the creation of a secure network environment, where access is not just authenticated but also meticulously regulated for optimal security posture.

### Common Tools:
SSH's impact is magnified by the availability of widely used tools that simplify its utilization. OpenSSH, as an open-source implementation, forms the backbone of many SSH deployments, providing a reliable and community-supported solution. Additionally, user-friendly tools such as PuTTY (for Windows) and WinSCP (a GUI for file transfer) extend SSH's accessibility, making it approachable for users with varying technical backgrounds. This diversity of tools ensures that SSH's benefits are not confined to a specific platform, fostering a broader adoption and making secure remote communication and management accessible to a wider user base. The prevalence of these tools' underscores SSH's significance as a standard in secure network operations.

### Key Management:
SSH's security model places a premium on effective key management, recognizing the critical role of cryptographic keys in user authentication. The secure storage and controlled access to private keys become paramount in ensuring the integrity of the authentication process. Organizations must implement rigorous key management practices, encompassing aspects such as regular key rotation, secure key storage, and access controls. A well-executed key management strategy minimizes the risk of unauthorized access and reinforces SSH's commitment to robust security protocols. As a linchpin in the authentication process, meticulous key management aligns with SSH's broader goal of providing a secure and trustworthy means of accessing and managing network resources.

### Configurability:
SSH stands as a paragon of configurability, offering users a spectrum of options to tailor their security preferences and operational requirements. Administrators can fine-tune parameters such as key exchange methods, encryption algorithms, and user authentication mechanisms. This adaptability not only accommodates diverse organizational needs but also positions SSH as a versatile solution for varied network architectures and security postures. By providing a comprehensive set of configuration options, SSH empowers users to align their security measures with evolving industry standards and emerging threats, contributing to the overall resilience of networked systems.

### Use Cases:
SSH finds ubiquitous application across a spectrum of use cases, underscoring its indispensability in secure network operations. Its primary role in remote administration enables system administrators to execute commands and perform tasks on servers from a distance, fostering efficiency and flexibility in managing IT infrastructures. Additionally, SSH serves as a secure conduit for file transfers, ensuring the confidential and reliable exchange of data between systems. Whether in routine maintenance tasks or critical system operations, SSH's versatility positions it as a linchpin in secure network communications, addressing a diverse array of use cases across industries and technological landscapes.

### Security Best Practices:
To fortify SSH implementations, adherence to security best practices is imperative. Regular updates of SSH software are paramount to patch vulnerabilities and bolster the system's resilience against emerging threats. Disabling root login and opting for non-default port numbers are practical measures to deter potential unauthorized access attempts. Integration with firewall rules adds an extra layer of protection, regulating access to the SSH port and mitigating the risk of malicious activities. As a protocol at the forefront of secure communication, SSH's efficacy is enhanced when complemented by a robust set of security practices tailored to the evolving threat landscape.

### Protocol Versions:
SSH exists in two major versions, SSH-1 (deprecated) and SSH-2 (widely adopted). The deprecation of SSH-1 is rooted in security concerns, prompting a collective shift towards SSH-2. This newer version incorporates improved security features, making it the standard choice for secure communication. Organizations are advised to use SSH-2 to benefit from enhanced security measures and to align with industry best practices, ensuring a robust and resilient foundation for their secure network operations.

### Public Key Infrastructure (PKI):
Integration with Public Key Infrastructure (PKI) systems elevates SSH's security capabilities. PKI brings a systematic approach to key management, providing a framework for creating, distributing, and revoking cryptographic keys. By leveraging PKI, SSH implementations gain enhanced scalability and centralization, simplifying the management of cryptographic keys across large and complex network infrastructures. This integration further solidifies SSH as a reliable and scalable solution, aligning it with industry standards for secure key management and authentication.

### Logging and Auditing:
SSH incorporates robust logging and auditing capabilities to monitor user activities and enhance security measures. By maintaining detailed logs of user interactions and system events, administrators can review and analyze the data to detect any unusual or potentially malicious behavior. These audit trails serve not only as a forensic tool in the event of a security incident but also as a proactive means of identifying and addressing security threats before they escalate. The logging features within SSH contribute to a comprehensive security strategy, enabling organizations to maintain visibility into user actions and uphold accountability within their networked environments.

### Compatibility:
SSH's cross-platform compatibility ensures its widespread adoption across diverse operating systems. With clients and servers available for various platforms, including Windows, Linux, and macOS, SSH transcends the constraints of specific ecosystems. This compatibility not only fosters interoperability but also makes SSH an inclusive and versatile solution for organizations with heterogeneous IT environments. As a result, users can seamlessly integrate SSH into their existing infrastructure, regardless of the underlying operating systems, promoting a standardized and consistent approach to secure remote communication and management.

### Known Hosts:
SSH incorporates a "known hosts" mechanism as a preventive measure against man-in-the-middle attacks. This feature maintains a list of trusted hosts and their associated keys, allowing users and administrators to verify the authenticity of the server they are connecting to. By checking the server's key against the known hosts, SSH provides an additional layer of security, thwarting potential attempts by malicious entities to intercept and manipulate communication. The known hosts functionality exemplifies SSH's commitment to ensuring the integrity and trustworthiness of connections, reinforcing its role as a dependable and secure communication protocol.

### Community Support:
One of the pillars of SSH's success lies in its well-established community support and extensive documentation. The user community, comprising developers, administrators, and security professionals, actively contributes to forums, discussions, and the continual improvement of SSH-related tools and practices. This communal knowledge-sharing fosters an environment of collaboration, ensuring that users have access to a wealth of expertise and resources. The robust community support surrounding SSH not only provides assistance in troubleshooting and problem-solving but also contributes to the ongoing evolution and refinement of SSH as a reliable and secure communication protocol.

### Industry Standard:
SSH has evolved into an industry-standard for secure remote access and management, widely acknowledged and adopted across the IT landscape. Its prevalence is a testament to its effectiveness in providing a secure and encrypted communication channel over untrusted networks. As a foundational element of secure network operations, SSH's status as an industry standard reinforces its significance in safeguarding sensitive information, promoting secure remote administration, and contributing to the overall resilience of modern IT infrastructures.

- SSH
- Authentication & Authorization (optional)
- Reflection
- Questions
- References
- Examples
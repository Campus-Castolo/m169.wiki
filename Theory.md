# Microservice
![image](https://github.com/Campus-Castolo/m169/assets/125958687/a93278fe-910e-4050-b466-15e70d5f4e53)

## Definition Microservice
A microservice is a service that has been packages into a container, those services are often used to provide a platform for an application. Good examples for microservices are Monitoring Software, DBMS Software and Serving Software like Apache or unicorn. 

So in short, microservices are independent, loosely coupled services centered around a product or business capability.

## Advantages of utilizing Microservices
Utilizing microservices offers numerous advantages, providing a considerable degree of flexibility, redundancy, and monitoring capabilities, particularly when leveraging orchestration tools such as Red Hat OpenShift or Kubernetes. Allow me to illustrate this with an example: suppose you have a web application responsible for serving data from a database. If you observe that the application is not functioning correctly, you can investigate by checking the logs. In this scenario, you may discover that the database is not operating as expected. With microservices architecture, you can pinpoint the issue, navigate to the specific Database Container, and initiate a restart. Following the restart, the database resumes normal operation. This process showcases the simplicity and efficiency that microservices, coupled with orchestration tools, bring to system maintenance and troubleshooting.

## Drawbacks of Utilizing Microservices

The drawbacks associated with microservices vary based on the scale of delivery, product, or business capability. However, there is a consistent challenge of increased complexity and a higher skill ceiling when it comes to managing and monitoring multiple microservices. Data management becomes more intricate as the delivery grows, and tests become more extensive. Additionally, security risks are heightened, as many microservices exhibit vulnerabilities in terms of security. Costs may also escalate due to the necessity for additional software for effective monitoring, management, and the overall lifecycle process of microservices, which is inherently expensive.

---

# Monolithic Service
![image](https://github.com/Campus-Castolo/m169/assets/125958687/5356b798-e60c-4c94-a871-3f4731b92f28)

## Definition Monolithic Service
A Monolithic Service or rather having a service be monolithic means to have a giant unified codebase, with all functionality incorporated into one. So called All-in-one applications use monolithic architecture.

## Advantages Monolithic Service
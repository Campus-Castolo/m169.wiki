# Microservice
Here I will explain what a microservice is.

## Definition Microservice
A microservice is a service that has been packages into a container, those services are often used to provide a platform for an application. Good examples for microservices are Monitoring Software, DBMS Software and Serving Software like Apache or unicorn. 

So in short, microservices are independent, loosely coupled services centered around a product or business capability.

![image](https://github.com/Campus-Castolo/m169/assets/125958687/3a779f27-b152-4318-9d6f-6cd284b1fb99)

## Advantages of Using Microservices
Utilizing microservices offers numerous advantages, providing a considerable degree of flexibility, redundancy, and monitoring capabilities, particularly when leveraging orchestration tools such as Red Hat OpenShift or Kubernetes. Allow me to illustrate this with an example: suppose you have a web application responsible for serving data from a database. If you observe that the application is not functioning correctly, you can investigate by checking the logs. In this scenario, you may discover that the database is not operating as expected. With microservices architecture, you can pinpoint the issue, navigate to the specific Database Container, and initiate a restart. Following the restart, the database resumes normal operation. This process showcases the simplicity and efficiency that microservices, coupled with orchestration tools, bring to system maintenance and troubleshooting.

# Components
Each component may have one or more microservices. Each microservice will have pre-determined controlled & only therequired access to other resources (DB, S3, peer services, etc.)

### Below is the list of major components:
* Authentication Service
* Messaging Service
* Management Service
* Storage Service
* Web App

### Note
#### Each component's individual achitecture & functionality is described in detail, in the later section. 
<br>

# Microservices (µServices)

### Each microservice should be independent, fault tolerant, and should be able to recover automatically in case of any failre.
### If a service has a dependency on any other service / DB/ Message Queue, it should be able to handle network connectivity issue, service downtime, etc. with a configurable retry mechanism, and inform the API reciever with appropriate error message.

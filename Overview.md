# Microservices (µServices)

## Each microservice should be independent, fault tolerant, and should be able to recover automatically in case of any failre.
## If a service has a dependency on any other service / DB/ Message Queue, it should be able to handle network connectivity issue, service downtime, etc. with a configurable retry mechanism, and inform the API reciever with appropriate error message.
<br>
<br>


* Authentication µService
* Team Management µService
* Realtime Messaging µService
* Payment Gateway µService
* Search Engine µService
* Configuration µService
* Filesstore µService


## Authentication *µService*:

### Purpose:
This will serve as a gatekeeper that's gonna be responsible for authenticating an user & issuing / refreshing short lived auth-tokens (JWT). This service will expose API and will only be communicating directly with the user vua frontend.
<br>
<br>
Authentication µService exposes a set of API endpoints that provides below functionalities:<br>
* Login
* SignUp
* Validate
* Refresh


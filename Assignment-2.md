# Secret Resource Manager
## Description
This application provides access to secret resources. It uses the [microservice architecture](http://microservices.io/patterns/microservices.html).
1) The application authenticates a user by checking their username and password.
1) Then it checks whether the user is authorized to access the secret resource.
1) After a user is found to be authentic and authorized to access the resource, the application returns the resource string

We use four microservices in this application:
  - API server
  - authentication service
  - authorization service
  - resource service  
![alt text](https://github.com/airavata-courses/saurabh/blob/master/Assignment2/design.jpg)

### [API server](https://github.com/airavata-courses/saurabh/tree/master/Assignment2/api_server)
This service serves webpages and maps user requests to the services.
This helps separate business logic from webpage serving and request handling code.
API server makes a Rabbit MQ RPC request to the authentication service.

### [Authentication service](https://github.com/airavata-courses/saurabh/tree/master/Assignment2/authentication_service)
This service takes user id, password and resource id as input. This service stores the user ids and passwords in a SQLite database. It queries the database to authenticate the user. If the user is **legit**, it makes a RPC call using RabbitMQ to Authorization service for checking authorization of the user to access the resource. Otherwise, it returns a error in the RPC response.
This service is written in Python and uses [pika](https://pika.readthedocs.io/en/0.10.0/) to implement both RabbitMQ RPC server and a client.

### [Authorization service](https://github.com/airavata-courses/saurabh/tree/master/Assignment2/authorization_service)
This service takes user id and resource id as input. This service stores the authorizations of users in a SQLite database. It queries the database to check whether a user is authorized to access a specific resource. If the user is **authorized**, it makes an RPC request using RabbitMQ to Resource service to get the secret resource string. Otherwise, it returns an error in the RPC response.
This service is written in Javascript and uses [amqplib](https://www.npmjs.com/package/amqplib) to implement both RabbitMQ RPC server and a client.

### [Resource service](https://github.com/airavata-courses/saurabh/tree/master/Assignment2/resource_service)
This service takes resource id as input. This service stores the resource ids and the secret resource strings in a SQLite database. It queries the database to retrieve the resource string with respect to a resource id. If the resource id is **valid**, it returns the secret resource string in the RPC response. Otherwise, it returns an error in the RPC response.
This service is written in Java and uses [com.rabbitmq](https://www.rabbitmq.com/java-client.html) to implement the RabbitMQ RPC client.


## How to set this up on your system
1) Clone the [repo](https://github.com/airavata-courses/saurabh.git)
1) Run `cd Assignment2` from the home directory of the project
1) Run `docker-compose build` to build the images
1) Run `docker-compose up` to start the containers


## Existing set up
### Servers
1) **149.165.168.193** : Jenkins server 
1) **149.165.169.11** : RabbitMQ server
1) **149.165.168.224** : Hosts the 4 services (3 business services + 1 API service)


### Starting the application on these servers
1) Open the [URL](http://149.165.168.193:8080/job/secret_resource/build?TOKEN=secret_service)
1) If asked for credentials, enter `admin/password`
This initiates deployment of the application.


## Database
1) **User 1**:
  > ID: 1, <br/>
  > Password: password1, <br/>
  > Authorized resources: 1 and 2

2) **User 2**:
  > ID: 2, <br/>
  > Password: password2, <br/>
  > Authorized resources: 2


## Testing
Open the [webpage](http://149.165.168.224:3002)
1) **Test case 1**: Correct credentials and authorized resources
  > ID -> 1 <br/>
  > Password -> password1 <br/>
  > Resource ID -> 1 <br/>
  > Expected output -> {"isAuthorized":true,"responseCode":200,"resource":"resource1:secret1"}

2) **Test case 2**: Incorrect credentials
  > ID -> 1 <br/>
  > Password -> wrongpassword <br/>
  > Resouce ID -> 1 <br/>
  > Expected output -> Unauthentic user

3) **Test case 3**: Trying to access unauthorized resource
  > ID -> 2 <br/>
  > Password -> password2 <br/>
  > Resouce ID -> 2 <br/>
  > Expected output -> {"isAuthorized":false,"responseCode":401}


## Current status
* Creating the instances **Done**
* Changing the services to communicate using RabbitMQ instead of HTTP requests **Done**
* Dockerizing services **Done**
* Building the application using Jenkins **Java service is remaining**
* Deploying the application using Jenkins **Done**
# Secret Resource Manager
## Description
This application provides access to secret resources. It uses the [microservice architecture](http://microservices.io/patterns/microservices.html).
1) The application authenticates a user by checking their username and password.
1) Then it checks whether the user is authorized to access the secret resource.
1) After a user is found to be authentic and authorized to access the resource, the application returns the resource string

We use three microservices in this application:
  - authentication service
  - authorization service
  - resource service  
![alt text](https://github.com/saurabhagrawal0412/Assignment1/blob/master/design.jpg)
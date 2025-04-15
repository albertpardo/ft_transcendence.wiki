# Microservices with Node

## [BASICO] [Mastering Microservices with Node.js: A Step-by-Step Guide](https://medium.com/@azizmarzouki/mastering-microservices-with-node-js-a-step-by-step-guide-0aa0020cd27a)

Usa 3 microservicios (cada uno usa un puerto y con ejemplo de código):
- UserService . Puerto *3001*
- ProductService. Puerto *3002*
- OrderService. Puerto *3003*
 
Y un comunicador (usa [AXIOS](https://axios-http.com/es/docs/intro))
- Communicator module will handle inter-service communication by sending HTTP requests between services.

*OrderService* integrate a *Communicator*  to retrieve user and product information.

El artículo no pone código para esta parte, pero indica que hay que user Docker para contenizar cada servicio y Kubernetes para Orquestarlo.

## [BASICO] [Microservices Architecture with Node.js](https://www.linkedin.com/pulse/microservices-architecture-nodejs-juan-soares-vm9jf)

**Key Components of Microservices with Node.js**

1. **Service Discovery**: Service discovery mechanisms help microservices locate each other dynamically. Tools like [Consul](https://www.consul.io/), **Eureka** (Herramientadel ecosistema [Spring Cloud Netflix](https://spring.io/projects/spring-cloud-netflix)) or [Kubernetes](https://kubernetes.io/es/) built-in service discovery can be used.
2. **Communication**: Microservices can communicate synchronously (via HTTP/REST ([Axios](https://axios-http.com/)) or asynchronously (via messaging systems like [RabbitMQ](https://www.rabbitmq.com/), [Kafka](https://kafka.apache.org/) or [Redis](https://redis.io/es/)).
3. **Database**: Each microservice can have its own database, enabling decentralized data management. This pattern is known as the database per service.
4. **Containerization**: Using **Docker** to containerize microservices ensures consistency across different environments and simplifies deployment.
5. **Orchestration**: Orchestrators like **Kubernetes** manage containerized microservices, providing capabilities like scaling, load balancing, and self-healing.


**Best Practices for Node.js Microservices**

- Design for Failure: Implement robust error handling and fallback mechanisms to ensure the system remains resilient.
- Automate Testing: Use tools like [Mocha](https://mochajs.org/), [Chai](https://www.chaijs.com/) , and [Jest](https://jestjs.io/es-ES/) for unit and integration testing.
- Logging and Monitoring: Implement centralized logging and monitoring using tools like [ELK Stack](https://www.elastic.co/elastic-stack) ([Elasticsearch](https://www.elastic.co/es/elasticsearch),[Logstash](https://www.elastic.co/es/logstash), [Kibana](https://www.elastic.co/es/kibana) or [Prometheus](https://prometheus.io/) and [Grafana](https://grafana.com/).
- Security: Secure communication between microservices using HTTPS and API keys or OAuth for authentication.
- Documentation: Maintain comprehensive API documentation using tools like [Swagger](https://swagger.io/) or [OpenAPI](https://www.openapis.org/).

Presenta un ejemplo (sin Github) usando dos microservicios que devuelven un *Hello*, con una APIGATEWAY (usando axios). Y un Docker file para cada servicio (sólo esta para iel servicio 1) . Falta :
	- el Docker para el servicio 2 y la gestión con Kubernetes.

## [INTERESANTE] [From Concept to Implementation: Building Robust Microservices with Node.js](https://www.apriorit.com/dev-blog/how-to-build-microservices-with-node-js)

1. **Microservices** Tres servicios (cada uno devuelve su propio mensaje): 
	- **book-service** . Puerto : *3001*
	- **order-service** . Puerto : *3002*
	- **secure-data** . Puerto : *3003*
2. Hay una función que hace de *service registration* y *healh check* usando [Consul](https://www.consul.io/). Hay un codigo de ejemplo .Perece que sólo resgistra el servicio **book-service** ( indica puerto 3004. ¿Para qué?)

3. Intercomunicar los servicios  con [RESTful APIs](https://aws.amazon.com/what-is/restful-api/). Usa [Axios](https://axios-http.com/ ). Hay un ejemplo de código para  **order-service** usando *RESTful APIs*

4. Secure your microservices: measures like authentication, authorization, and encryption can help protect your microservices from unauthorized access and data breaches. Tool JSON Web Tokens (JWT) using [jsonwebtoken](https://www.npmjs.com/package/jsonwebtoken). El código de ejemplo usa el servicio **secure-data** el puerto *3003*

5. [No es útil para **Transcendence**] Serveless solution. **No manage Servers**.  Serverless platforms : [AWS Lambda](https://aws.amazon.com/lambda/), [Azure Functions](https://learn.microsoft.com/en-us/azure/azure-functions/functions-overview), or [Google Cloud Functions](https://learn.microsoft.com/en-us/azure/azure-functions/functions-overview). Use patterns : [Choreography](https://learn.microsoft.com/en-us/azure/architecture/patterns/choreography), [Saga](https://microservices.io/patterns/data/saga.html)

6. **API gateway** can handle tasks such as request routing, protocol transformation, data aggregation, and shared logic like authentication and rate limiting, acting as the entry point to the microservices ecosystem. Tools [Express](https://expressjs.com/) y **http-proxy**. Parece que el codigo de ejemplo no esta relacionado con los ejemplos de código anteriores . Aquí tiene las siguentes relaciones:
	- *orders* . puerto *3001*
	- *inventory* . puerto *3002*
	- *users* . puerto *3003*
	- API gateway . Puerto *3000*

7. **load balancing**:
	- Select a load balancer : [ngnix](https://nginx.org/en/), [HAProxy](https://www.haproxy.org/) or cloud-native load balancers provided by cloud platforms
	- Configure load balancing rules. Define rules to distribute traffic based on factors such as URL paths, request headers, or health checks.
	- Monitor and optimize. Continuously monitor your load balancer’s performance and adjust its configuration as needed to ensure optimal traffic distribution

### Best practices

- Design for failure. This means anticipating potential failures and implementing strategies to mitigate their impact, such as **Circuit breakers**. There is an example using [opossum](https://nodeshift.dev/opossum/) 
	- The circuit breaker pattern is a design principle that helps prevent cascading failures in microservices architectures. Acting as an intermediary between microservices, the circuit breaker monitors the health of services and controls the flow of requests based on their status. It operates in three states — closed, open, and half-open — depending on the success or failure of service interactions. When a service fails, the circuit breaker transitions to an open state, temporarily halting requests to prevent further strain on the failing service. 
- Implement health checks.There is code  example for *health check*:
	- **Liveness checks** : verify if a service is alive and responding to requests
	- **Readiness checks** : determine if a service is ready to handle requests
	- **Custom checks** : define specific health checks tailored to your service’s requirements
- Manage data consistency. Strategies : 
	- [the Saga pattern](https://microservices.io/patterns/data/saga.html). La figura de ejemplo usa *AWS Elastic Beanstalk* y *Amazon SQS*.
	- [event sourcing](https://microservices.io/patterns/data/event-sourcing.html). 
- Implement continuous monitoring and logging. Tools : [Winston](https://www.npmjs.com/package/winston), [Prometheus](https://prometheus.io/), [Grafana](https://grafana.com/), [Elastic Stack](https://www.elastic.co/elastic-stack) , [Datadog](https://www.datadoghq.com/) with [New Relic](https://newrelic.com/). There is an code example using [Winston](https://www.npmjs.com/package/winston).


## [INTRODUCTORIO] [Building microservices with Node.js](https://blog.logrocket.com/building-microservices-node-js/#build-simple-microservice-application-node-js)

Presenta a idea básica de un blog :
1. un servicio de posts (*postService*) . Permite añadir un post y consultar todos los post.
2. otro servicio para manejar mensajes (*commentService*). Permite añadir un comentario a un post conociendo el ID del post.

Usa MongoDB como DB.
No usa docker. 

Los dos servicios se ejecutan en terminales diferentes con *node*

Las consultas / poner (comentario/post) se realizan con **curl**

### [INTRODUCTORIO] [Demystifying Microservices with Node.js: A Journey from Netflix's Semicolon Crisis to the Future of Software](https://dev.to/davydocsurg/demystifying-microservices-with-nodejs-a-journey-from-netflixs-semicolon-crisis-to-the-future-of-software-103e)

Hace una intro a microservices con un ejemplo que paso en Netflix.

1. Distributed Complexity: Best Practice: Establish Clear Communication : Tools like RESTful APIs, gRPC, or message queues 

2. Monitoring and Troubleshooting. Centralized Logging and Monitoring. Tools like Prometheus, Grafana, or ELK stack (Elasticsearch, Logstash, Kibana) enable you to collect and analyze data from all Microservices, simplifying troubleshooting and performance optimization.

3. Data Management. Best Practice: Use Database Per Service. Adopt a "database per service"

4. Ensuring Data Consistency. Best Practice: Implement Event Sourcing or CQRS. Consider event sourcing or Command Query Responsibility Segregation (CQRS) patterns.

5. Deployment and Versioning. Best Practice: Containerization and API Versioning. 

6. Security. Best Practice: Secure Communication and Access Control. Tools like JWT (JSON Web Tokens) can help secure data and ensure that only authorized services can access it.

## [INTERESANTE] by **David Chibueze Ndubuisi**

### [Mastering Microservices: A Hands-On Tutorial with Node.js, RabbitMQ, Nginx, and Docker](https://dev.to/davydocsurg/mastering-microservices-a-hands-on-tutorial-with-nodejs-rabbitmq-nginx-and-docker-m4f)

Usa una API GateWay

[github code](https://github.com/davydocsurg/chat-server/tree/develop)

[Nodemon](enables efficient communication between different parts of your application) tool utilizada en la fase de **desarrollo** para reiniciar de manera automatica el servidor cuando detecta cambios en codigo que se ejecuta.

[RabbitMQ](https://www.rabbitmq.com/) : messaging and streaming broker.

> **RabbitMQ** enables efficient communication between different parts of your application. 

Se necesita un manejador de clusters RabbitMQ . Aquí proponen [cloudamqp](https://www.cloudamqp.com/)

Para que funcione, se necesita una instancia en  [cloudamqp](https://www.cloudamqp.com/) que nos facilita un **message broker URL** que se usa en la variable **MESSAGE_BROKER_URL** en el fichero **.env**

#### Concepto Middleware function

Definición estraida de [Implementando middleware en Node.js](https://keepcoding.io/blog/middleware-en-nodejs/)

> Funció middleware en Node.js es una función con acceso a tres objetos: **req** (la solicitud del usuario), **res** (la respuesta que se enviará al usuario) y **next** (la siguiente función middleware, que se llamará en el stack).

> Hay dos tipos middleware en Node.js: **application level** y **router level**.

#### Microservices structure

Api Gateway permite redirigir el trafico entrante al servicio crrespondiente.

```txt
Api Gateway ----------> User Service
               |
               |--> Chat Service
               |
               |--> Notification Service
```

Each servicha has its own *.env* file


##### User Service

Handly :
- registrtion
- auhentication
- storage (here mongoDB)

Folders struct:
- /node_modules
- /src
	- /config    (Stores configuration settings for the User Service.)
	- /controllers (Holds the AuthController file and handles registration and login logic). Here **AuthController** is used with JWT token.
	- /database  (handle database connections and export models)
	- /middlewares
	- /routes (defines the routes and their corresponding handlers for message-related operations)
	- /services (handles interactions with the RabbitMQ message broker, facilitating communication between microservices)
	- /utils (functions for security and error-handling capabilities )

##### Chat Service

The Chat Service enables real-time communication between users, fostering a dynamic and interactive user experience within our application.

Aquí usa [Socket.io](http://socket.io/)

Folders struct:
- /node_modules
- /src
	- /config    (contains the configuration files for our Chat Service.)
	- /controllers (manage the business logic for handling messages) 
	- /database  (entry point for the database-related functionality) Here is a *User Model* for define DB model
	- /middlewares   (entry point for middleware-related functionality) Here Manage two kinds of error : *non-APPI errors to API Errors* and *API errors*.
	- /routes (Defines Express routes for user authentication) HTML rputes to functions.
	- /services (Holds our RabbitMQService file and is responsible for handling RabbitMQ interactions)
	- /utils (contains utility files such as apiError.ts for handling API errors, messageHandler.ts for managing incoming messages, and userStatusStore.ts for tracking user statuses. The index.ts file consolidates exports from the utils folder )

##### Notification Service

Notification Service will handle real-time notifications for our chat application. Notifications play a crucial role in keeping users informed about new messages, ensuring timely communication, and providing a seamless chatting experience.

For mail notifications  uses [Brevo](https://www.brevo.com/)
In our Notification Service, we're integrating Firebase Cloud Messaging (FCM) Services to enable push notification delivery to mobile devices.


Folders struct:
- /node_modules
- /src
	- /config    (contains configurations related to the Notification Service, such as RabbitMQ connection details and other environment variables )
	- /middlewares   (houses and exports middleware functions used within the Notification Service, such as authentication middleware or error handling middleware ).
	- /services:
		- **RabbitMQ service** which handles message queueing and communication with other microservices via RabbitMQ 
		- Firebase Cloud Messaging (FCM) service implementation, allowing the Notification Service to send push notifications to mobile devices
		- Email service, responsible for sending email notifications to users based on certain events or triggers within the application  (Brevo)
	- /utils:
		- the ApiError class, which represents custom error objects used throughout the application to handle API-related errors
		- the UserStatusStore class, which manages the online/offline status of users, facilitating real-time communication and notification delivery.
		- exports utility functions and classes for easy access and use within the Notification Service

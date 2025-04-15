Ver [Tanscendence con Microservicios (graficados)](https://github.com/tdameros/42-transcendence/tree/main) usando API.

Para Matchmaking system usan [Elo rating system](https://en.wikipedia.org/wiki/Elo_rating_system)


## Propuesta de Microservicios

- Api GateWay
    - Front
        - Tailwind.css
        - Typescript
    - Matchmaking system
        - Websokets?? 
    - Tournement
        - Fastify
        - Node.js
        - SQlite
    - User Management
        - Fastify
        - Node.js
        - SQlite
    - Pong server : **Game creator**
        - Fastify
        - Node.js
        - SQlite
    - Pong server : **Game Server (for each game running)**
        - Fastify
        - Node.js
        - SQlite
    - Notification (para que aparezcan mensajes emergentes tipo *notification* en cada jugador o algo parecido)
        - Fastify
        - Node.js
        - SQlite
    - Secure-data
        - Fastify
        - Node.js  	
        - JSON Web Tokens (JWT) :jsonwebtoken


***

## Gestión de bases de datos
En una arquitectura de microservicios, existen dos enfoques principales:
1. Base de datos por microservicio (recomendado)
Cada microservicio tiene su propia base de datos, lo que permite:

* Independencia en el desarrollo y despliegue
* Selección de la tecnología de base de datos adecuada para cada servicio
* Mejor aislamiento y escalabilidad

2. Base de datos compartida
Un único contenedor de base de datos para todos los servicios, que:

* Simplifica la con figuración inicial
* Pero compromete la independencia de los microservicios

Para obtener datos que están en diferentes bases de datos (comunicación entre microservicios), puedes usar:

1. Comunicación sincrónica: API REST o gRPC entre servicios
2. Comunicación asincrónica: Mensajería con RabbitMQ o Kafka (recomendado para operaciones complejas)
3. API Gateway: Para agregación de datos de múltiples servicios

## A recommended directory structure I found:
```
/proyecto-microservicios
  /api-gateway
    /src
      /routes
      /services
      server.ts
    Dockerfile
    package.json
    tsconfig.json
  
  /servicio-1
    /src
      /controllers
      /models
      /routes
      /services
      /config
      server.ts
    /test
    Dockerfile
    package.json
    tsconfig.json
  
  /servicio-2
    ... (estructura similar)
  
  /servicio-n
    ... (estructura similar)
  
  /frontend
    /src
      /components
      /pages
      /hooks
      /services
    Dockerfile
    package.json
    tailwind.config.js
  
  docker-compose.yml
  README.md
```
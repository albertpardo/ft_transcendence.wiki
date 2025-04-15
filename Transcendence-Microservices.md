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
## Web
### Major 1: Use a framework to build the backend.
In this major module, you are required to use a specific web framework for backend
development: Fastify with Node.js .

### Minor1  : Use a framework or a toolkit to build the frontend.
Your frontend development must use the Tailwind CSS in addition of the Type-
script, and nothing else.

### Minor2: Use a database for the backend.
The designated database for all DB instances in your project is **SQLite**. This choice
ensure data consistency and compatibility across all project components and may
be a prerequisite for other modules, such as the backend Framework module.

## User Management
### Major  3: Standard user management, authentication, users across tournaments.
Users can securely subscribe to the website.

* Registered users can securely log in.
* Users can select a unique display name to participate in tournaments.
* Users can update their information.
* Users can upload an avatar, with a default option if none is provided.
* Users can add others as friends and view their online status.
* User profiles display stats, such as wins and losses.
* Each user has a Match History including 1v1 games, dates, and relevant
details, accessible to logged-in users.

**NOTE**: The management of duplicate usernames/emails is at your discretion; please ensure a logical solution is provided.

### Major  4: Implementing a remote authentication.

## Gameplay and user experience
### Major  5: Remote players
It should be possible for two players to play remotely. Each player is located on a
separated computer, accessing the same website and playing the same Pong game.

NOTE: Consider network issues, such as unexpected disconnections or lag.
You must offer the best user experience possible.

## Devops
### Major  13: Designing the backend as microservices.
The goal of this major module is to architect the backend of the system using a microservices approach. 

Key features and objectives include:
* Divide the backend into smaller, loosely-coupled microservices, each responsible for specific functions or features.
* Define clear boundaries and interfaces between microservices to enable independent development, deployment, and scaling.
* Implement communication mechanisms between microservices, such as REST-ful APIs or message queues, to facilitate data exchange and coordination.
* Ensure that each microservice is responsible for a single, well-defined task or business capability, promoting maintainability and scalability.

This major module aims to enhance the system’s architecture by adopting a microservices design approach, enabling greater flexibility, scalability, and maintainability of the backend components.

## Server-Side Pong
### Major  15: Replace basic Pong with server-side Pong and implement an API.
In this major module, the goal is to replace the basic Pong game with a server-side Pong game, accompanied by the implementation of an API. 

Key features and objectives include:
* Develop server-side logic for the Pong game to handle gameplay, ball movement, scoring, and player interactions.
* Create an API that exposes the necessary resources and endpoints to interact with the Pong game, allowing partial usage of the game via the Command-Line Interface (CLI) and web interface.
* Design and implement the API endpoints to support game initialization, player controls, and game state updates.
* Ensure that the server-side Pong game is responsive, providing an engaging and enjoyable gaming experience.
* Integrate the server-side Pong game with the web application, allowing users to play the game directly on the website.

This major module aims to elevate the Pong game by migrating it to the server side, enabling interaction through both a web interface and CLI while offering an API for easy access to game resources and features.

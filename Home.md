> **Sorry, this documentation is still on progress to write.**
---
Welcome to the `cluster-static-server` wiki!

## Table Of Contents
- [Get Started](#get-started)
- [Limitation](#limitation)

## Get Started
1. Clone or Download this repo.
2. Extract it.
3. Go to the extracted directory.
4. Run `$ npm install`.
5. Done

### How to run the server
- To start master server `$ npm run master`.
- To start node server `$ npm run node`.

**Note :**
- You are able to start master and node server in same machine server with different port. But, actualy Master and Node server should be on different machine server so you will get the best performance.

> [Back to top](#table-of-contents)

## Limitation
This cluster-static-server project was design for flexible to use or to fork. So there is limitation in this project.
- **No Database**  
  This cluster-static-server project is only static server, so there is no any database required.
- **No User Authentication**  
  cluster-static-server was design to be fit to use in microservices environment, so user authentication should be in application layer or services.
- **No Update File**  
  Naturaly a static server will serve "as it" file to your browser with long cache expiring time. So update file feature could be useless for static server. But you can create your own application to manage your file with this cluster-static-server API.

> [Back to top](#table-of-contents)
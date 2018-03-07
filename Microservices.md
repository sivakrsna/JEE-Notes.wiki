### Microservices
The microservice architectural style is an approach to developing a single application as a suite of small services, each running in its own process and communicating with lightweight mechanisms, often an HTTP resource API.

These services are built around business capabilities and independently deploy-able by fully automated deployment machinery. There is a bare minimum of centralized management of these services, which may be written in different programming languages and use different data storage technologies.

Monolithic architecture be broken down into multiple component services.

Most large scale web sites including Twitter, Netflix, Amazon and eBay have evolved from a monolithic architecture to a microservices architecture.

### Advantages
* Each micro service is small and focused on a specific feature / business requirement.
* Microservice can be developed independently by small team of developers
* Microservice is loosely coupled, means services are independent, in terms of development and deployment both.
* Code for different services can be written in different languages (though many practitioners discourage it)
* Microservice is easy to understand, modify and maintain for a developer because separation of code,small team and focused work.
* Easy integration and automatic deployment (using open-source continuous integration tools such as Jenkins, Hudson, etc.)
* When change is required in a certain part of the application, only the related service can be modified and redeployed—no need to modify and redeploy the entire application
* Better fault isolation: if one microservice fails, the other will continue to work (although one problematic area of a monolith application can jeopardize the entire system)
* Easy to scale and integrate with third-party services

### Disadvantages
* Due to distributed deployment, testing can become complicated and tedious
* Increasing number of services can result in information barriers
* When number of services increases, integration and managing whole products can become complicated
* Being a distributed system, it can result in duplication of effort
* The architecture brings additional complexity as the developers have to mitigate fault tolerance, network latency, and deal with a variety of message formats as well as load balancing
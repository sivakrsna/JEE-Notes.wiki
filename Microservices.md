### Microservices
The microservice architectural style is an approach to developing a single application as a suite of small services, each running in its own process and communicating with lightweight mechanisms, often an HTTP resource API.

These services are built around business capabilities and independently deploy-able by fully automated deployment machinery. There is a bare minimum of centralized management of these services, which may be written in different programming languages and use different data storage technologies.

Monolithic architecture be broken down into multiple component services.

Most large scale web sites including Twitter, Netflix, Amazon and eBay have evolved from a monolithic architecture to a microservices architecture.

[Microsoft](https://docs.microsoft.com/en-us/azure/architecture/guide/architecture-styles/microservices)

### Advantages
* In a microservices architecture, services are small, independent, and loosely coupled.
* Each service is a separate codebase, which can be managed by a small development team.
* Services can be deployed independently. A team can update an existing service without rebuilding and redeploying the entire application.
* Services communicate with each other by using well-defined APIs. Internal implementation details of each service are hidden from other services.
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

Besides for the services themselves, some other components appear in a typical microservices architecture:

**Management** - The management component is responsible for placing services on nodes, identifying failures, rebalancing services across nodes, and so forth.

**Service Discovery** - Maintains a list of services and which nodes they are located on. Enables service lookup to find the endpoint for a service.

**API Gateway** - The API gateway is the entry point for clients. Clients don't call services directly. Instead, they call the API gateway, which forwards the call to the appropriate services on the back end. The API gateway might aggregate the responses from several services and return the aggregated response.

The advantages of using an API gateway include:
* It decouples clients from services. Services can be versioned or refactored without needing to update all of the clients.
* Services can use messaging protocols that are not web friendly, such as AMQP.
* The API Gateway can perform other cross-cutting functions such as authentication, logging, SSL termination, and load balancing.
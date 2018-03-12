## Spring

#### Dependency injection
With DI, objects are given their dependencies at creation time
by some third party that coordinates each object in the system. Objects aren't
expected to create or obtain their dependencies—dependencies are injected into the
objects that need them.

#### IOC
Dependency Injection was originally called Inversion of Control (IoC) because the normal control sequence would be the object finds the objects it depends on by itself and then calls them. Here, this is reversed: The dependencies are handed to the object when it's created. This also illustrates the Hollywood Principle at work: Don't call around for your dependencies, we'll give them to you when we need you.

#### Wiring
The act of creating associations between appli-
cation components is commonly referred to as wiring.

#### Application context
In a Spring application, an application context loads bean definitions and wires them
together. The Spring application context is fully responsible for the creation of and
wiring of the objects that make up the application. Spring comes with several implementations of its application context, each primarily differing only in how they load
their configuration

#### Aspect-oriented programming
AOP is often defined as a technique that promotes sepa-
ration of concerns within a software system. Systems are composed of several compo-
nents, each responsible for a specific piece of functionality. Often these components
also carry additional responsibility beyond their core functionality. System services
such as logging, transaction management, and security often find their way into components whose core responsibility is something else. These system services are
commonly referred to as cross-cutting concerns because they tend to cut across multiple
components in a system.

#### Spring container
The container is at the core of the Spring Framework. Spring's container uses
dependency injection (DI) to manage the components that make up an application.
This includes creating associations between collaborating components. As such, these
objects are cleaner and easier to understand, support reuse, and are easy to unit test.

#### Singleton vs Prototype 

**Prototype scope** = A new object is created each time it is injected/looked up. It will use new SomeClass() each time.

**Singleton scope** = (Default) The same object is returned each time it is injected/looked up. Here it will instantiate one instance of SomeClass and then return it each time.

#### Spring Request and Prototype Scope

Prototype - Scopes a single bean definition to any number of object instances.

Request - Scopes a single bean definition to the lifecycle of a single HTTP request; that is each and every HTTP request will have its own instance of a bean created off the back of a single bean definition. Only valid in the context of a web-aware Spring ApplicationContext.

Prototype creates a brand new instance everytime you call getBean on the ApplicationContext. Whereas for Request, only one instance is created for an HttpRequest. So in a single HttpRequest, I can call getBean twice on Application and there will only ever be one bean instantiated, whereas that same bean scoped to Prototype in that same single HttpRequest would get 2 different instances.

````
HttpRequest scope

Mark mark1 = context.getBean("mark"); 
Mark mark2 = context.getBean("mark"); 
mark1 == mark2; //This will return true 

Prototype scope

Mark mark1 = context.getBean("mark"); 
Mark mark2 = context.getBean("mark"); 
mark1 == mark2; //This will return false 
````

### Prototype in Singleton 

1. [Method Injection](https://dzone.com/articles/method-injection-spring)
2. [Method Replacement](http://www.java2s.com/Code/Java/Spring/MethodReplacementExample.htm)
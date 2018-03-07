## JSP

#### Implicit Objects
JSP Implicit Objects are the Java objects that the JSP Container makes available to developers in each page and developer can call them directly without being explicitly declared. JSP Implicit Objects are also called pre-defined variables.

JSP supports nine Implicit Objects which are listed below:
* request : This is the HttpServletRequest object associated with the request.
* response : This is the HttpServletResponse object associated with the response to the client.
* out : This is the PrintWriter object used to write any data to buffer. 
* session : This is the HttpSession object associated with the request.
* application : This is the ServletContext object associated with application context.
* config : This is the ServletConfig object associated with the page.
* pageContext : This encapsulates use of server-specific features like higher performance 

JspWriters.
* page : This is simply a synonym for this, and is used to call the methods defined by the translated servlet class.
* Exception : The Exception object allows the exception data to be accessed by designated JSP.

#### ServletConfig vs ServletContext

 The ServletConfig parameters are specified for a particular servlet and are unknown to other servlets. It is used for intialising purpose.

 The ServletContext parameters are specified for an entire application outside of any particular servlet and are available to all the servlets within that application. It has is application scoped and thus globally accessible across the pages.

[stack](https://stackoverflow.com/questions/4223564/servletconfig-vs-servletcontext)
![](https://i.stack.imgur.com/RtckU.png)

#### ServletContext and PageContext
The ServletContext gives information about the container in which the servlet (or JSP) is running in. Parameters for this can be setup in the web application deployment descriptor and there is one ServletContext per web application.

The PageContext gives the servlet (or JSP) information about the request that it is currently handling and contains information about the request and any parameters, the session, the response object, a reference to the output stream and also a reference to the web application's ServletContext.

> The servletConfig is an object passed to the servlet during the creation, that contains configuration available in the web.xml

> The servletContext is an object shared in the same web application that contains data available in the application scope. This is the reason it's also referred to as application context.

> The pageContext is an object that contains information about the page and references to request, response, session, servletContext and output stream objects.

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

### Bean Scopes
**Singleton** : It returns a single bean instance per Spring IoC container.This single instance is stored in a cache of such singleton beans, and all subsequent requests and references for that named bean return the cached object.If no bean scope is specified in bean configuration file, default to singleton.

**Prototype** : It returns a new bean instance each time when requested. It does not store any cache version like singleton.

**Request** : It returns a single bean instance per HTTP request.

**Session** : It returns a single bean instance per HTTP session (User level session).

**GlobalSession** : It returns a single bean instance per global HTTP session. It is only valid in the context of a web-aware Spring ApplicationContext (Application level session).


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

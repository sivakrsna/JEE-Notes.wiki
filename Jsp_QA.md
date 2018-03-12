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

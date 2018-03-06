Spring Boot
* Spring boot simplifies Spring application development

````
@RestController
class HelloController {
  @RequestMapping("/")
  public void hello() {
   return "Hello World"
  }
}
````

There are four core tricks that it performs:
* _Automatic configuration_ — Spring Boot can automatically provide configuration
for application functionality common to many Spring applications.
* _Starter dependencies_ — You tell Spring Boot what kind of functionality you need,
and it will ensure that the libraries needed are added to the build.
* _The command-line interface_ — This optional feature of Spring Boot lets you write
complete applications with just application code, but no need for a traditional
project build.
* _The Actuator_ — Gives you insight into what’s going on inside of a running Spring
Boot application. Actuator instead offers the ability to inspect the internals of your application at runtime.


The @SpringBootApplication enables Spring component-scanning and Spring Boot
auto-configuration. In fact, @SpringBootApplication combines three other useful
annotations:
* Spring’s @Configuration—Designates a class as a configuration class using
Spring’s Java-based configuration. Although we won’t be writing a lot of configuration
in this book, we’ll favor Java-based configuration over XML configuration
when we do.
* Spring’s @ComponentScan—Enables component-scanning so that the web controller
classes and other components you write will be automatically discovered
and registered as beans in the Spring application context. A little later in this
chapter, we’ll write a simple Spring MVC controller that will be annotated with
@Controller so that component-scanning can find it.
* Spring Boot’s @EnableAutoConfiguration—This humble little annotation might
as well be named @Abracadabra because it’s the one line of configuration that
enables the magic of Spring Boot auto-configuration. This one line keeps you
from having to write the pages of configuration that would be required otherwise.
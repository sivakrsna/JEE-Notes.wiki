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
Boot application.
    Actuator instead offers the ability to
inspect the internals of your application at runtime.

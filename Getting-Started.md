# Getting Started

Binaries and dependency information for Maven, Ivy, Gradle and others can be found at http://search.maven.org.

Example of Gradle:

```groovy
dependencies {
       compile 'com.scmspain.karyon:karyon-rest-router:1.1'   
}
```

## Using the module in your server

### 1- Include the module in karyon bootstrap

```java
@Modules(include = {
    AppServer.KaryonRestRouterModuleImpl.class,
    ...
})
```

### 2- Extends your implementation from KaryonRestRouterModule and override configureServer and configure to put your configurations.

```java
public interface AppServer {
    class KaryonRestRouterModuleImpl extends KaryonRestRouterModule{
```

```java
        @Override
        protected void configureServer() {
            //Configure your server
            int port = properties.getIntProperty("server.port", 8080).get();
            int threads = properties.getIntProperty("server.threads",50).get();
            server().port(port).threadPoolSize(threads);

        }
        @Override
        public void configure()
        {
            //Configure your lifecycle of your objects!
            bind(ExampleEndpointController.class).asEagerSingleton();
            super.configure();
        }
```

### 3- Setting package name to find endpoints REST

Set this property in your .properties files for example AppServer.properties

```
com.scmspain.karyon.rest.property.packages = com.example.yourpackage.to.endpoints
```

### 4- Example of endpoint and path annotations

See [Endpoint examples](https://github.com/scm-spain/karyon-rest-router/wiki/Routing-1.0-Examples)

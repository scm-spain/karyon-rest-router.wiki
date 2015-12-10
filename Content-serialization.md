## How It works

Karyon-rest-router includes a content negotiation. It reads the Accept header and based on its contents it tries to serialize the response using the appropriate serializer according to the requester needs.

It allows to configure any number of serializers that will use based on what the requester wants, if it receives a request without a requirement of a media type, it will respond in the configured default media type.

Having this configured properly, any of your routes defined that returns a type different to Void, will call for each event the negotiated serializer.

With this feature it also supports to annotate a route method with Produces to indicate which subset of supported media types are accepted to be serialized.

## Configuration

Serialization is configured during the AppServer configuration phase as follows:

```java
@Override
public void configure() {
    // Configure your lifecycle of your objects!
    bind(ExampleEndpointController.class).asEagerSingleton();

    ErrorHandler<ByteBuf> customErrorHandler = new MyCustomErrorHandler();

    Serializer myJsonSerializer = new MyJsonSerializer();
    Serializer myXMLSerializer = new MyXMLSerializer();

    // Configuration error handler
    setConfiguration(Configuration.builder()
        .addSerializer(myJsonSerializer)
        .addSerializer(myXMLSerializer)
        .defaultContentType("application/json")
        .build()
    );

    super.configure();
}
```

This feature is optional but there are some validations that are done to validate that everything is ok:

- It forces to have a serialization in case there is at least one route that returns an Observable of anything different to Void.
- If a route is annotated with Produces and at least one of the media types are unsupported.
- If a route is annotated with Produce and it returns an Observable<Void>.

## Route example

This is an example of a non serializable route:

```java
@Path(value = "/dummy/{id}", method = HttpMethod.GET)
public Observable<Void> getDummy(@PathParam("id") String id) {

    return response.writeStringAndFlush("dummy " + id);
}
```

A serializable route:

```java
@Path(value = "/dummy/{id}", method = HttpMethod.GET)
public Observable<Dummy> getDummy(@PathParam("id") String id) {
    Observable<Dummy> dummyObs = dummyService.getById(id);

    return dummyObs;
}
```

A serializable with a subset of media types

```java
@Produces({"application/json", "application/xml"})
@Path(value = "/dummy/{id}", method = HttpMethod.GET)
public Observable<Dummy> getDummy(@PathParam("id") String id) {
    Observable<Dummy> dummyObs = dummyService.getById(id);

    return dummyObs;
}
```

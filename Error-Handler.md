Karyon-rest-router has an error handler that will catch exceptions of any kind and it will set http status code to a 500, and it send in the body just a Internal Server Error as a text/plain ignoring any Accept header send by the requester.

This error handler has also the responsibility to respond with the appropiate http codes in the following scenarios:
- There isn't a route to handler the request, it will respond with not found (404).
- There is a problem with request parameters to match a route, it will respond with a bad request (400).
- There is a problem with the format of a paramter, it will respond with a bad request (400).
- If the accept header is bad formed, it will respond  with a not acceptable (406).
- There isn't a serializer that can handler the format of response requested using the Accept header, it will repond with a not acceptable (406).

All this error will be serialized using the serialization strategy (TODO).

## Configuration

During the configuration of your AppServer you can define your custom ErrorHandler:

```java
        ...

        @Override
        public void configure() {
            // Configure your lifecycle of your objects!
            bind(ExampleEndpointController.class).asEagerSingleton();

            ErrorHandler<ByteBuf> customErrorHandler = new MyCustomErrorHandler();

            // Configuration error handler
            setConfiguration(Configuration.builder()
                .errorHandler(customErrorHandler)
                .build()
            );

            super.configure();
        }

        ...
```

ErrorHandler is a functional interface, so feel free to implement it as a Lambda for simple cases, but it's recommended to create you own ErrorHandler subclass. This error handler has access to the request to check any parameter send by the requester, the throwable thrown and of course a way to set a custom status code, but it doesn't have access directly to write the response body. Instead of it, if you want to write something in the response, you should return an observable with a serializable entity (you can return a list if your serialization implementation can handle it).

If an ErrorHandler is configured you are adding an error handler before the internal error handler explained before. So you will receive any exception thrown, some of them are handled at the internal error handler:
- RouteNotFoundException
- ParamAnnotationException
- UnsupportedFormatException
- InvalidAcceptHeaderException
- CannotSerializeException

## Example

```java
public class MyCustomErrorHandler implements ErrorHandler<ByteBuf> {
  @Override
  public Observable<RestRouterErrorDTO> handleError(
      HttpServerRequest<ByteBuf> request,
      Throwable throwable,
      StatusCodeSetter statusCode) {


    if (throwable instanceof MyException) {
      statusCode.set(HttpResponseStatus.BAD_REQUEST);

      BadRequestDTO badRequestDto = new BadRequestDTO("You are a bad guy");
      return Observable.just(badRequestDto);
    }

    return Observable.error(throwable);
  }
}
```

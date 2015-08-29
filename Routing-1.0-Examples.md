# Endpoint examples

Example of endpoint and path annotations

```java
package com.example.package.to.endpoints;

@Singleton
@Endpoint
public class ExampleController {

    public ExampleController(){

    }

    @Path(value = "/examples/{id}", method = HttpMethod.GET)
    public Observable<Void> getExamplesResource(HttpServerResponse<ByteBuf> response, Map<String,String> pathParams) {
        String id = pathParams.get("id");
       //Code...
       
    }
    @Path(value = "/examples", method = HttpMethod.POST )
    public Observable<Void> postExamplesResource(HttpServerRequest<ByteBuf> request, HttpServerResponse<ByteBuf> response) {
        
       //Code...
    }
    @Path(value = "/examples/{id}", method = HttpMethod.PUT)
    public Observable<Void> putExamplesResource(HttpServerRequest<ByteBuf> request, HttpServerResponse<ByteBuf> response, Map<String,String> pathParams) {
        String id = pathParams.get("id");
       //Code...
       

    }
    @Path(value = "/examples/{id}", method = HttpMethod.DELETE)
    public Observable<Void> deleteExamplesResource(HttpServerRequest<ByteBuf> request, HttpServerResponse<ByteBuf> response, Map<String,String> pathParams) {

        String id = pathParams.get("id");
       //Code...

    }




}

```
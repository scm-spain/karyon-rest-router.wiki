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
    public Observable<Void> getExamplesResource(HttpServerResponse<ByteBuf> response, @PathParam("id") String id) {
        //Code...
       
    }
    @Path(value = "/examples", method = HttpMethod.POST )
    public Observable<Void> postExamplesResource(HttpServerRequest<ByteBuf> request, HttpServerResponse<ByteBuf> response) {
        
       //Code...
    }
    @Path(value = "/examples/{id}", method = HttpMethod.PUT)
    public Observable<Void> putExamplesResource(HttpServerRequest<ByteBuf> request, HttpServerResponse<ByteBuf> response, @PathParam("id") String id) {
       
       //Code...
       

    }
    @Path(value = "/examples/{id}", method = HttpMethod.DELETE)
    public Observable<Void> deleteExamplesResource(HttpServerRequest<ByteBuf> request, HttpServerResponse<ByteBuf> response, @PathParam("id") String id) {

       //Code...

    }

    @Path(value = "/example_query_params/{id}", method = HttpMethod.GET)
    public Observable<Void> getEndpointWithQueryParamsResource(HttpServerResponse<ByteBuf> response, @PathParam("id") String id, @QueryParam("filter") String filter) {

        response.getHeaders().add("Content-Type", "application/json;charset=UTF-8");
        String jsonResponse = String.format("{\"id\":\"%s\",\"filter\":\"%s\"}",id,filter);
        return response.writeStringAndFlush(jsonResponse);

    }

    @Path(value = "/example_query_param_default/{id}", method = HttpMethod.GET)
    public Observable<Void> getEndpointWithQueryParamAndDefaultValueResource(HttpServerResponse<ByteBuf> response, @PathParam("id") String id, @QueryParam(value = "filter",defaultValue = "forlayo", required=true) String filter) {

        response.getHeaders().add("Content-Type", "application/json;charset=UTF-8");
        String jsonResponse = String.format("{\"id\":\"%s\",\"filter\":\"%s\"}",id,filter);
        return response.writeStringAndFlush(jsonResponse);

  }




}

```
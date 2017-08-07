### Filters
On the server side there are two different types of filters: request filters and response filters. Request filters execute before a JAX-RS method is invoked. Response filters execute after the JAX-RS method is finished. By default they are executed for all HTTP requests, but can be bound to a specific JAX-RS method too.

JAXRS breaks up its filters into separate request and response interfaces, while servlet filters wrap around servlet processing and are run in the same Java call stack. Because JAXRS has an asynchronous API, JAX-RS filters cannot run in the same Java call stack. Each request filter runs to completion before the JAX-RS method is invoked. Each response filter runs to completion only after a response becomes available to send back to the client.

Request filters are implementations of the **ContainerRequestFilter** interface. ContainerRequestFilters come in two flavors: prematching and postmatching. Prematching ContainerRequestFilters are designated with the **@PreMatching** annotation and will execute before the JAX-RS resource method is matched with the incoming HTTP request. Prematching filters often are used to modify request attributes to change how they match to a specific resource.

Response filters are implementations of the **ContainerResponseFilter** interface. Generally, you use these types of filters to decorate the response by adding or modifying response headers.

**@Provide** - Marks an implementation of an extension interface that should be discoverable by JAX-RS runtime during a provider scanning phase.

### Interceptors

Reader and writer interceptors deal with message bodies. They work in conjunction with a **MessageBodyReader** or **MessageBodyWriter** and are usable on both the client and server. Reader interceptors implement the **ReaderInterceptor** interface. Writer interceptors implement the **WriterInterceptor** interface.

These interceptors are only triggered when a MessageBodyReader or MessageBodyWriter is needed to unmarshal or marshal a Java object to and from the HTTP message body. They also are invoked in the same Java call stack. In other words, a ReaderInterceptor wraps around the invocation of MessageBodyReader.readFrom() and a WriterInterceptor wraps around the invocation of MessageBodyWWriter.writeTo().

**@Priority** - In JAX-RS, filters and interceptors are assigned a numeric priority either through the @Priority annotation or via a programmatic interface defined by Configurable. The JAX-RS runtime sorts filters and interceptors based on this numeric priority.

**@NameBinding** - Meta-annotation used to create name binding annotations for filters and interceptors. However this will not effect the Pre Matching filters.
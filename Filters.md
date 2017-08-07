On the server side there are two different types of filters: request filters and response filters. Request filters execute before a JAX-RS method is invoked. Response filters execute after the JAX-RS method is finished. By default they are executed for all HTTP requests, but can be bound to a specific JAX-RS method too.

JAXRS breaks up its filters into separate request and response interfaces, while servlet filters wrap around servlet processing and are run in the same Java call stack. Because JAXRS has an asynchronous API, JAX-RS filters cannot run in the same Java call stack. Each request filter runs to completion before the JAX-RS method is invoked. Each response filter runs to completion only after a response becomes available to send back to the client.

Request filters are implementations of the **ContainerRequestFilter** interface. ContainerRequestFilters come in two flavors: prematching and postmatching. Prematching ContainerRequestFilters are designated with the **@PreMatching** annotation and will execute before the JAX-RS resource method is matched with the incoming HTTP request. Prematching filters often are used to modify request attributes to change how they match to a specific resource.

Response filters are implementations of the **ContainerResponseFilter** interface. Generally, you use these types of filters to decorate the response by adding or modifying response headers.

**@Provide** - Marks an implementation of an extension interface that should be discoverable by JAX-RS runtime during a provider scanning phase.

**JAX-RS** is a framework that focuses on applying Java annotations to plain Java objects. It has annotations to bind specific URI patterns and HTTP operations to individual methods of your Java class. It has parameter injection annotations so that you can easily pull in information from the HTTP request. It has message body readers and writers that allow you to decouple data format marshalling and unmarshalling from your Java data objects. It has exception mappers that can map an application-thrown exception to an HTTP response code and message. Finally, it has some nice facilities for HTTP content negotiation.

The **@javax.ws.rs.Path** annotation placed on the CustomerResource class designates the class as a JAX-RS service. Java classes that you want to be recognized as JAX-RS services must have this annotation. Also notice that the @Path annotation has the value of /customers. This value represents the relative root URI of our customer service. If the absolute base URI of our server is http://shop.restfully. com, methods exposed by our CustomerResource class would be available under http://shop.restfully.com/customers.

To bind HTTP POST requests to the createCustomer() method, we annotate it with the **@javax.ws.rs.POST** annotation. The @Path annotation we put on the CustomerResource class, combined with this @POST annotation, binds all POST requests going to
the relative URI /customers to the Java method createCustomer(). 

The **@javax.ws.rs.Consumes** annotation applied to createCustomer() specifies which media type the method is expecting in the message body of the HTTP input request. If the client POSTs a media type other than XML, an error code is sent back to the client.

The method returns a complex response to the client using the **javax.ws.rs.core.Response** class. The static Response.created() method creates a Response object that contains an HTTP status code

We annotate the getCustomer() method with the **@javax.ws.rs.GET** annotation to bind HTTP GET operations to this Java method

**@javax.ws.rs.Produces** annotation. This annotation tells JAX-RS which HTTP Content-Type the GET response will be.

In JAX-RS, you are also allowed to define a Java interface that contains all your JAX-RS annotation metadata instead of applying all your annotations to your implementation class. Interfaces are a great way to scope out how you want to model your services. With an interface, you can write something that defines what your RESTful API will look like along with what Java methods they will map to before you write a single line of business logic. Also, many developers like to use this approach so that their business logic isn’t “polluted” with so many annotations. They think the code is more readable if it has fewer annotations. Finally, sometimes you do have the case where the same business logic must be exposed not only RESTfully, but also through SOAP and JAX-WS. In this case, your business logic would look more like an explosion of annotations than actual code. Interfaces are a great way to isolate all this metadata into one logical and readable construct. If you need to, you can override the metadata defined in your interfaces by reapplying annotations within your implementation class. When overriding metadata for a method, you must respecify all the annotation metadata for that method even if you are changing only one small thing.

Before deploying a restful service we need to write one simple class that extends **javax.ws.rs.core.Application**. This class tells our application server which JAX-RS components we want to register.

The **@ApplicationPath** defines the relative base URL path for all our JAX-RS services in the deployment. So, in this example, all of our JAX-RS RESTful services will be prefixed with the /services path when we execute on them.


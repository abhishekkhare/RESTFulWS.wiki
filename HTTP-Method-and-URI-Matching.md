### Binding HTTP Methods
JAX-RS defines five annotations that map to specific HTTP operations:
- @javax.ws.rs.GET
- @javax.ws.rs.PUT
- @javax.ws.rs.POST
- @javax.ws.rs.DELETE
- @javax.ws.rs.HEAD

### @Path
@Path can have complex matching expressions so that you can be more specific about what requests get bound to which incoming URIs. @Path can also be used on a Java method as sort of an object factory for subresources of your application. For a Java class to be eligible to receive any HTTP requests, the class must be annotated with at least the @Path("/") expression. These types of classes are called JAXRS root resources. The value of the @Path annotation is an expression that denotes a relative URI to the context root of your JAX-RS application. You can also apply @Path to your Java method. If you do this, the URI matching pattern is a concatenation of the class’s @Path expression and that of the method’s. The value of the @Path annotation is usually a simple string, but you can also define more complex expressions to satisfy your URI matching needs.
- Template parameters
- Regular expressions

Precedence rules: The JAX-RS specification has defined strict sorting and precedence rules for matching URI expressions and is based on a most specific match wins algorithm.

**Gotchas in Request Matching???**

### JAX-RS Injection
There are a lot of different things JAX-RS annotations can inject. Here is a list of those provided by the specification:
- **@javax.ws.rs.PathParam** - This annotation allows you to extract values from URI template parameters.
<pre>
@Path("/customers")
public class CustomerResource {
@Path("{first}-{last}")
@GET
@Produces("application/xml")
public StreamingOutput getCustomer(@PathParam("first") String firstName,
@PathParam("last") String lastName) {
...
}
}
</pre>
URL - http://localhost:8080/RESTFulWS/rest/CustomerResourcePathParam/Abhishek-Khare

- **@javax.ws.rs.MatrixParam** - This annotation allows you to extract values from URI matrix parameters.
<pre>
@Path("/{make}")
public class CarResource {
@GET
@Path("/{model}/{year}")
@Produces("image/jpeg")
public Jpeg getPicture(@PathParam("make") String make,
@PathParam("model") String model,
@MatrixParam("color") String color) {
...
}
</pre>
URL - http://localhost:8080/RESTFulWS/rest/CarResourceMatrixAndPathParam/matrix/infinity/qx60/2017;color=black

- **@javax.ws.rs.QueryParam** - This annotation allows you to extract values from URI query parameters.
<pre>
@Path("/customers")
public class CustomerResource {
@GET
@Produces("application/xml")
public String getCustomers(@QueryParam("start") int start,
@QueryParam("size") int size) {
...
}
}
</pre>
URL - http://localhost:8080/RESTFulWS/rest/CustomerResourceQueryParam?start=1&size=4

- **@javax.ws.rs.FormParam** - This annotation allows you to extract values from posted form data.
<pre>
@Path("/customers")
public class CustomerResource {
@POST
public void createCustomer(@FormParam("firstname") String first,
@FormParam("lastname") String last) {
...
}
}
</pre>
<br>
<pre>
<FORM action="http://example.com/customers" method="post">
<P>
First name: <INPUT type="text" name="firstname"><BR>
Last name: <INPUT type="text" name="lastname"><BR>
<INPUT type="submit" value="Send">
</P>
</FORM>
</pre>

- **@javax.ws.rs.HeaderParam** - This annotation allows you to extract values from HTTP request headers.
<pre>
@Path("/myservice")
public class MyService {
@GET
@Produces("text/html")
public String get(@HeaderParam("Referer") String referer) {
...
}
}
</pre>
- **@javax.ws.rs.CookieParam** - This annotation allows you to extract values from HTTP cookies set by the client.
<pre>
@Path("/myservice")
public class MyService {
@GET
@Produces("text/html")
public String get(@CookieParam("customerId") int custId) {
...
}
}
</pre>
- **@javax.ws.rs.core.Context** - This class is the all-purpose injection annotation. It allows you to inject various helper and informational objects that are provided by the JAX-RS API.


- The **@BeanParam** annotation is something new added in the JAX-RS 2.0 specification. It allows you to inject an application specific class whose property methods or fields are annotated with any of the injection parameters.
<pre>
public class CustomerInput {
@FormParam("first")
String firstName;
@FormParam("list")
String lastName;
@HeaderParam("Content-Type")
String contentType;
public String getFirstName() {...}
....
}

@Path("/customers")
public class CustomerResource {
@POST
public void createCustomer(@BeanParam CustomerInput newCust) {
...
}
}
</pre>

- Many times, though, a null or zero value may not work as a default value for your injection. To solve this problem, you can define your own default value for optional parameters by using the **@javax.ws.rs.DefaultValue** annotation.
<pre>
@Path("/customers")
public class CustomerResource {
@GET
@Produces("application/xml")
public String getCustomers(@DefaultValue("0") @QueryParam("start") int start,
@DefaultValue("10") @QueryParam("size") int size) {
...
}
}
</pre>

### JAX-RS Content Handlers


### Notes
- One thing to note, though, is that you may only apply one HTTP method annotation per Java method. 
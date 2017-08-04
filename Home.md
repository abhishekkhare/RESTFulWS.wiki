### REST - REpresentational State Transfer

**RESTful Architectural Principles:**
- Addressability - Addressability is the idea that every object and resource in your system is reachable
through a unique identifier. In the REST world, addressability is managed through the use of URIs. When you make
a request for information in your browser, you are typing in a URI. Each HTTP request
must contain the URI of the object you are requesting information from or posting
information to.

- The Uniform, Constrained Interface - This means that you don’t have an “action” parameter in your URI and use only the
methods of HTTP for your web services. HTTP has a small, fixed set of operational
methods.

- Familiarity - If you have a URI that points to a service, you know exactly which methods are available on that resource. You don’t need an IDL-like file describing which methods are available. You don’t need stubs. All you need is an HTTP client library. If you have a document that is composed of links to data provided by many different services, you already know which method to call to pull in data from those links.

- Interoperability - HTTP is a very ubiquitous protocol. Most programming languages have an HTTP client library available to them. So, if your web service is exposed over HTTP, there is a very high probability that people who want to use your service will be able to do so without any additional requirements beyond being able to exchange the data formats the service is expecting. 

- Scalability - Because REST constrains you to a well-defined set of methods, you have predictable behavior that can have incredible performance benefits. 

- Representation-Oriented - In a RESTful system, the complexity of the client-server interaction is within the representations being passed back and forth. These representations could be XML, JSON, YAML, or really any format you can come up with. With HTTP, the representation is the message body of your request or response. An HTTP message body may be in any format the server and client want to exchange. HTTP uses the Content-Type header to tell the client or server what data format it is receiving. The Content-Type header value string is in the Multipurpose Internet Mail Extension (MIME) format.

- Communicate Statelessly - Statelessness, though, I don’t mean that your applications can’t have state. In REST, stateless means that there is no client session data stored on the server. The server only records and manages the state of the resources it exposes. If there needs to be sessionspecific data, it should be held and maintained by the client and transferred to the server with each request as needed. A service layer that does not have to maintain client sessions is a lot easier to scale, as it has to do a lot fewer expensive replications in a clustered environment. It’s a lot easier to scale up because all you have to do is add machines.

- HATEOAS - Hypermedia As The Engine Of Application State - Hypermedia is a document-centric approach with added support for embedding links to other services and information within that document format.


### HTTP Methods

**GET** is a read-only operation. It is used to query the server for specific information. It is both an idempotent and safe operation. Idempotent means that no matter how many times you apply the operation, the result is always the same. The act of reading an HTML document shouldn’t change the document. Safe means that invoking a GET does not change the state of the server at all. This means that, other than request load, the operation will not affect the server.

**PUT** requests that the server store the message body sent with the request under the location provided in the HTTP message. It is usually modeled as an insert or update. It is also idempotent. When using PUT, the client knows the identity of the resource it is creating or updating. It is idempotent because sending the same PUT message more than once has no effect on the underlying service. An analogy is an MS Word document that you are editing. No matter how many times you click the Save button, the file that stores your document will logically be the same document.

**DELETE** is used to remove resources. It is idempotent as well.

**POST** is the only nonidempotent and unsafe operation of HTTP. Each POST method is allowed to modify the service in a unique way. You may or may not send information with the request. You may or may not receive information from the response.

**HEAD** is exactly like GET except that instead of returning a response body, it returns only a response code and any headers associated with the request.

**OPTIONS** is used to request information about the communication options of the resource you are interested in. It allows the client to determine the capabilities of a server and a resource without triggering any resource action or retrieval.

**Assigning HTTP Methods** - HTTP methods will be exposed for each of our resources and what these methods will do. It is crucial that we do not assign functionality to an HTTP method that supersedes the specification-defined boundaries of that method. For example, an HTTP GET on a particular resource should be readonly. It should not change the state of the resource it is invoking on.If you do not follow the definition of each HTTP method strictly, clients and administration tools cannot make assumptions about your services, and your system becomes more complex.



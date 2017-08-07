HTTP provides a smart mechanism to manage formats of exchanged payloads. This mechanism is responsible for selecting the appropriate representation when servicing an HTTP request. This feature is called content negotiation or CONNEG.

As it’s used by browsers under the hood when interacting with a HTTP server, you can just as well leverage this mechanism when interacting with a RESTful service. This allows you to get data formats you expect and you can handle in your application. In addition, when implementing such a service, you can provide support for several formats and allow the client to choose the one he wants to use.

When you put data in the payload of a HTTP message within a request or a response, you must specify the corresponding format using a Content-Type header. Usable values correspond to media types (initially called MIME types). It is mandatory to allow the client or the server to know the format and make it possible to handle data. 

**Additional content headers**
Some other headers can also be used to give more details about the content:
- The **Content-Encoding** header indicates which additional content encodings have been applied to the payload, and thus what decoding mechanisms must be applied in order to obtain the media type referenced by the Content-Type header field. The Content-Encoding header is primarily used to allow a document to be compressed without losing the identity of its underlying media type.
- The **Content-Language** header describes the natural language(s) of the intended audience for the enclosed entity.

**Unsupported media type**

- There is no obligation for the server to support the format sent. In this case, it will send back a **415 status code (Unsupported media type)** to notify the client that made the request. “The request entity has a media type that the server or resource does not support”. 
- If the server doesn’t support the requested format, it will send back a **406 status code (Not Acceptable)** to notify the client that made the request. “The requested resource is only capable of generating content not acceptable according to the Accept headers sent in the request”

**Telling the server what format you expect**

When sending a request, you can specify the data format(s) you expect within the response payload. Defining several values is possible since clients are able to handle several formats. The **Accept** header should be used for this purpose.


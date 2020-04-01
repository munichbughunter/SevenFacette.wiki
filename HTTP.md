## General setup
To be able to send requests to a backend you need a class that inherits from the GenericHttpClient. Then you set the main URL, e.g. if all your requests will be sent to http://localhost:8080/ then you set the client to this URL. Don't forget the build-function at the end. All other paths that will be added to the URL are defined in the corresponding requests.
```
public class MyClient extends GenericHttpClient {
  public MyClient() {
    super.setUrl(new Url().baseUrl("localhost").port(8080).build();
  }
  
  // All functions for requests go here
}
```

## Url
The Url-object consists of four parts: protocol://baseUrl:port/path
* protocol: like http which is the default or https, javascript, ... http is the default which will be used if no other protocol is defined 
* baseUrl: like 'localhost'
* port: a numeric value. The port needs to be between 0 and 65535. -1 means no port will be added to the Url and is the default.
* path: will be added to the end

## Authentication
Authentication can be added to the client before it is built.
```
Authentication base = new BasicAuth("userName", "password");
super.setUrl(/../).setAuthentication(base).build();
```
Currently only basicAuth is supported

## Proxy
A proxy can be added to the client before it is built. It needs a string host and an integer port
```
super.setUrl(/../).setProxy("host", port).build();
```

## Requests
Currently GET, POST, PUT and DELETE requests are supported.
You can send
* Strings: functions post and put
* Byte Array: functions postByteArray and putByteArray
* multipart body: functions postMultipart and putMultipart
* graphQL: functions postGraphQL and putGraphQL

### Multipart content
To send multipart bodies you need to create an MultipartBody-object which is a mutable list of MultiPartData. Each MultiPartData consists of a string name and a string or byte array value.
```
MultipartBody body = new MultipartBody()
  .addStringPart("firstPart", "My content")
  .addByteArrayPart("second Part", "My second content".getBytes());
```

### GraphQl content
To be able to send GraphQl you need to create some GraphQlContent:
```
GraphQlContent content = new GraphQlContent("{yourQueryGoesHere}");
```

## Response
If the requests can be performed a HttpResponse-object will be returned. This object consists of
* body 
* status
* headers
The headers are a map of string keys and list of string values

## Example



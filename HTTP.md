## General setup
To be able to send requests to a backend you need a class that inherits from the GenericHttpClient. You set the main URL, e.g. if all your requests will be sent to http://localhost:8080/ then set this URL. Don't forget the build-function at the end. 
All other paths that will be added to the URL are defined in the corresponding requests.
```
public class MyClient extends GenericHttpClient {
  public MyClient() {
    this.setUrl(new Url().baseUrl("localhost").port(8080).build();
  }
  
  // All requests go here
}
```

## Timeouts
Timeouts can be set via environment variables. The following timeouts are available:
| Timeout                    | Default value | Environment variable       |
|----------------------------|---------------|----------------------------|
| Socket timeout             | 10_000 ms     | SOCKET_TIMEOUT             |
| Connection timeout         | 10_000 ms     | CONNECTION_TIMEOUT         |
| Connection request timeout | 10_000 ms     | CONNECTION_REQUEST_TIMEOUT |

## Url
The Url-object consists of four parts: protocol://baseUrl:port/path
* protocol: like http or https, javascript, ... http is the default which will be used if no other protocol is defined 
* baseUrl: like 'localhost'
* port: a numeric value. The port needs to be between 0 and 65535. -1 means no port will be added to the Url and is the default.
* path: will be added to the end

## Authentication
Authentication can be added to the client before it is built.
```
Authentication base = new BasicAuth("userName", "password");
this.setUrl(/../).setAuthentication(base).build();
```
Currently only basicAuth is supported

## Proxy
A proxy can be added to the client before it is built. It needs a string host and an integer port
```
this.setUrl(/../).setProxy("host", port).build();
```

## Requests
Currently GET, POST, PUT and DELETE requests are supported.
You can send
* Strings: functions 'post' and 'put'
* Byte Array: functions 'postByteArray' and 'putByteArray'
* multipart body: functions 'postMultipart' and 'putMultipart'
* graphQL: functions 'postGraphQL' and 'putGraphQL'

### Multipart content
To send multipart bodies you need to create a MultipartBody-object which is a mutable list of MultiPartData. Each MultiPartData consists of a string name and a string or byte array value.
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

## Headers
All requests need a HttpHeader-object. This object is a mutable map that holds string keys and lists of string values.

## Response
If the requests can be performed a HttpResponse-object will be returned - otherwise, an exception is thrown. This object consists of
* body 
* status
* headers
The headers are a map of string keys and lists of string values

## Example
First create a client
```
public class MyClient extends GenericHttpClient {
  public MyClient() {
    Authentication auth = new BasicAuth("my username", "my super secret password");
    this.setUrl(new Url().baseUrl("localhost").port(3001))
      .setProxy("localhost",8080)
      .setAuthentication(auth)
      .build();
  }
  
  // Simple get requests
  public HttpResponse getHealthStatus() {
    return this.get("health", new HttpHeader());
  }

  // Send string content
  public HttpResponse createNewData(String content) {
    return this.post("new", content, new HttpHeader()); 
  }

  // Send graphQl content
  public HttpResponse getDataByGraphQL(GraphQlContent content) {
    return this.postGraphQl("graphql", content, new HttpHeader());
  }
}
```

The created client can then easily be used for test creation:
```
public MyClientTest {
  @Test
  public checkHealthStatus() {
    MyClient client = new MyClient();
    HttpResponse response = client.getHealthStatus();

    assertThat(HttpReponse.getStatus()).equals(200);
    assertThat(HttpReponse.getBody()).equals("OK");
  }

  @Test
  public checkNewDataCreation() {
    MyClient client = new MyClient();
    HttpResponse response = client.createNewData("My new data");
    
    assertThat(HttpReponse.getStatus()).equals(200);
    assertThat(HttpReponse.getBody()).equals("MyNewID");
  }

  @Test
  public checkGraphQLResponse() {
    MyClient client = new MyClient();
    GraphQlContent content = new GraphQlContent("{query:{id}}");
    HttpResponse response = client.getDataByGraphQL(content);

    assertThat(HttpReponse.getStatus()).equals(200);
    assertThat(HttpReponse.getBody()).equals("{"id": "TestID"}");
  }
  
}
```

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

## Requests
Currently GET, POST, PUT and DELETE requests are supported.
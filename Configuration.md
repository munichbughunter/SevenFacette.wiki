# Configuration
## Facette Configuration
### Configuration File
SevenFacette provides the possibility of using configuration files. In the resources root folder create a file called facetteConfig.yml. This YAML-file has the following structure:

```- sevenFacette
  - http:
    clients:
      clientName:
        connectionTimeout
        connectionRequestTimeout
        socketTimeout
        url:
          baseurl
          port
          protocol
          path
        proxy:
          host
          port
        authentication:
          type
          multipleFieldsAccordingToTheAuthenticationType
  - Kafka:
    bootstrap
    consumer:
      - name
        useSASLAuthentication
        saslUsername
        saslPassword
    producer:
        - name
        useSASLAuthentication
        saslUsername
        saslPassword
  - database:
    - name
      url
      driver
  - application:
    - resources:
      name
      path
  - custom:
    keyValuePairs
```




## Spring Boot Configuration
Use Spring Configuration... 
For that see the example-spring module. 
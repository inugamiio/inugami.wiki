
```xml
<dependency>
  <groupId>io.inugami</groupId>
  <artifactId>inugami_commons</artifactId>
  <version>2.1.0</version>
</dependency>
```

## Connector HTTP


### HttpBasicConnector

The **HttpBasicConnector** use apache commons-http to invoke external webservices. 
It designed for huge invocations.

This connector have for timeout default values :

| field           | value  | description|
|-----------------|--------|------------|
| timeout         | 20000  | default HTTP connection timeout (on receiving data)|
| timeToLive      |   500  | between each calls, he connector maintains the connection for a certain period of time. |
| maxConnections  |    50  | the number of concurrent connections | 
| maxPerRoute     |     2  | the number of concurrent connections on same URL| 
| socketTimeout   | 60000  | the global connection timeout| 

You can configure each values with dedicated constructor : 
```java
    public HttpBasicConnector() {
        this(20000, 500, 50, 2, 60000);
    }

    public HttpBasicConnector(final int maxConnections) {
        this(20000, 500, maxConnections, 2, 60000);
    }

    public HttpBasicConnector(final int timeToLive, final int maxConnections) {
        this(20000, timeToLive, maxConnections, 2, 60000);
    }

    public HttpBasicConnector(final int timeout, final int timeToLive, final int maxConnections, final int maxPerRoute,
                              final int socketTimeout) {
        // ....
    }
```


#### GET 

The **GET** verb is the most used verb in HTTP calls. 
In Inugami, the **HttpBasicConnector** has a dedicated method to execute a request with the **GET** verb.


For example :
We have an endpoint like fallowing definition:

```
[GET] http://my.domain/some/uri?page={pageNumber}
response:
[
    {
        "name":"Lorem ipsum",
        "description":"Pellentesque arcu quam, tristique at posuere sit amet, pretium id tellus."
    },
    {
        "name":"Aenean semper neque",
        "description":"Pellentesque vestibulum risus ut mi lacinia placerat."
    }
]
```


```java
final HttpBasicConnector connector = HttpBasicConnector();
final HttpConnectorResult result = connector.get(HttpRequest.builder()
                                                            .url("http://my.domain/some/uri")
                                                            .options(Map.of("page", "1").)
                                                            .build());
```

The result will be equals to fallowing representation :

```json
{
  "charset" : "UTF-8",
  "contentType" : "application/json",
  "data" : "W3sibmFtZSI6IkxvcmVtIGlwc3VtIiwiZGVzY3JpcHRpb24iOiJQZWxsZW50ZXNxdWUgYXJjdSBxdWFtLCB0cmlzdGlxdWUgYXQgcG9zdWVyZSBzaXQgYW1ldCwgcHJldGl1bSBpZCB0ZWxsdXMuIn0seyJuYW1lIjoiQWVuZWFuIHNlbXBlciBuZXF1ZSIsImRlc2NyaXB0aW9uIjoiUGVsbGVudGVzcXVlIHZlc3RpYnVsdW0gcmlzdXMgdXQgbWkgbGFjaW5pYSBwbGFjZXJhdC4ifV0=",
  "delais" : 257,
  "encoding" : "UTF-8",
  "hashCode" : -1849980823,
  "hashHumanReadable" : "[GET]http://my.domain/some/uri?page=1",
  "length" : 215,
  "message" : "OK",
  "requestHeaders" : {
    "deviceIdentifier" : "912c8721-f7d5-4bea-84ba-f13381a4fcdb",
    "correlation_id" : "0d9e9d18-f5cf-44ff-8537-276506d884b0",
    "request_id" : "59cf058fc08b",
    "X-B3-TraceId" : "bff3187a6760"
  },
  "responseAt" : 0,
  "responseHeaders" : { },
  "statusCode" : 200,
  "url" : "http://my.domain/some/uri?page=1",
  "verb" : "GET"
}
```

The receive data stored in **HttpConnectorResult** as byte array. To convert the data as String you need to create a new String with this information :

```java
String content = new  String(result.getData())

// content=[{"name":"Lorem ipsum","description":"Pellentesque arcu quam, tristique at posuere sit amet, pretium id tellus."},{"name":"Aenean semper neque","description":"Pellentesque vestibulum risus ut mi lacinia placerat."}]
```

The **get** method take a **HttpRequest** object. This object is designed with lombok builder.

```java
package io.inugami.commons.connectors;
@AllArgsConstructor
@Getter
@Builder(toBuilder = true)
public class HttpRequest {

    private String              verb;
    private String              url;
    private Map<String, String> headers;
    private Map<String, String> options;
    private int                 nbRetry;
    private CredentialsProvider credentialsProvider;
    private String              token;
    private Object              body;
    private boolean             throwable = true;
    private String              partner;
    private String              partnerService;
    private HttpEntity          httpBody;
    private CloseableHttpClient httpclient;
    private RequestConfig       requestConfig;
    private ConnectorListener   listener;

    public static class HttpRequestBuilder {

        public HttpRequestBuilder addHeader(final String key, final String value) {
            // ...
        }

        public HttpRequestBuilder addOption(final String key, final String value) {
            // ...
        }
    }
}
```

Like you can see in **HttpRequest**, this object can contains a  **ConnectorListener**. 
All HTTP calls can have exception, or you need to intercept the process lifecycle. 
The **ConnectorListener** is designed to define a handler on HTTP calls.

```java
package io.inugami.commons.connectors;
public interface ConnectorListener {
    default HttpRequest beforeCalling(final HttpRequest request) {
        // ...
    }

    default HttpRequest processCalling(final HttpRequest request, HttpConnectorResult connectorResult) {
        // ...
    }

    default void onError(final ConnectorException exception) {
    }

    default void onDone(final HttpConnectorResult stepResult) {
    }

    default void onError(final HttpConnectorResult stepResult) {
    }

    default String serializeToJson(Object body) {
        // ...
    }
}

```

With the same example we can attach a listener directly in the builder :

```java
final HttpBasicConnector connector = HttpBasicConnector();
final HttpConnectorResult result = connector.get(HttpRequest.builder()
                                                            .url("http://my.domain/some/uri")
                                                            .options(Map.of("page", "1").)
                                                            .listener(
                                                                new ConnectorListener(){
                                                                    void onDone(final HttpConnectorResult stepResult) {
                                                                        Loggers.PARTNERLOG.info("call done : {}", stepResult);
                                                                    }
                                                                    void onError(final ConnectorException exception) {
                                                                        Loggers.PARTNERLOG.error("call error : {}", exception.getMessage(), exception);
                                                                    }
                                                                    void onDone(final HttpConnectorResult stepResult) {
                                                                        Loggers.PARTNERLOG.error("call error : {}", stepResult);
                                                                    }

                                                                }
                                                            )
                                                            .build());
```


**ConnectorListener** implementations can be defined as **SPI** implementations. In this case, these will be global on all request. 
To define as **SPI** you need to create the file **/META-INF/services/io.inugami.commons.connectors.ConnectorListener** :

```
io.inugami.acme.listeners.MyHttpListener
```
And create your implementation : 
```java
package io.inugami.acme.listeners.MyHttpListener;

public class MyHttpListener implements ConnectorListener{
    // ...
}
```

Per default, Inugami has the **PartnerLogListener** SPI implementation. This implementation will trace all outgoing and receive request from your partner:
```
13/01 17:15:54  INFO [PARTNERLOG:71] - [GET] http://localhost:1234?page=1
request:
	headers:
		deviceIdentifier:912c8721-f7d5-4bea-84ba-f13381a4fcdb
		correlation_id:0d9e9d18-f5cf-44ff-8537-276506d884b0
		request_id:59cf058fc08b
		X-B3-TraceId:bff3187a6760

13/01 17:15:54  INFO [PARTNERLOG:79] - [GET] http://localhost:1234?page=1
request:
	headers:
		deviceIdentifier:912c8721-f7d5-4bea-84ba-f13381a4fcdb
		correlation_id:0d9e9d18-f5cf-44ff-8537-276506d884b0
		request_id:59cf058fc08b
		X-B3-TraceId:bff3187a6760
response:
	status:200
	message:OK
	delay:0ms
	data:
[{"name":"Lorem ipsum","description":"Pellentesque arcu quam, tristique at posuere sit amet, pretium id tellus."},{"name":"Aenean semper neque","description":"Pellentesque vestibulum risus ut mi lacinia placerat."}]
```



#### POST

#### PUT

#### PATCH

#### DELETE

#### OPTION



## Files

### FilesUtils

### Zip files

## JsonMarshalling


## Security


## Multi-threading




#### GitLab Project: [`evaluation-orchestrator`](https://omi-gitlab.e-technik.uni-ulm.de/mowgli/evaluation-orchestrator/-/tree/ace36f6a33927454df07619130700dd1771edad6)
 * [swagger/swagger.yaml](https://omi-gitlab.e-technik.uni-ulm.de/mowgli/evaluation-orchestrator/-/raw/ace36f6a33927454df07619130700dd1771edad6/swagger/swagger.yaml)

 * [utils/`runCodegen.sh`](https://omi-gitlab.e-technik.uni-ulm.de/mowgli/evaluation-orchestrator/-/blob/ace36f6a33927454df07619130700dd1771edad6/utils/runCodegen.sh)
```sh
java -jar utils/swagger-codegen-cli-2.3.0.jar generate -i swagger/swagger.yaml -l jaxrs -o .
```

swagger.json
```json
{
  "swagger": "2.0",
  "info": {
    
    "version": "1.0.0",
    "title": "DB Evaluator Entrypoint",
	"description": "Evaluate your distributed DB in the Cloud with a specific workload",
    "termsOfService": "http://localhost:8282/v1/termsOfService",
    "contact": {
      "email": "user@domain.com"
    },
    "license": {
      "name": "Apache",
      "url": "https://www.apache.org/licenses/LICENSE-2.0.txt"
    }
  },
  "host": "localhost",
  "basePath": "/notifications",
  "tags": [
    {
      "name": "My App",
      "description": "REST endpoint to receive deals.",
      "externalDocs": {
        "description": "Dev end-point",
        "url": "http://localhost:8282"
      }
    }
  ],
  "schemes": [
    "https"
  ],
  "paths": {
    "/deals": {
      "post": {
        "tags": [
          "deals"
        ],
        "summary": "Consumes deal notifications. DealsAPI.java notifyNewDeal as funciton name",
        "description": "Supports bulk or single deal processing",
        "operationId": "notifyNewDeal",
        "consumes": [
          "application/json",
          "application/xml"
        ],
        "produces": [
          "application/xml",
          "application/json"
        ],
        "parameters": [
          {
            "in": "body",
            "name": "notificationRequest",
            "description": "Deal information to be processe. List<UserDefinedDealRequest>",
            "required": true,
            "schema": {
              "type": "array",
              "items": {
                 "$ref": "#/definitions/UserDefinedDealRequest"
              }
            }
          }
        ],
        "responses": {
          "200": {
            "description": "successful operation response as UserDefinedDealResponse.",
            "schema": {
              "type": "array",
              "items": {
                 "$ref": "#/definitions/UserDefinedDealResponse"
              }
              
            }
          },
          "400": {
            "description": "Invalid Notification supplied"
          },
          "404": {
            "description": "Deal Notifier is unable to serve this kind of notification, kindly check the request details are according to the contract"
          },
          "405": {
            "description": "Validation exception"
          }
        }
      }
    }
  },
  
  "definitions": {
    "UserDefinedDealRequest": {
      "type": "object",
      "properties": {
        "timeStamp": {
          "type": "string",
          "description": "Deal triggered time in text format. DateFormat:'dd-MMM-yyyy HH:mm:ss' and TimeZone:'CET'"
        },
        "objectType": {
          "type": "string",
          "description": "Default type 'DEAL' for UpSteam"
        },
        "objectSubType": {
          "type": "string",
          "description": "Tradetype is fetched from mapping for UpSteam"
        },
        "objectId": {
          "type": "integer",
          "format": "int64",
          "description": "Trade Number from UpSteam input"
        },
        "tranNum": {
          "type": "integer",
          "format": "int64",
          "description": "Trade Number from UpSteam input"
        },
        "versionNum": {
          "type": "integer",
          "description" : "Default 1 for UpSteam Trades"
        },
        "requestId": {
          "type": "string",
          "description" : "Default NULL for UpSteam"
        },
        "payLoad": {
          "type": "string",
          "description" : "Compressed XML with all deal data, mandatory info in the XML to be communicated in a separate thread"
        },
        "action": {
          "type": "integer",
          "description" : "Default 1 for UpSteam trades"
        },
        "sourceSystemId": {
          "type": "string",
          "description": "Default 'L' for UpSteam trades"
          
        },
        "messageData": {
          "type": "string",
          "description":"..."
        },
        "objectLastUpdate": {
          "type": "string",
          "description": "Last update time on the source system, DateFormat:'dd-MMM-yyyy HH:mm:ss' and TimeZone:'CET'"
        },
        "messageSent": {
          "type": "string",
          "description":"Time when message is sent out from UpSteam. DateFormat:'dd-MMM-yyyy HH:mm:ss' and TimeZone:'CET'"
        },
        "recipientId": {
          "type": "string",
          "description":"Default NULL for UpSteam"
        },
        "endurRequestId": {
          "type": "string",
          "description":"Default NULL for UpSteam"
        }
        
      }
    },
	
    "UserDefinedDealResponse": {
      "type": "object",
      "properties": {
        "timeStamp": {
          "type": "string",
          "description": "Deal response time. DateFormat:'dd-MMM-yyyy HH:mm:ss' and TimeZone:'CET'"
        },
        "objectId": {
          "type": "integer",
          "format": "int64",
          "description": "Trade Number"
        },
        "ack": {
          "type": "string",
          "description": "Success/Failure"
        },
        "shortMessage": {
          "type": "string",
          "description": "Short description on recived deal status"
        },
        "longMessage": {
          "type": "string",
          "description": "Detailed description on recived deal status"
        },
        "recievedTime": {
          "type": "string",
          "description": "Deal recieved time. DateFormat:'dd-MMM-yyyy HH:mm:ss' and TimeZone:'CET'"
        },
        "processedTime": {
          "type": "string",
          "description": "Deal processed time. DateFormat:'dd-MMM-yyyy HH:mm:ss' and TimeZone:'CET'"
        }
      }
      
    }
  }
}
```

Swagger Servlet Configuration:

> src/gen/io.swagger.api.  `ScenarioApi.java`, `ScenarioApiService.java`
> src/main/io.swagger.api `factories.ScenarioApiServiceFactory.java`, `impl.ScenarioApiServiceImpl.java`

```java
public class ScenarioApiServiceImpl extends ScenarioApiService {
    @Override
    public Response scenarioGibbonPost( @NotNull String test, SecurityContext securityContext) throws NotFoundException {
        // do some magic!   Write service functions and pass input params to it and repond back with status and msg
	// return MyService.processReq( test );
		
	return Response.ok().entity(new ApiResponseMessage(ApiResponseMessage.OK, "magic!")).build();
    }
}
```

GIT Lab [evaluation-orchestrator](https://omi-gitlab.e-technik.uni-ulm.de/mowgli/evaluation-orchestrator/-/tree/ace36f6a33927454df07619130700dd1771edad6/) project `web.xml`

```xml
<web-app version="2.4" xmlns="http://java.sun.com/xml/ns/j2ee"
  xmlns:j2ee="http://java.sun.com/xml/ns/j2ee" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://java.sun.com/xml/ns/j2ee    http://java.sun.com/xml/ns/j2ee/web-app_2_4.xsd">

    <servlet>
        <servlet-name>jersey</servlet-name>
        <servlet-class>org.glassfish.jersey.servlet.ServletContainer</servlet-class>
        <init-param>
            <param-name>jersey.config.server.provider.packages</param-name>
            <param-value>
                io.swagger.jaxrs.listing,
                io.swagger.sample.resource,
                com.github.yash777.rs
            </param-value>
        </init-param>
        <init-param>
            <param-name>jersey.config.server.provider.classnames</param-name>
            <param-value>org.glassfish.jersey.media.multipart.MultiPartFeature</param-value>
        </init-param>
        <init-param>
            <param-name>jersey.config.server.wadl.disableWadl</param-name>
            <param-value>true</param-value>
        </init-param>
        <load-on-startup>1</load-on-startup>
    </servlet>

    <servlet>
        <servlet-name>Jersey2Config</servlet-name>
        <servlet-class>io.swagger.jersey.config.JerseyJaxrsConfig</servlet-class>
        <init-param>
            <param-name>api.version</param-name>
            <param-value>1.0.0</param-value>
        </init-param>
        <init-param>
            <param-name>swagger.api.title</param-name>
            <param-value>Swagger Server</param-value>
        </init-param>
        <init-param>
            <param-name>swagger.api.basepath</param-name>
            <param-value>http://localhost:8282/v1</param-value>
        </init-param>

        <load-on-startup>2</load-on-startup>
    </servlet>
    <servlet>
        <servlet-name>Bootstrap</servlet-name>
        <servlet-class>io.swagger.api.Bootstrap</servlet-class>
        <load-on-startup>2</load-on-startup>
    </servlet>
    <servlet-mapping>
        <servlet-name>jersey</servlet-name>
        <url-pattern>/v1/*</url-pattern>
    </servlet-mapping>
    <filter>
        <filter-name>ApiOriginFilter</filter-name>
        <filter-class>io.swagger.api.ApiOriginFilter</filter-class>
    </filter>
    <filter-mapping>
        <filter-name>ApiOriginFilter</filter-name>
        <url-pattern>/*</url-pattern>
    </filter-mapping>
</web-app>

```

> [class `Bootstrap extends HttpServlet`](https://github.com/swagger-api/swagger-codegen/blob/master/samples/server/petstore/jaxrs-datelib-j8/src/main/java/io/swagger/api/Bootstrap.java), [class `ApiOriginFilter implements javax.servlet.Filter`](https://github.com/swagger-api/swagger-codegen/blob/master/samples/server/petstore/springboot/src/main/java/io/swagger/api/ApiOriginFilter.java)


---

##### [JAX-RS Analyzer Maven Plugin](https://github.com/sdaschner/jaxrs-analyzer-maven-plugin):

```xml
<plugin>
    <groupId>com.sebastian-daschner</groupId>
    <artifactId>jaxrs-analyzer-maven-plugin</artifactId>
    <version>0.17</version>
    <executions>
        <execution>
            <goals>
                <goal>analyze-jaxrs</goal>
            </goals>
            <configuration>
                <backend>swagger</backend>
                <!-- <backend>plaintext</backend> -->
                <deployedDomain>example.com</deployedDomain>
            </configuration>
        </execution>
    </executions>
</plugin>
```
After building your project, the documentation resides under 'target/jaxrs-analyzer/'.



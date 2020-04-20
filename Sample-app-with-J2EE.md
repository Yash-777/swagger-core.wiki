

Swagger Servlet Coniguration:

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



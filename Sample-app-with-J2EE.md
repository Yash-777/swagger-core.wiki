#### OpenAPI Specification [`Swagger RESTful API Documentation Specification`](https://github.com/OAI/OpenAPI-Specification/blob/master/versions/2.0.md)

> NOTE: Use [Online Swagger Editor](https://editor.swagger.io/) to convert **YAML file to JSON Contract file**, To **generate Server code** for different frameworks like jaxrs, spring, ... and **generate client code** of different lang java, php, ...

![](https://howtodoinjava.com/wp-content/uploads/2018/03/Screen-Shot-2018-03-13-at-11.46.41-PM.png)

Generate API code with swagger codegen tool <sup>[howtodoinjava.com](https://howtodoinjava.com/swagger2/code-generation-for-rest-api/)</sup>

Command to create api code
```cmd
java -jar swagger-codegen-cli-2.3.1.jar generate \
  -i swagger.yaml \
  --api-package com.howtodoinjava.example.employee.api \
  --model-package com.howtodoinjava.example.employee.model \
  --group-id com.howtodoinjava.example \
  --artifact-id spring-swagger-codegen-employee \
  --artifact-version 0.0.1-SNAPSHOT \
  -l spring \
  -o spring-swagger-codegen-employee
```

Description of arguments:

 * `i`: Swagger specification source file
 * `api-package`: Package information for generated API class
 * `model-package`: Package information for generated model class
 * `group-id`: Maven properties
 * `artifact-id`: Maven properties
 * `artifact-version`: Maven properties
 * `l`: Implementation framework, here Spring is used, which by default provides spring-boot
 * `o`: Output directory

Put the below specification (yaml file) in Swagger editor left pane and see the Swagger documentation visually.

```yaml
swagger: '2.0'
info:
  version: 1.0.0
  title: DB Evaluator Entrypoint
  description: Evaluate your distributed DB in the Cloud with a specific workload
  termsOfService: 'http://localhost:8282/v1/termsOfService'
  contact:
    email: user@domain.com
  license:
    name: Apache
    url: 'https://www.apache.org/licenses/LICENSE-2.0.txt'
host: localhost
basePath: /notifications
tags:
  - name: My App
    description: REST endpoint to receive deals.
    externalDocs:
      description: Dev end-point
      url: 'http://localhost:8282'
schemes:
  - https
paths:
  /deals:
    post:
      tags:
        - deals
      summary: Consumes deal notifications. DealsAPI.java notifyNewDeal as funciton name
      description: Supports bulk or single deal processing
      operationId: notifyNewDeal
      consumes:
        - application/json
        - application/xml
      produces:
        - application/xml
        - application/json
      parameters:
        - in: body
          name: notificationRequest
          description: Deal information to be processe. List<UserDefinedDealRequest>
          required: true
          schema:
            type: array
            items:
              $ref: '#/definitions/UserDefinedDealRequest'
      responses:
        '200':
          description: successful operation response as UserDefinedDealResponse.
          schema:
            type: array
            items:
              $ref: '#/definitions/UserDefinedDealResponse'
        '400':
          description: Invalid Notification supplied
        '404':
          description: 'Deal Notifier is unable to serve this kind of notification, kindly check the request details are according to the contract'
        '405':
          description: Validation exception
definitions:
  UserDefinedDealRequest:
    type: object
    properties:
      timeStamp:
        type: string
        description: 'Deal triggered time in text format. DateFormat:''dd-MMM-yyyy HH:mm:ss'' and TimeZone:''CET'''
      objectType:
        type: string
        description: Default type 'DEAL' for UpSteam
      objectSubType:
        type: string
        description: Tradetype is fetched from mapping for UpSteam
      objectId:
        type: integer
        format: int64
        description: Trade Number from UpSteam input
      tranNum:
        type: integer
        format: int64
        description: Trade Number from UpSteam input
      versionNum:
        type: integer
        description: Default 1 for UpSteam Trades
      requestId:
        type: string
        description: Default NULL for UpSteam
      payLoad:
        type: string
        description: 'Compressed XML with all deal data, mandatory info in the XML to be communicated in a separate thread'
      action:
        type: integer
        description: Default 1 for UpSteam trades
      sourceSystemId:
        type: string
        description: Default 'L' for UpSteam trades
      messageData:
        type: string
        description: ...
      objectLastUpdate:
        type: string
        description: 'Last update time on the source system, DateFormat:''dd-MMM-yyyy HH:mm:ss'' and TimeZone:''CET'''
      messageSent:
        type: string
        description: 'Time when message is sent out from UpSteam. DateFormat:''dd-MMM-yyyy HH:mm:ss'' and TimeZone:''CET'''
      recipientId:
        type: string
        description: Default NULL for UpSteam
      endurRequestId:
        type: string
        description: Default NULL for UpSteam
  UserDefinedDealResponse:
    type: object
    properties:
      timeStamp:
        type: string
        description: 'Deal response time. DateFormat:''dd-MMM-yyyy HH:mm:ss'' and TimeZone:''CET'''
      objectId:
        type: integer
        format: int64
        description: Trade Number
      ack:
        type: string
        description: Success/Failure
      shortMessage:
        type: string
        description: Short description on recived deal status
      longMessage:
        type: string
        description: Detailed description on recived deal status
      recievedTime:
        type: string
        description: 'Deal recieved time. DateFormat:''dd-MMM-yyyy HH:mm:ss'' and TimeZone:''CET'''
      processedTime:
        type: string
        description: 'Deal processed time. DateFormat:''dd-MMM-yyyy HH:mm:ss'' and TimeZone:''CET'''
```

----

#### GitLab Project: [`evaluation-orchestrator`](https://omi-gitlab.e-technik.uni-ulm.de/mowgli/evaluation-orchestrator/-/tree/ace36f6a33927454df07619130700dd1771edad6)
 * [swagger/swagger.yaml](https://omi-gitlab.e-technik.uni-ulm.de/mowgli/evaluation-orchestrator/-/raw/ace36f6a33927454df07619130700dd1771edad6/swagger/swagger.yaml)

 * [utils/`runCodegen.sh`](https://omi-gitlab.e-technik.uni-ulm.de/mowgli/evaluation-orchestrator/-/blob/ace36f6a33927454df07619130700dd1771edad6/utils/runCodegen.sh)
```sh
java -jar utils/swagger-codegen-cli-2.3.0.jar generate -i swagger/swagger.yaml -l jaxrs -o .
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

	<context-param>
		<param-name>log4jConfiguration</param-name>
		<param-value>log4j2.xml</param-value>
	</context-param>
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

----

POM.xml

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/maven-v4_0_0.xsd">
  <modelVersion>4.0.0</modelVersion>
  <groupId>io.swagger</groupId>
  <artifactId>swagger-jaxrs-server</artifactId>
  <packaging>jar</packaging>
  <name>swagger-jaxrs-server</name>
  <version>1.0.0</version>
    
    <profiles>
        <profile>
            <id>dev</id>
            <activation>
                <activeByDefault>true</activeByDefault>
            </activation>
            <properties>
                <war.classifier>dev</war.classifier>
                <conf.directory>conf/dev</conf.directory>
                <environment>DEV</environment>
                <mailerror.to></mailerror.to>
                <env.mail.subject>DEV</env.mail.subject>
                <docsDirectory>src/main/webapp/docs</docsDirectory>
            </properties>
        </profile>
    </profiles>
    <build>
        <sourceDirectory>src/main/java</sourceDirectory>
        <resources>
            <resource>
                <directory>${conf.directory}</directory>
            </resource>
            <resource>
                <directory>${basedir}/src/main/resources</directory>
            </resource>
        </resources>
        <finalName>Deal Notifier</finalName>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>3.7.0</version>
                <configuration>
                    <source>1.8</source>
                    <target>1.8</target>
                    <verbose>true</verbose>
                    <optimize>true</optimize>
                    <showDeprecation>false</showDeprecation>
                    <showWarnings>true</showWarnings>

                    <compilerVersion>1.8</compilerVersion>
                    <compilerArgument>-XDignore.symbol.file</compilerArgument>
                </configuration>
            </plugin>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-war-plugin</artifactId>
                <version>3.2.2</version>
                <configuration>
                    <archiveClasses>true</archiveClasses>

                    <classifier>${war.classifier}</classifier>
                    <webResources>
                        <resource>
                            <directory>src/main/resources</directory>
                            <targetPath>WEB-INF/classes</targetPath>
                            <includes>
                                <include>resources.properties</include>
                            </includes>
                        </resource>
                        <resource>
                            <directory>${conf.directory}</directory>
                            <targetPath>META-INF</targetPath>
                            <includes>
                                <include>context.xml</include>                                
                            </includes>
                        </resource>
                        <resource>
                            <directory>${common.conf.directory}</directory>
                            <targetPath>META-INF</targetPath>
                            <includes>
                                <include>ReadMe.txt</include>
                            </includes>
                        </resource>
                        <resource>
                            <directory>${conf.directory}</directory>
                            <targetPath>WEB-INF/classes</targetPath>
                            <includes>
                                <include>log4j2.xml</include>
                            </includes>
                        </resource>

                    </webResources>
                </configuration>
            </plugin>

            <plugin>
                <groupId>org.codehaus.mojo</groupId>
                <artifactId>build-helper-maven-plugin</artifactId>
                <version>3.0.0</version>
                <executions>
                    <execution>
                        <id>add-source</id>
                        <phase>generate-sources</phase>
                        <goals>
                            <goal>add-source</goal>
                        </goals>
                        <configuration>
                            <sources>
                                <source>src/gen/java</source>
                                <source>src/core/java</source>
                            </sources>
                        </configuration>

                    </execution>
                </executions>
            </plugin>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-resources-plugin</artifactId>
                <version>3.1.0</version>

                <executions>
                    <execution>
                        <id>copy-resources</id>
                        <!-- here the phase you need -->
                        <phase>validate</phase>
                        <goals>
                            <goal>copy-resources</goal>
                        </goals>
                        <configuration>
                            <outputDirectory>${conf.directory}</outputDirectory>
                            <resources>
                                <resource>
                                    <directory>src/main/resources</directory>
                                    <includes>
                                        <include>log4j2.xml</include>
                                    </includes>
                                    <filtering>true</filtering>
                                </resource>
                            </resources>
                        </configuration>
                    </execution>
                </executions>
            </plugin>
        </plugins>
    </build>
    <dependencies>
        <dependency>
            <groupId>io.swagger</groupId>
            <artifactId>swagger-jersey2-jaxrs</artifactId>
            <scope>compile</scope>
            <version>${swagger-core-version}</version>
        </dependency>

        <dependency>
            <groupId>org.apache.logging.log4j</groupId>
            <artifactId>log4j-api</artifactId>
            <version>${log4j-version}</version>
        </dependency>
        <dependency>
            <groupId>org.apache.logging.log4j</groupId>
            <artifactId>log4j-core</artifactId>
            <version>${log4j-version}</version>
        </dependency>
        <dependency>
            <groupId>org.apache.logging.log4j</groupId>
            <artifactId>log4j-web</artifactId>
            <version>${log4j-version}</version>
        </dependency>

        <dependency>
            <groupId>org.apache.logging.log4j</groupId>
            <artifactId>log4j-slf4j-impl</artifactId>
            <version>${log4j-version}</version>
        </dependency>

        <dependency>
            <groupId>org.slf4j</groupId>
            <artifactId>slf4j-api</artifactId>
            <version>1.7.25</version>
        </dependency>

        <!-- For having the Tomcat Connection Pool logs in our log files START -->

        <dependency>
            <groupId>org.apache.logging.log4j</groupId>
            <artifactId>log4j-jul</artifactId>
            <version>${log4j-version}</version>
        </dependency>
        <!-- For having the Tomcat Connection Pool logs in our log files END -->

        <dependency>
            <groupId>commons-logging</groupId>
            <artifactId>commons-logging</artifactId>
            <version>${commons-logging}</version>
        </dependency>

        <dependency>
            <groupId>junit</groupId>
            <artifactId>junit</artifactId>
            <version>${junit-version}</version>
            <scope>test</scope>
        </dependency>
        <dependency>
            <groupId>javax.servlet</groupId>
            <artifactId>javax.servlet-api</artifactId>
            <version>${servlet-api-version}</version>
        </dependency>
        <dependency>
            <groupId>org.glassfish.jersey.containers</groupId>
            <artifactId>jersey-container-servlet-core</artifactId>
            <version>${jersey2-version}</version>
        </dependency>
        <dependency>
            <groupId>org.glassfish.jersey.media</groupId>
            <artifactId>jersey-media-multipart</artifactId>
            <version>${jersey2-version}</version>
        </dependency>
        <dependency>
            <groupId>org.glassfish.jersey.inject</groupId>
            <artifactId>jersey-hk2</artifactId>
            <version>${jersey2-version}</version>
        </dependency>
        <dependency>
            <groupId>com.fasterxml.jackson.datatype</groupId>
            <artifactId>jackson-datatype-joda</artifactId>
            <version>${jackson-version}</version>
        </dependency>
        <dependency>
            <groupId>com.fasterxml.jackson.jaxrs</groupId>
            <artifactId>jackson-jaxrs-json-provider</artifactId>
            <version>${jackson-version}</version>
        </dependency>
        <!-- Base64 encoding that works in both JVM and Android -->
        <dependency>
            <groupId>com.brsanthu</groupId>
            <artifactId>migbase64</artifactId>
            <version>${migbase64-version}</version>
        </dependency>

        <dependency>
            <groupId>com.oracle</groupId>
            <artifactId>ojdbc6</artifactId>
            <version>${ojdbc6-version}</version>
            <scope>provided</scope>
        </dependency>

        <dependency>
            <groupId>org.apache.tomcat</groupId>
            <artifactId>tomcat-dbcp</artifactId>
            <version>${tomcat-dbcp-version}</version>
            <scope>provided</scope>
        </dependency>

        <dependency>
            <groupId>xerces</groupId>
            <artifactId>xercesImpl</artifactId>
            <version>${xerces-version}</version>
        </dependency>
    </dependencies>
    <repositories>
        <repository>
            <id>sonatype-snapshots</id>
            <url>https://oss.sonatype.org/content/repositories/snapshots</url>
            <snapshots>
                <enabled>true</enabled>
            </snapshots>
        </repository>
    </repositories>
    <properties>
        <swagger-core-version>1.5.20</swagger-core-version>
        <jetty-version>9.2.9.v20150224</jetty-version>
        <jersey2-version>2.27</jersey2-version>
        <jackson-version>2.9.6</jackson-version>
        <junit-version>4.12</junit-version>
        <log4j-version>2.11.0</log4j-version>
        <slf4j-log4j12-version>1.8.0-beta2</slf4j-log4j12-version>
        <commons-logging>1.2</commons-logging>
        <servlet-api-version>4.0.1</servlet-api-version>
        <xerces-version>2.12.0</xerces-version>
        <tomcat-dbcp-version>9.0.10</tomcat-dbcp-version>
        <migbase64-version>2.2</migbase64-version>
        <ojdbc6-version>11.2.0.4</ojdbc6-version>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <common.conf.directory>conf/common</common.conf.directory>
    </properties>
</project>
```


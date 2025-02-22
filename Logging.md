**Dependencies**: `spvitamin-spring-logging`.

Contents:
<!-- TOC -->
  * [Endpoint-level logging with `@LoggedRestMethod`](#endpoint-level-logging-with-loggedrestmethod)
  * [StackTracer](#stacktracer)
  * [ObjectLogger](#objectlogger)
  * [HttpLogger](#httplogger)
  * [Logback](#logback)
  * [Log listener](#log-listener)
<!-- TOC -->

Starting the discussion from a broader perspective, the first thing we need to understand is why logging is essential. The main reason is that we cannot debug in a production environment. Even if we could, it wouldn’t be of much help, as issues reported by customers can only be reproduced in a local test environment in the simplest cases. If they were easy to reproduce, our testers would have already found them. :-)

We need to prepare for issues that arise specifically in the production environment under special conditions. This is why we require logging that allows us to identify the root cause of errors occurring in the live system. At the same time, we must be mindful to log as little as possible, as logs consume a significant amount of storage space.

There is extensive support for logging in the `spvitamin-spring-logging` package. Let's go through these features one by one.

## Endpoint-level logging with `@LoggedRestMethod`

It is always a good idea to log the incoming requests and the input parameters. For doing this, you can use the `@LoggedRestMethod` annotation.

```java
@Override
@LoggedRestMethod(eventId = 101, "microdms-service")
public ResponseUri createDocument(CreateDocumentParams request)
{
    ...
}
```
```java
@Getter
@Setter
@NoArgsConstructor
public class CreateDocumentParams
{
    @NotNull
    private String documentTypeName;
    @Nullable
    private List<Keyword> keywords;
    @Nullable
    private String docRef;
    @Nullable
    private String fileName;
    @Nullable
    private OffsetDateTime documentDate;
    @Nullable
    private String comment;
}
```
Request body:
```json
{
    "documentTypeName": "Employee",
    "docRef": "{{fileRef}}",
    "fileName": "excelfile.pdf",
    "keywords": [
        {
            "name": "FirstName",
            "value": "John"
        },
        {
            "name": "LastName",
            "value": "Doe"
        },
        {
            "name": "Birthdate",
            "value": "1999-12-01"
        }
    ]
}
```
This will produce a log like this:
```
2025-02-20 15:49:40.133 [67b74104b5a80c605b8bb809a9f56d50] DEBUG --- [nio-8488-exec-5] p.s.s.r.LoggedRestMethodAspect 118 : >>> | 0:0:0:0:0:0:0:1 | null | user: manager | host: np-windows | system: microdms-service | eventId: 101 | event: createDocument | {"request":{"docRef":"2025/02/08/08/22/0f95cff8-3e52-4c64-a100-759649215ac9","documentTypeName":"Employee","fileName":"excelfile.pdf","keywords":[{"multiValue":"false","name":"FirstName","value":"John"},{"multiValue":"false","name":"LastName","value":"Doe"},{"multiValue":"false","name":"Birthdate","value":"1999-12-01"}]}}  
```

The `@LoggedRestMethod` takes automatically care of hiding passwords. Streams and other binary data are handled intelligently, logging only the type of the data and the size. So use this on every endpoint.

## StackTracer

To shorten logs you can use the `StackTracer` class which is located in the `spvitamin-core` package.

```java
try
{
    ...    
}
catch (IOException e)
{
    log.error(StackTracer.toString(e));
}
```
This will filter out anything but your own packages. The result look like this:
```
2025-02-20 15:49:40.152 [67b74104b5a80c605b8bb809a9f56d50] ERROR --- [nio-8488-exec-5] DefaultRestExceptionLoggerImpl  56 : path: 'uri=/api/documents', ex: java.nio.file.NoSuchFileException: c:\filestorage\microdms-service\temp\2025\02\08\08\22\0f95cff8-3e52-4c64-a100-759649215ac9
    => 1: sun.nio.fs.WindowsException.translateToIOException(WindowsException.java:85)
    => 9: hu.perit.microdms.service.impl.filestorage.FileStorageServiceImpl.load(FileStorageServiceImpl.java:125)
    => 10: hu.perit.microdms.rest.controller.DocumentController.lambda$createDocument$0(DocumentController.java:78)
    => 11: hu.perit.spvitamin.core.exception.CheckedExceptionConverter.invoke(CheckedExceptionConverter.java:39)
    => 12: hu.perit.spvitamin.core.exception.CheckedExceptionConverter.invoke(CheckedExceptionConverter.java:31)
    => 13: hu.perit.microdms.rest.controller.DocumentController.createDocument(DocumentController.java:72)
    => 23: hu.perit.spvitamin.spring.restmethodlogger.LoggedRestMethodAspect.logRestMethod(LoggedRestMethodAspect.java:93)
    => 43: hu.perit.microdms.rest.controller.DocumentController$$SpringCGLIB$$0.createDocument(<generated>:-1)
    => 81: hu.perit.spvitamin.spring.security.auth.filter.Role2PermissionMapperFilter.doFilterInternal(Role2PermissionMapperFilter.java:86)
    => 114: hu.perit.spvitamin.spring.security.auth.filter.AbstractTokenAuthenticationFilter.doFilterInternal(AbstractTokenAuthenticationFilter.java:90)
    => 119: hu.perit.spvitamin.spring.security.auth.filter.securitycontextremover.SecurityContextRemoverFilter.doFilterInternal(SecurityContextRemoverFilter.java:47)
    => 167: hu.perit.spvitamin.spring.httplogging.HttpLoggingFilter.doFilter(HttpLoggingFilter.java:50) 
```

Instead of 167 lines of log we only have 13 lines! Just great.

You can customize the StackTracer in the Main class of the application.

```java
public static void main(String[] args)
{
    StackTracer.addOwnPackage("com.yourcompany");
}
```

## ObjectLogger

Sometimes we want to dump out objects with complex structure or when the class doesn't have a proper `toString()` implementation. In such cases the `ObjectLogger` can be used.

```java
String yaml = StreamUtils.copyToString(stream, StandardCharsets.UTF_8);
SystemConfig systemConfig = JSonSerializer.fromYaml(yaml, SystemConfig.class);
log.info("Applying system config: {}", ObjectLogger.toString(systemConfig));
```

## HttpLogger

You can log HTTP headers and request body by activating this logger.

```xml
<logger name="hu.perit.spvitamin.spring.httplogging" level="DEBUG" additivity="false">
    <appender-ref ref="application-message"/>
</logger>
```

The result:
```
2025-02-21 06:10:15.528 INFO  --- [nio-8488-exec-1] h.p.s.s.h.HttpLoggingFilter     72 : ==> HTTP REQUEST - [REMOTE ADDRESS: 0:0:0:0:0:0:0:1] [HTTP METHOD: POST] [REQUEST URL: http://localhost:8488/api/documents] [REQUEST HEADERS: content-type:application/json|authorization:Bearer eyJhbGciOiJSUzUxMiJ9.eyJzdWIiO...|user-agent:PostmanRuntime/7.43.0|accept:*/*|cache-control:no-cache|postman-token:2d6bd45f-8cc8-4551-8fd6-7dc2ac4ed905|host:localhost:8488|accept-encoding:gzip, deflate, br|connection:keep-alive|content-length:434|cookie:JSESSIONID=68E98A695A2B8CDB45295BAE93E3E041|] [REQUEST PARAMETERS: ] [REQUEST BODY: {"documentTypeName": "Employee","docRef": "2025/02/08/08/22/0f95cff8-3e52-4c64-a100-759649215ac9","fileName": "excelfile.pdf","keywords": [{"name": "FirstName","value": "John"},{"name": "LastName","value": "Doe"},{"name": "Birthdate","value": "1999-12-01"}]}] 
2025-02-21 06:10:15.957 INFO  --- [nio-8488-exec-1] h.p.s.s.h.HttpLoggingFilter     93 : <== HTTP RESPONSE - [REMOTE ADDRESS: 0:0:0:0:0:0:0:1] [HTTP METHOD: POST] [REQUEST URL: http://localhost:8488/api/documents] [RESPONSE STATUS: 500] [RESPONSE HEADERS: Vary:Origin|Vary:Origin|Vary:Origin|X-Content-Type-Options:nosniff|X-XSS-Protection:0|Cache-Control:no-cache, no-store, max-age=0, must-revalidate|Pragma:no-cache|Expires:0|X-Frame-Options:SAMEORIGIN|Content-Type:application/json|Transfer-Encoding:chunked|Date:Fri, 21 Feb 2025 05:10:15 GMT|Connection:close|] [RESPONSE BODY: {"timestamp":"2025-02-21T06:10:15.911","status":500,"error":"Internal Server Error","path":"uri=/api/documents","traceId":"67b80ab7a9392d735ffdf91096850c00","exception":{"message":"c:\\filestorage\\microdms-service\\temp\\2025\\02\\08\\08\\22\\0f95cff8-3e52-4c64-a100-759649215ac9","exceptionClass":"java.nio.file.NoSuchFileException","superClasses":["java.nio.file.NoSuchFileException","java.nio.file.FileSystemException","java.io.IOException","java.lang.Exception","java.lang.Throwable","java.lang.Object"],"stackTrace":[{"classLoaderName":null,"moduleName":"java.base","moduleVersion":"17.0.11","methodName":"translateToIOException","fileName":"WindowsException.java","lineNumber":85,"nativeMethod":false,"className":"sun.nio.fs.WindowsException"}],"cause":null}}] 
```

## Logback

Since the default logging engine of the Spring framework is Logback, we use it as well. In general, the best approach is to create one logger configuration for running in the local environment and another for the production environment. In the former case, plain text format is preferable, while in the latter, JSON format is more suitable, as it can be more easily processed by log analysis tools.

```xml
<configuration>
	<appender name="spring-message" class="ch.qos.logback.core.ConsoleAppender">
		<encoder>
			<pattern>%d{yyyy-MM-dd HH:mm:ss.SSS} [%32X{traceId:-}] %-5p SPR [%-15.15t] %-30.30c{1}%4L : %m %n</pattern>
		</encoder>
	</appender>

	<appender name="application-message" class="ch.qos.logback.core.ConsoleAppender">
		<encoder>
			<pattern>%d{yyyy-MM-dd HH:mm:ss.SSS} [%32X{traceId:-}] %-5p --- [%-15.15t] %-30.30c{1}%4L : %m %n</pattern>
		</encoder>
	</appender>

	<!-- Spring framework loggers -->
	<logger name="org.reflections" level="ERROR"/>
	<logger name="org.springframework.security.authentication" level="DEBUG"/>
	<logger name="org.springframework.boot.web.embedded.tomcat" level="INFO"/>
	<logger name="org.springframework.cache" level="TRACE"/>
	<logger name="com.zaxxer.hikari.HikariConfig" level="INFO"/>
	<logger name="com.zaxxer.hikari" level="ERROR"/>
	<logger name="org.hibernate.SQL" level="DEBUG"/>
	<logger name="org.springframework.orm.jpa" level="DEBUG"/>
	<logger name="org.hibernate.type.descriptor.sql.BasicBinder" level="TRACE"/>
	<logger name="com.thoughtworks.xstream" level="OFF"/>
	<!--
	<logger name="org.springframework.transaction.interceptor" level="TRACE"/>
	-->

	<!-- Spvitamin loggers -->
	<logger name="hu.perit.spvitamin" level="INFO" additivity="false">
		<appender-ref ref="application-message"/>
	</logger>
	<logger name="hu.perit.spvitamin.core.took" level="DEBUG" additivity="false">
		<appender-ref ref="application-message"/>
	</logger>
	<logger name="hu.perit.spvitamin.spring.keystore" level="DEBUG" additivity="false">
		<appender-ref ref="application-message"/>
	</logger>
	<logger name="hu.perit.spvitamin.spring.httplogging" level="OFF" additivity="false">
		<appender-ref ref="application-message"/>
	</logger>
	<logger name="hu.perit.spvitamin.spring.restmethodlogger" level="DEBUG" additivity="false">
		<appender-ref ref="application-message"/>
	</logger>
	<logger name="hu.perit.spvitamin.spring.security" level="INFO" additivity="false">
		<appender-ref ref="application-message"/>
	</logger>
	<logger name="hu.perit.spvitamin.spring.connectablecontext" level="DEBUG" additivity="false">
		<appender-ref ref="application-message"/>
	</logger>
	<logger name="hu.perit.spvitamin.spring.SpvitaminApplication" level="DEBUG" additivity="false">
		<appender-ref ref="application-message"/>
	</logger>
	<logger name="hu.perit.spvitamin.spring.exceptionhandler" level="DEBUG" additivity="false">
		<appender-ref ref="application-message"/>
	</logger>
	<logger name="hu.perit.spvitamin.spring.feignclients" level="DEBUG" additivity="false">
		<appender-ref ref="application-message"/>
	</logger>

	<!-- Application specific loggers -->
	<logger name="hu.perit.template.scalableservice" level="DEBUG" additivity="false">
		<appender-ref ref="application-message"/>
	</logger>
	<logger name="sun.security.ssl" level="DEBUG" additivity="false">
		<appender-ref ref="application-message"/>
	</logger>
  
	<root level="WARN">
		<appender-ref ref="spring-message"/>
	</root>
</configuration>
```

For the production environment we need other appenders like this:

```xml
<appender name="spring-message" class="ch.qos.logback.core.ConsoleAppender">
    <encoder class="net.logstash.logback.encoder.LoggingEventCompositeJsonEncoder">
        <providers>
            <timestamp>
                <fieldName>timestamp</fieldName>
                <pattern>yyyy-MM-dd'T'HH:mm:ss.SSS</pattern>
            </timestamp>
            <pattern>
                <pattern>
                    {
                    "context": "SPR",
                    "traceId": "%X{traceId:-}",
                    "level": "%level",
                    "message": "%m",
                    "thread": "%t",
                    "thread-short": "%.10t",
                    "class": "%c",
                    "line": "%L"
                    }
                </pattern>
            </pattern>
        </providers>
    </encoder>
</appender>

<appender name="application-message" class="ch.qos.logback.core.ConsoleAppender">
    <encoder class="net.logstash.logback.encoder.LoggingEventCompositeJsonEncoder">
        <providers>
            <timestamp>
                <fieldName>timestamp</fieldName>
                <pattern>yyyy-MM-dd'T'HH:mm:ss.SSS</pattern>
            </timestamp>
            <pattern>
                <pattern>
                    {
                    "context": "APP",
                    "traceId": "%X{traceId:-}",
                    "level": "%level",
                    "message": "%m",
                    "thread": "%t",
                    "thread-short": "%.10t",
                    "class": "%c",
                    "line": "%L"
                    }
                </pattern>
            </pattern>
        </providers>
    </encoder>
</appender>
```

## Log listener

The `@LoggedRestMethod` annotation sends the `LogEvent` which you can listen to with an `@EventListener`. This mechanism can be used to asynchronously post-process log events.

```java
@Data
public class LogEvent
{
    private Object source;
    private LocalDateTime eventTime;
    private boolean directionInput;
    private String clientIpAddr;
    private String externalTraceId;
    private String user;
    private String hostName;
    private String subsystemName;
    private int eventId;
    private String eventText;
    private String parameters;
    private Map<String, Object> options;
    private Arguments arguments;
}
```

This listener stores the logs in a database table.
```java
@Service
@Slf4j
@RequiredArgsConstructor
public class LogEventListener
{
    private final EventLogRepo eventLogRepo;
    private final LogEventMapper logEventMapper;

    @Async
    @EventListener
    void onApplicationEvent(LogEvent logEvent)
    {
        EventLogEntity entity = this.logEventMapper.map(logEvent);
        this.eventLogRepo.save(entity);
    }
}
```

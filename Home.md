# 1 Microservice development guideline

This guideline provides developers with an aid for Spring Boot-based development. Throughout this guide you will find
know-how tags, like this: `#know-how:custom-rest-error-response`. The source code is labeled with these tags, so you can
just search for the tags to get each relevant places of a given technology.

Table of Content
<!-- TOC -->
* [1 Microservice development guideline](#1-microservice-development-guideline)
  * [1.1 Naming conventions](#11-naming-conventions)
  * [1.2 Synchronous communication between microservices](#12-synchronous-communication-between-microservices)
  * [1.3 Unified error response](#13-unified-error-response)
  * [1.4 Stateless services](#14-stateless-services)
  * [1.5 Security](#15-security)
  * [1.6 Authentication](#16-authentication)
  * [1.7 Persistence](#17-persistence)
  * [1.8 Tracing](#18-tracing)
  * [1.9 Logging](#19-logging)
  * [1.10 Health checks](#110-health-checks)
  * [1.11 Monitoring](#111-monitoring)
  * [1.12 Version catalog](#112-version-catalog)
  * [1.13 Admin-GUI](#113-admin-gui)
  * [1.14 Loading host-dependent profiles](#114-loading-host-dependent-profiles)
  * [1.15 The pwdtool](#115-the-pwdtool)
* [2 Best Practices](#2-best-practices)
  * [2.1 JsonSerializer](#21-jsonserializer)
  * [2.2 Took](#22-took)
  * [2.3 Type Helpers](#23-type-helpers)
  * [2.4 Using OffsetDateTime wherever possible](#24-using-offsetdatetime-wherever-possible)
  * [2.5 Accessing Spring-Managed Beans from Outside](#25-accessing-spring-managed-beans-from-outside)
  * [2.6 Backend-Frontend communication](#26-backend-frontend-communication)
<!-- TOC -->

For further details of the `spvitamin` package please visit
my [blog on software development](https://github.com/nagypet/articles/wiki).

## 1.1 Naming conventions

- Microservices names are written with lowercase letters separated by a dash.
- The APIs have the same name as the implementation with an additional "-api" postfix.

## 1.2 Synchronous communication between microservices

For synchronous communication between microservices, we use REST. On the provider side, we use RestController, while on
the consumer side, we utilise a Feign client. To ensure consistent synchronisation between the two, the functionality is
defined in an interface, which is then extended by both the RestController and the Feign client. This approach allows
the Java compiler to alert us in case of any changes.

[Continue reading...](Synchronous-communication-between-microservices)

## 1.3 Unified error response

Tag: `#know-how:custom-rest-error-response`

In the example above, we saw that the Feign client can throw a `ResourceNotFoundException`. This means that on the
client side, we don’t need to deal with HTTP error codes, as the same exception that was thrown by the provider will be
reconstructed

[Continue reading...](Unified-error-response)

## 1.4 Stateless services

It is important to anticipate that in a K8s or Openshift cluster, the pod will run in multiple instances. In such cases,
it is crucial to understand that we cannot predict which pod will receive a given request. Therefore, microservices must
not store any data in memory that might be required to handle a request.

[Continue reading...](Stateless-services)

## 1.5 Security

In our applications, we manage permissions based on user account roles. The `spvitamin` library provides a flexible
implementation that allows us to handle this comprehensively.

The approach consists of the following steps:

- **Defining accounts**, which can be local users, Active Directory (AD) users, or AD groups.
- **Mapping accounts to roles**, specifying which roles are assigned to each account.
- **Defining role-based permissions**, allowing us to control access at the endpoint level.

Let’s see how this works in practice.

[Continue reading...](Security)

## 1.6 Authentication

To ensure authentication functions properly, our application must implement the `AuthApi` interface. The
`JwtTokenProvider` class generates a token in the form of an `AuthorizationToken` object.

[Continue reading...](Authentication)

## 1.7 Persistence

- General thoughts on database design
- Guidelines for Java Implementation
- Connecting to the database
- Retryer
- Liquibase
- Auditing
- Optimistic locking
- Pessimistic locking
- No locking
- Best practices

[Continue reading...](Persistence)

## 1.8 Tracing

Tracing is responsible for tracking the execution of a request across multiple microservices. To achieve this, the
following dependencies are required:

```
implementation 'io.micrometer:micrometer-tracing'
implementation 'io.micrometer:micrometer-tracing-bridge-brave'
```

The `micrometer-tracing-bridge-brave` automatically put the trace context into the current thread.

The trace ID must be included in the logs.

In case of logback: `[%32X{traceId:-}]`

```xml

<appender name="application-message" class="ch.qos.logback.core.ConsoleAppender">
	<encoder>
		<pattern>%d{yyyy-MM-dd HH:mm:ss.SSS} [%32X{traceId:-}] %-5p --- [%-15.15t] %-30.30c{1}%4L : %m %n</pattern>
	</encoder>
</appender>
```

If you need to retrieve the current trace ID anywhere in the code, you can do it as follows:

```java
import io.micrometer.tracing.Span;
import io.micrometer.tracing.Tracer;

@Component
@RequiredArgsConstructor
public class AnyClass
{
    private final Tracer tracer;

    private String getTraceId()
    {
        final Span span = tracer.currentSpan();
        return span != null
                ? span.context().traceId()
                : null;
    }
}
```

In the case of asynchronous execution, it is necessary to ensure the propagation of the ThreadContext to the new thread.

```java
// Persisting keywords parallel
AsyncContext context = AsyncContext.getContext();
keywords.

stream().

parallel().

forEach(keyword ->{
        ContextReplicator.

setContext(context);
    CheckedExceptionConverter.

invokeVoid(() ->keywordService.

saveKeyword(documentEntity.getDocId(),keyword));
        });
```

The classes `AsyncContext` and `ContextReplicator` are part of the `spvitamin-spring-security` package. These will
replicate not only the ThreadContext but the SecurityContext as well.

## 1.9 Logging

Starting the discussion from a broader perspective, the first thing we need to understand is why logging is essential.
The main reason is that we cannot debug in a production environment. Even if we could, it wouldn’t be of much help, as
issues reported by customers can only be reproduced in a local test environment in the simplest cases. If they were easy
to reproduce, our testers would have already found them. :-)

We need to prepare for issues that arise specifically in the production environment under special conditions. This is
why we require logging that allows us to identify the root cause of errors occurring in the live system. At the same
time, we must be mindful to log as little as possible, as logs consume a significant amount of storage space.

There is extensive support for logging in the `spvitamin-spring-logging` package. Let's go through these features one by
one.

- Endpoint-level logging with `@LoggedRestMethod`
- StackTracer
- ObjectLogger
- HttpLogger
- Logback
- Log listener

[Continue reading...](Logging)

## 1.10 Health checks

In a Kubernetes or OpenShift cluster, the cluster is responsible for managing services and restarting them when
necessary. To support this, we typically use three endpoints within the health check mechanism:

- Startup: This is used to verify that all necessary conditions for the application to run are met during startup. We
  can include all relevant health contributors here.
- Readiness: This indicates whether the application is ready to handle traffic. If a service depends on external
  resources (e.g., a database or a message broker), it should not receive requests until these dependencies are
  available. Kubernetes will only route traffic to a pod if its readiness check passes.
- Liveness: This checks whether the application is still running correctly. If this check fails, Kubernetes will restart
  the pod. It is useful for detecting unrecoverable application failures, such as deadlocks or memory leaks.

To enable these endpoints, they must be properly configured in the application.yaml file.

```yaml
management:
  endpoint:
    refresh.enabled: true
    health:
      probes:
        enabled: true
      show-details: always
      group:
        startup:
          include: "ping, diskSpace, db, redis, ..."
        readiness:
          include: "ping, readinessState"
        liveness:
          include: "ping, livenessState"
```

Spring Boot provides built-in support for handling readiness and liveness endpoints, and these work exceptionally well.
The key consideration is to ensure that external dependencies are not included in the liveness check. For example,
database health should not be part of the liveness probe, as restarting the pod in the event of a database outage
usually does not resolve the issue — in fact, it may make the situation worse.

## 1.11 Monitoring

- Improved database health indicator
- Performance metrics
- Application specific metrics

[Continue reading...](Monitoring)

## 1.12 Version catalog

In a system consisting of many microservices, keeping the versions of third-party components consistent can be
challenging. As a result, the final outcome can become chaotic—sometimes multiple versions of the same component end up
on the classpath, and which one gets loaded is purely a matter of chance. This is where version-catalog.toml comes in
handy.

With this file, we can define component versions in a single place.

[Continue reading...](Version-catalog)

## 1.13 Admin-GUI

To easily determine whether a service is running and, if so, which version it is using, the spvitamin package includes
an admin GUI. This interface is typically accessible at the service's domain address, but the access path can be
configured as needed.

![](docs/images/06_admin_gui.jpg)

[Continue reading...](Admin-gui)

## 1.14 Loading host-dependent profiles

Sometimes configurations depend on the host where the application is running. The `SpvitaminApplication` can load
additional profiles depending on the host.

**Dependencies**: `spvitamin-spring-general`.

[Continue reading...](Loading-host-dependent-profiles)

## 1.15 The pwdtool

In the `spvitamin` package there is a command-line utility which can encrypt and decrypt passwords. Build the pwdtool
first with `./gradlew clean dist`, and copy the whole folder into some other place, where you will set the
project-specific salt. **Example**: `wstemplate/util/pwdtool`.

[Continue reading...](The-pwdtool)

# 2 Best Practices

## 2.1 JsonSerializer

**Dependencies**: `spvitamin-json-time`.

This is a properly configured Json and Yaml mapper based on `ObjectMapper`. It uses the `SpvitaminTimeModul` which is an
improved version of the `JavaTimeModul`. Please see the comparison here.

[How to make a super robust json time converter](https://github.com/nagypet/articles/wiki/How-to-make-a-super-robust-json-time-converter).

Usage:

```java
String json = JSonSerializer.toJson(object);

MyClass myClass = JSonSerializer.fromJson(myClassInJson, MyClass.class);
```

Use it everywhere instead of the plain `ObjectMapper`.

## 2.2 Took

To print the execution time of a method we can use the Took class.

```java
void myFunction()
{
    try (Took took = new Took())
    {
      ...
    }
}
```

This will create the following log entry.

```
2025-02-21 06:10:15.900 [67b80ab7a9392d735ffdf91096850c00] DEBUG --- [nio-8488-exec-1] h.p.s.c.t.Took                 137 : h.p.m.r.DocumentController.createDocument() took 17 ms. Start time: 2025-02-21 06:10:15.882, end time: 2025-02-21 06:10:15.899 
```

## 2.3 Type Helpers

`spvitamin-core` package:

- ListUtils
- LocalDateTimeUtils
- LongUtils
- MapUtils

`spvitamin-json-time` package:

- OffsetDateTimeUtils

[Continue reading...](Type-helpers)

## 2.4 Using OffsetDateTime wherever possible

When it comes to handling date and time, the primary data type that should come to mind is `OffsetDateTime`. Whether
it's data exchange between the backend and frontend or communication between backends, always use `OffsetDateTime`.

Why?

- It includes the time zone offset, making the timestamp unambiguous.
- It can easily be read in local time as well.

Example:
`2025-02-21T06:10:15.900+0200`

The second-best option is `ZonedDateTime`, which, in addition to the offset, also contains the time zone name. However,
in most cases, we don’t need this level of detail.

I once worked on a large project where the task was to implement an online credit transfer system. The system also
supported scheduled transfers, allowing customers to specify the exact time when the transfer should be executed.

A lot of errors occurred because the frontend returned the desired execution time using the `LocalDateTime` data type.
Naturally, it makes a huge difference if someone is sitting in Honolulu and enters, for example, 2025-02-**22** 09:11:
00, because if the European server executes the transfer at that local European time, this would mean in Honolulu
2025-02-**21** 22:11:00.

As a result, the transfer would be executed a **whole day earlier** than the Hawaiian user intended.

## 2.5 Accessing Spring-Managed Beans from Outside

**Dependencies**: `spvitamin-spring-general`.

**Tag**: `#know-how:access-spring-managed-beans-from-outside`

In a POJO, where the Spring DI doesn't work, we can use the `SpringContext` class.

```java
AuthorizationService authorizationService = SpringContext.getBean(AuthorizationService.class);
```

## 2.6 Backend-Frontend communication

See [Ngface](https://github.com/nagypet/ngface).

Working demos:
- https://ngface.perit.hu/
- https://demo.microdms.com/ (https://microdms.com)

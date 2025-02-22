**Dependencies**: `spvitamin-spring-general`.

Contents:
<!-- TOC -->
  * [ControllerAdvice](#controlleradvice)
  * [Feign Error Decoder](#feign-error-decoder)
  * [Common Exception classes](#common-exception-classes)
<!-- TOC -->

## ControllerAdvice

Tag: `#know-how:controller-advice`

In the example above, we saw that the Feign client can throw a `ResourceNotFoundException`. This means that on the
client side, we don’t need to deal with HTTP error codes, as the same exception that was thrown by the provider will be
reconstructed. This is handled by the `ApplicationSpecificRestExceptionHandler` class.

```java

@Order(Ordered.HIGHEST_PRECEDENCE)
@ControllerAdvice
@Slf4j
@RequiredArgsConstructor
public class ApplicationSpecificRestExceptionHandler extends DefaultRestExceptionResponseHandler
{
    private final Tracer tracer;

    private String getTraceId()
    {
        final Span span = tracer.currentSpan();
        return span != null
                ? span.context().traceId()
                : null;
    }

    @ExceptionHandler({Exception.class})
    public ResponseEntity<RestExceptionResponse> applicationSpecificExceptionHandler(Exception ex, WebRequest request)
    {
        return super.exceptionHandler(ex, request, getTraceId());
    }
}
```

The error response looks like this in Json:

```json
{
  "timestamp": "2025-02-13T14:03:22.039",
  "status": 404,
  "error": "Not Found",
  "path": "uri=/api/service/users/2",
  "traceId": "67aded999bbae151c26b8dd40f8bfbe3",
  "exception": {
    "message": "No user found by userId: 2",
    "exceptionClass": "hu.perit.spvitamin.spring.exception.ResourceNotFoundException",
    "superClasses": [
      "hu.perit.spvitamin.spring.exception.ResourceNotFoundException",
      "java.lang.Exception",
      "java.lang.Throwable",
      "java.lang.Object"
    ],
    "stackTrace": [
      {
        "classLoaderName": null,
        "moduleName": null,
        "moduleVersion": null,
        "methodName": "getUserDTOById",
        "fileName": "UserServiceImpl.java",
        "lineNumber": 90,
        "nativeMethod": false,
        "className": "hu.perit.template.authservice.services.impl.user.UserServiceImpl"
      }
    ],
    "cause": null
  }
}
```

## Feign Error Decoder

The `RestExceptionResponseDecoder` class will reconstruct the exception on the client side.

```java
public class RestExceptionResponseDecoder implements ErrorDecoder
{
    private final ErrorDecoder defaultErrorDecoder = new Default();

    @Override
    public Exception decode(String methodKey, Response response)
    {
        HttpStatus httpStatus = HttpStatus.resolve(response.status());
        if (httpStatus != null && httpStatus.isError())
        {
            if (response.body() != null)
            {
                try
                {
                    String body = Util.toString(response.body().asReader(StandardCharsets.UTF_8));
                    RestExceptionResponse exceptionResponse = JsonSerializable.fromJson(body, RestExceptionResponse.class);
                    Exception ex = this.getException(exceptionResponse);
                    if (ex != null)
                    {
                        return ex;
                    }
                }
                catch (IOException ex)
                {
                    // Error response could not be converted into a RestExceptionResponse
                }
            }
        }

        return this.defaultErrorDecoder.decode(methodKey, response);
    }


    private Exception getException(RestExceptionResponse exceptionResponse)
    {
        if (exceptionResponse != null && exceptionResponse.getException() != null)
        {
            return exceptionResponse.getException().toException();
        }
        return null;
    }
}
```

If the original exception class is not available on the client side, (e.g. `SqlServerException` or some provider
specific one) an instance of `ServerException` will be thrown. If you only want to log the exception, our
`ServerException` behaves like the original exception. The method `toString()` provides the very same output as the
original exception.

There is a wrapper class `ExceptionWrapper` which can be created out of a `Throwable`. No matter if the `Throwable` was
a `ServerException` or a regular exception, the wrapper handles both types identically.

```java

@Override
public boolean isFatalException(Throwable ex)
{
    ExceptionWrapper exception = ExceptionWrapper.of(ex);

    if (exception.causedBy("org.apache.http.conn.ConnectTimeoutException")
            || exception.causedBy("org.apache.http.NoHttpResponseException")
            || exception.causedBy("org.apache.http.conn.HttpHostConnectException")
    )
    {
        return false;
    }

    return true;
}
```

The method `causedBy` is more advanced than `instanceof` because the first returns true if the exception itself is an
instance of the parameter, or the parameter is anywhere in the cause chain.

## Common Exception classes

We can make the most of this mechanism by using the exception classes defined in the `spvitamin-spring-general` package consistently across the entire system, in every microservice. These are:

| Exception                      | HTTP status         | HTTP status code |
|--------------------------------|---------------------|------------------|
| AuthorizationException         | FORBIDDEN           | 403              |
| CannotConnectException         | SERVICE_UNAVAILABLE | 503              |
| CannotLoadException            | SERVICE_UNAVAILABLE | 503              |
| CannotProcessException         | CONFLICT            | 409              |
| InvalidInputException          | BAD_REQUEST         | 400              |
| ResourceAlreadyExistsException | CONFLICT            | 409              |
| ResourceNotFoundException      | NOT_FOUND           | 404              |


The above exception classes are automatically handled by the `DefaultRestExceptionResponseHandler` class, generating the HTTP error codes specified in the table.

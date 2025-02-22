Contents:
<!-- TOC -->
  * [Api](#api)
  * [Feign client](#feign-client)
  * [Using the Feign client within the consumer](#using-the-feign-client-within-the-consumer)
  * [ResponseEntityUtils](#responseentityutils)
<!-- TOC -->

For synchronous communication between microservices, we use REST. On the provider side, we use RestController, while on the consumer side, we utilise a Feign client. To ensure consistent synchronisation between the two, the functionality is defined in an interface, which is then extended by both the RestController and the Feign client. This approach allows the Java compiler to alert us in case of any changes.

![](docs/images/01_providers_consumers.jpg)

<div style="display: flex; align-items: start;">
  <img src="docs/images/02_package_structure.jpg" style="height: 100%; margin-right: 20px;">
  <div>
    We compile the API interface and the Feign client into a library, which is then imported as a dependency in both the consumer and the provider.
  </div>
</div>

## Api

```java
public interface TemplateAuthServiceApi
{
    List<UserDTOFiltered> getAllUsers();
    UserDTO getUserById(Long userId) throws ResourceNotFoundException;
    ResponseUri createUser(CreateUserParams createUserParams);
    void updateUser(Long userId, UpdateUserParams updateUserParams) throws ResourceNotFoundException;
    void deleteUser(Long userId) throws ResourceNotFoundException;
    void addRole(Long userId, RoleSet roleSet) throws ResourceNotFoundException;
    void deleteRole(Long userId, RoleSet roleSet) throws ResourceNotFoundException;
}
```

## Feign client

```java
public interface TemplateAuthServiceClient extends TemplateAuthServiceApi
{
    String BASE_URL_USERS = "/api/users";
    String PATH_ROLES = "/roles";

    @GetMapping(BASE_URL_USERS)
    @Override
    List<UserDTOFiltered> getAllUsers();

    @GetMapping(BASE_URL_USERS + "/{userId}")
    @Override
    UserDTO getUserById(
            @PathVariable Long userId
    ) throws ResourceNotFoundException;

    @PostMapping(BASE_URL_USERS)
    @Override
    ResponseUri createUser(
            @RequestBody CreateUserParams createUserParams
    );
    ...
}
```

## Using the Feign client within the consumer

```groovy
dependencies {
    implementation platform(libs.spvitamin)
    implementation platform(libs.spring.cloud)

    implementation project(':template-auth-service-api')
    implementation project(':spvitamin-spring-cloud-feign')
    implementation 'org.springframework.cloud:spring-cloud-starter-openfeign'
}
```
```java
@Service
@RequiredArgsConstructor
public class UserServiceImpl implements UserService
{
    private TemplateAuthServiceClient templateAuthServiceClient;

    @PostConstruct
    private void setup()
    {
        this.templateAuthServiceClient = SimpleFeignClientBuilder.newInstance()
                .requestInterceptor(new ForwardingAuthRequestInterceptor())
                .build(TemplateAuthServiceClient.class, "http://localhost:8410");
    }


    @Override
    public UserDTO getUserById(long userId) throws ResourceNotFoundException
    {
        return this.templateAuthServiceClient.getUserById(userId);
    }
}
```

The `SimpleFeignClientBuilder` automatically handles the error decoder, the logger, and the propagation of the traceId in the traceparent header through the `TracingFeignInterceptor` class.

```java
public class SimpleFeignClientBuilder
{
    private final Feign.Builder builder;
    private final RequestInterceptorAdapter requestInterceptorAdapter = new RequestInterceptorAdapter();

    public static SimpleFeignClientBuilder newInstance()
    {
        return new SimpleFeignClientBuilder();
    }


    public SimpleFeignClientBuilder()
    {
        // Adding the TracingFeignInterceptor
        this.requestInterceptorAdapter.addInterceptor(new TracingFeignInterceptor());

        ObjectMapper objectMapper = SpringContext.getBean(ObjectMapper.class);
        FeignProperties feignProperties = SysConfig.getFeignProperties();
        this.builder = Feign.builder()
                .contract(new SpringMvcContract())
                .requestInterceptor(this.requestInterceptorAdapter)
                .decoder(new JacksonDecoder(objectMapper))
                .encoder(new JacksonEncoder(objectMapper))
                .retryer(new Retryer.Default(feignProperties.getRetry().getPeriod(), feignProperties.getRetry().getMaxPeriod(), feignProperties.getRetry().getMaxAttempts()))
                .logger(new Slf4jLogger(getClass()))
                .logLevel(getLevel(feignProperties.getLoggerLevel()))
                .errorDecoder(new RestExceptionResponseDecoder());
    }


    private static Logger.Level getLevel(String level)
    {
        return Logger.Level.valueOf(level.toUpperCase());
    }


    public SimpleFeignClientBuilder requestInterceptor(RequestInterceptor requestInterceptor)
    {
        this.requestInterceptorAdapter.addInterceptor(requestInterceptor);
        return this;
    }


    public <T> T build(Class<T> apiType, String url)
    {
        return this.builder.target(apiType, url);
    }
}
```

The `ForwardingAuthRequestInterceptor` forwards the bearer token to the called microservice.

The parameters of the Feign client can be specified partly under the `spring.cloud.openfeign` keys and partly under the `feign` keys. I have consolidated these under the `spvitamin.feign` key. This allows us to specify all the relevant parameters in one place, which are then considered by the SimpleFeignClientBuilder.

```yaml
spvitamin:
  feign:
    logger-level: FULL
    retry:
      max-attempts: 3
      max-period: 2000
      period: 500
```

## ResponseEntityUtils

**Dependencies**: `spvitamin-spring-general`.

To get the body easily from a `ResponseEntity`, we can use the `ResponseEntityUtils` class like this:

```java
ResponseClass = ResponseEntityUtils.get(responseEntity);
```

```java
public final class ResponseEntityUtils
{
    public static <T> T get(ResponseEntity<T> responseEntity)
    {
        if (responseEntity != null && responseEntity.hasBody())
        {
            return responseEntity.getBody();
        }

        throw new IllegalStateException("Invalid http response!");
    }
}
```

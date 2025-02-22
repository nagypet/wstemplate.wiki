**Dependencies**: `spvitamin-spring-server`.

Contents:
<!-- TOC -->
  * [Improved database health indicator](#improved-database-health-indicator)
  * [Performance metrics](#performance-metrics)
  * [Application specific metrics](#application-specific-metrics)
<!-- TOC -->

## Improved database health indicator

The health endpoint is invoked every 5 to 15 seconds, depending on the Prometheus configuration. Spring Boot provides a built-in database health indicator, but it is not entirely reliable and can be improved. The issue arises when the database becomes unavailable. Typically, we configure a 90-second socket timeout, whereas Prometheus expects a response within just 5 seconds. Consequently, when the database disconnects, the health indicator fails to return data, resulting in a gap in the graph.

To address this issue, we can implement a custom health indicator for the database with a defined timeout. If the database is unreachable, it will return a DOWN status after 2 to 3 seconds, ensuring more accurate monitoring.

First, let's disable the standard database health indicator:
```yaml
management:
  health:
    db.enabled: false
    ldap.enabled: false
    refresh.enabled: false
```

Then, create a new health indicator, like this:

```java
@Component
@Slf4j
@DependsOn("metricsProperties")
@RequiredArgsConstructor
public class HealthIndicatorDatabase extends AbstractHealthIndicator
{
    private static final String STATUS = "Status";

    private final NativeQueryRepo nativeQueryRepo;

    private TimeoutLatch timeoutLatch;

    @PostConstruct
    void postConstruct()
    {
        this.timeoutLatch = new TimeoutLatch(SysConfig.getMetricsProperties().getMetricsGatheringHysteresisMillis());
    }

    @Override
    protected void doHealthCheck(Health.Builder builder) throws Exception
    {
        LocalDateTime timestamp = LocalDateTime.now();
        builder.withDetail("Timestamp",
                timestamp.format(DateTimeFormatter.ofPattern(Constants.DEFAULT_JACKSON_TIMESTAMPFORMAT)));

        if (this.timeoutLatch.isClosed())
        {
            log.info("Health check failed: the Database server was down, waiting some time before checking it again.");
            builder.down();
            builder.withDetail(STATUS, "Database server was down, waiting some time before checking it again.");
            return;
        }

        try
        {
            boolean serviceUpAndRunning = AsyncExecutor.invoke(this::checkDbUpAndRunning, false);
            if (serviceUpAndRunning)
            {
                builder.up();
                builder.withDetail(STATUS, "Database server is up and running");
            }
            else
            {
                log.error("Health check failed: the database server is down!");
                builder.down();
                builder.withDetail(STATUS, "Database server is down!");
            }
        }
        catch (RuntimeException ex)
        {
            this.timeoutLatch.setClosed();
            log.error(String.format("Health check failed: %s", ex));
            builder.down();
            builder.withException(ex);
        }
        catch (TimeoutException ex)
        {
            this.timeoutLatch.setClosed();
            log.error("Health check failed: the database server cannot be reached (timeout)!");
            builder.down();
            builder.withDetail(STATUS, "Database server cannot be reached (timeout)!");
        }
    }

    boolean checkDbUpAndRunning()
    {
        // Use SELECT 1 FROM DUAL with ORACLE
        Object result = this.nativeQueryRepo.getSingleResult("SELECT 1", false);
        return (result instanceof Integer && result.equals(1)) || (result instanceof BigDecimal && result.equals(BigDecimal.ONE));
    }
}
```

The database availability check is performed using the SELECT 1 statement. However, this is executed asynchronously via an AsyncExecutor:

```java
boolean serviceUpAndRunning = AsyncExecutor.invoke(this::checkDbUpAndRunning, false);
```

The entire mechanism has been reinforced with an additional safeguard - the `TimeoutLatch` class. The key idea behind this is to prevent hammering the database every 5 seconds when it is unavailable. Without this safeguard, repeated checks would consume more and more Tomcat threads for 90 seconds at a time, ultimately reducing the capacity for handling legitimate requests.

To mitigate this, we introduced the TimeoutLatch class, which, once it transitions to a closed state, remains closed for 30 seconds before reopening. This ensures that in the event of a database failure, health checks occur at most every 30 seconds.

After this, we can include the new health indicator in the Prometheus endpoint. This is done in the `MicrometerMetricsService` class. 

```java
@Service
@Getter
@Slf4j
public class MicrometerMetricsService
{
    private static final String METRIC_HEALTH = Constants.SUBSYSTEM_NAME.toLowerCase() + ".health";

    private final List<HealthIndicator> healthIndicators;

    public MicrometerMetricsService(MeterRegistry registry, HealthContributorRegistry healthContributorRegistry)
    {
        // Health indicators
        this.healthIndicators = healthContributorRegistry.stream()
                .map(this::getIndicatorFromContributor)
                .toList();
        Gauge.builder(METRIC_HEALTH, healthIndicators, MicrometerMetricsService::healthToCode)
                .description("The current value of the composite health endpoint").register(registry);
   }

    private HealthIndicator getIndicatorFromContributor(NamedContributor<HealthContributor> namedContributor)
    {
        log.debug(String.format("Using health contributor: '%s'", namedContributor.getName()));

        HealthContributor contributor = namedContributor.getContributor();
        if (contributor instanceof HealthIndicator healthIndicator)
        {
            return healthIndicator;
        }

        if (contributor instanceof CompositeHealthContributor compositeHealthContributor)
        {
            for (NamedContributor<HealthContributor> elementOfComposite : compositeHealthContributor)
            {
                return getIndicatorFromContributor(elementOfComposite); // NOSONAR
            }
        }

        throw new UnexpectedConditionException();
    }

    private static int healthToCode(List<HealthIndicator> indicators)
    {
        for (HealthIndicator indicator : indicators)
        {
            Status status = indicator.health().getStatus();
            if (Status.DOWN.equals(status))
            {
                return 0;
            }
        }

        return 1;
    }
}
```

If we run the application we will se in the log:

```
2025-02-20 06:48:34.083 DEBUG --- [main           ] t.a.m.MicrometerMetricsService  68 : Using health contributor: 'healthIndicatorDatabase' 
2025-02-20 06:48:34.084 DEBUG --- [main           ] t.a.m.MicrometerMetricsService  68 : Using health contributor: 'livenessState' 
2025-02-20 06:48:34.084 DEBUG --- [main           ] t.a.m.MicrometerMetricsService  68 : Using health contributor: 'readinessState' 
2025-02-20 06:48:34.084 DEBUG --- [main           ] t.a.m.MicrometerMetricsService  68 : Using health contributor: 'diskSpace' 
2025-02-20 06:48:34.084 DEBUG --- [main           ] t.a.m.MicrometerMetricsService  68 : Using health contributor: 'ping' 
```

What the /actuator/health endpoint returns:
```json
{
  "status": "UP",
  "components": {
    ...
    "healthIndicatorDatabase": {
      "status": "UP",
      "details": {
        "Timestamp": "2025-02-20T06:56:26.153",
        "Status": "Database server is up and running"
      }
    },
    ...
}
```

## Performance metrics

**Dependencies**: `spvitamin-spring-server`.

We often want to monitor the performance of a specific endpoint in Grafana. For this, we primarily need two key metrics:

- The endpoint load in calls per minute
- The average response time in milliseconds

This is where the `DualMetric` class comes in, which can be utilised as follows within the `MicrometerMetricsService`.

```java
@Service
@Getter
@Slf4j
public class MicrometerMetricsService
{
    private final DualMetric metricService;

    public MicrometerMetricsService(MeterRegistry registry)
    {
        this.metricService = new DualMetric(registry, Constants.SUBSYSTEM_NAME.toLowerCase(), "service");
    }
}
```

The usage in the RestController class:
```java
    @Override
    @LoggedRestMethod(eventId = 1, subsystem = Constants.SUBSYSTEM_NAME)
    public Integer makeSomeLongCalculation() throws InterruptedException
    {
        try (Took took = new TookWithMetric(this.micrometerMetricsService.getMetricService(), null, false))
        {
            ...
        }
    }
```

As a result, we will have the following 3 metrics in the Prometheus endpoint:

```
# HELP template_scalable_service_count_service_total  
# TYPE template_scalable_service_count_service_total counter
template_scalable_service_count_service_total 0.0

# HELP template_scalable_service_avgexecutiontime_service_ms The average execution time of last 50 service operations
# TYPE template_scalable_service_avgexecutiontime_service_ms gauge
template_scalable_service_avgexecutiontime_service_ms 0.0

# HELP template_scalable_service_performance_service_ms The performance of last 50 service operations
# TYPE template_scalable_service_performance_service_ms gauge
template_scalable_service_performance_service_ms 0.0
```

- avgexecutiontime: the average execution time of last 50 requests.
- performance: this metric characterises the overall performance of the service. It measures how many operations the service has executed within the duration of the last 50 calls. For instance, if the service has handled 100 requests in one second, the performance metric will be 10 ms.
The calculation is based on actual execution times, ensuring that the metric remains accurate even if, for example, the 50th request arrives with a delay of one minute.    


## Application specific metrics

Sometimes, we need to display certain internal characteristics of the application. These may include:

- The number of logged-in users
- The number of messages sent via Kafka in an asynchronous communication system
- The number of documents in a document archive
- The amount of available disk space

First, we need a data provider class, which then needs to be integrated with Prometheus. Let’s see how this can be done.

The data provider:

```java
@Slf4j
@Service
@RequiredArgsConstructor
public class MetricsProviderService
{
    private final UserRepo userRepo;

    private TimeoutLatch timeoutLatch;

    @PostConstruct
    void postConstruct()
    {
        this.timeoutLatch = new TimeoutLatch(SysConfig.getMetricsProperties().getMetricsGatheringHysteresisMillis());
    }

    public double getUserCountMetric()
    {
        if (this.timeoutLatch.isClosed())
        {
            log.info("Getting total user count failed! The Database server was down, waiting some time before checking it again.");
            return 0.0;
        }

        try
        {
            return AsyncExecutor.invoke(this::getTotalUserCount, 0L);
        }
        catch (RuntimeException ex)
        {
            this.timeoutLatch.setClosed();
            log.error(StackTracer.toString(ex));
        }
        catch (TimeoutException ex)
        {
            this.timeoutLatch.setClosed();
            log.error(String.format("getTotalUserCount() did not complete within %d ms! The database is not reachable or slow!",
                SysConfig.getMetricsProperties().getTimeoutMillis()));
        }

        return 0.0;
    }


    private long getTotalUserCount()
    {
        return userRepo.count();
    }
}
```

Integrating with Prometheus:

```java
@Service
@Getter
@Slf4j
public class MicrometerMetricsService
{
    private static final String TOTAL_USER_COUNT_METRIC = Constants.SUBSYSTEM_NAME.toLowerCase() + ".total_user_count";

    private final MetricsProviderService metricsProviderService;

    public MicrometerMetricsService(MeterRegistry registry, MetricsProviderService metricsProviderService)
    {
        this.metricsProviderService = metricsProviderService;

        // Total count of users
        Gauge.builder(TOTAL_USER_COUNT_METRIC, this.metricsProviderService, MetricsProviderService::getUserCountMetric)
                .description(String.format("The total count of users in the %s table", UserEntity.TABLE_NAME)).baseUnit("pcs").register(registry);
    }
}
```

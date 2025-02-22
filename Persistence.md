**Dependencies**: `spvitamin-spring-data`.

Contents:
<!-- TOC -->
  * [General rules](#general-rules)
  * [Guidelines for Java Implementation](#guidelines-for-java-implementation)
  * [Package structure](#package-structure)
  * [Dependencies](#dependencies)
  * [Connecting to the database](#connecting-to-the-database)
  * [Retryer](#retryer)
  * [Liquibase](#liquibase)
  * [Auditing](#auditing)
  * [Optimistic locking](#optimistic-locking)
  * [Pessimistic locking](#pessimistic-locking)
  * [No locking](#no-locking)
  * [Best practices](#best-practices)
    * [Entity services](#entity-services)
    * [Use updaters instead of select, update and save](#use-updaters-instead-of-select-update-and-save)
<!-- TOC -->

## General rules

- Each table has a **primary key** of type `bigint`. We do not use composite primary keys or real-world objects as primary keys. This greatly simplifies the establishment of relationships between tables and makes the Hibernate implementation more straightforward.
- An exception to this rule are join tables implementing `ManyToMany` relationships, where the composite primary key consists of two fields matching the primary keys of the related tables.
- We use **sequences to generate primary keys** and avoid using the `@Identity` annotation. This is because sequences allow the allocation of many unique keys at once, supporting the batch-insert method. This is very important if we have to handle big chunks of data fast. 
- We avoid database-specific solutions, such as triggers.
- **Enums** are stored by their numeric value because this enables more efficient searching with large datasets.
- Only **two data types are used for storing numbers**: `bigint` and `decimal(20,2)`, which correspond to Long and BigDecimal in Java, respectively.
- For tables that, due to the nature of the application, cannot avoid concurrent editing by multiple clients, optimistic locking is applied using the `RECVERSION` field.
- We strive to normalize the database.

## Guidelines for Java Implementation
- **Hibernate** is used whenever possible.
- The name of entities includes the **Entity suffix**.
- We **avoid native SQL queries** and other database-specific solutions to ensure portability.
- We pay attention to scalability by not solely relying on Spring Boot transactions but applying database-level write locks where necessary. This allows multiple instances of the service to run in parallel.
- Entity relationships are used only when absolutely necessary because they make it difficult to control which data is actually loaded. Unnecessary joins may occur, which can be critical for performance, especially in applications dealing with large amounts of data. 
- We avoid update or delete operations that affect more than a few hundred records, as they could excessively increase the size of the database's transaction log and raise the risk of deadlocks.
- **Timestamps are stored in UTC** to avoid issues arising from daylight saving time changes. In entities, the `OffsetDateTime` type is used.

## Package structure

There may be more than one database in the application. We recommend the following package structure.

![](docs/images/03_db_package_structure.jpg)

## Dependencies

```groovy
dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-data-jpa'
    implementation 'org.springframework.retry:spring-retry'
    implementation libs.liquibase.core
    implementation project(':spvitamin-spring-data')
    
    // H2
    runtimeOnly 'com.h2database:h2'
    // PostgreSQL
    runtimeOnly 'org.postgresql:postgresql'
    ...
}
```

The `spvitamin-spring-data` is a collection of helper classes that make the usage of the database simpler and more robust.

## Connecting to the database

Tag: `#know-how:hibernate-configuration`

The configuration of the EntityManager and TransactionManager are in the DemoDbConfig class.

```java
@Configuration
@EnableTransactionManagement
@EnableJpaRepositories(basePackages = DemoDbConfig.PACKAGES,
        entityManagerFactoryRef = DemoDbConfig.ENTITY_MANAGER_FACTORY,
        transactionManagerRef = DemoDbConfig.TRANSACTION_MANAGER)
@EnableJpaAuditing(auditorAwareRef = "auditorProvider")
@Slf4j
public class DemoDbConfig
{
    static final String PACKAGES = "hu.perit.template.authservice.db.demodb"; (1)
    public static final String ENTITY_MANAGER_FACTORY = "entityManagerFactory"; (2)
    static final String TRANSACTION_MANAGER = "transactionManager"; (3)

    public static final String PERSISTENCE_UNIT = "demodb"; (4)
    private static final String DATASOURCE = "dataSource";

    private final ConnectionParam connectionParam;

    public DemoDbConfig(DatasourceCollectionProperties dbProperties)
    {
        this.connectionParam = new ConnectionParam(dbProperties.getDatasource().get(PERSISTENCE_UNIT));
    }


    @Primary (5)
    @Bean(name = DATASOURCE)
    @DependsOn("SpvitaminSpringContext")
    public DataSource dataSource()
    {
        log.debug(String.format("creating DataSource for '%s'", PERSISTENCE_UNIT));

        // False bug report: Use try-with-resources or close this "DynamicDataSource" in a "finally" clause
        DynamicDataSource ds = new DynamicDataSource(); (6)

        ds.setConnectionParam(this.connectionParam);

        return ds;
    }

    @Primary (5)
    @Bean(name = ENTITY_MANAGER_FACTORY)
    public LocalContainerEntityManagerFactoryBean entityManagerFactory(EntityManagerFactoryBuilder builder, @Qualifier(DATASOURCE) DataSource dataSource)
    {
        Map<String, String> properties = new HashMap<>();
        properties.put(JdbcSettings.DIALECT, this.connectionParam.getDialect());
        properties.put(JdbcSettings.CONNECTION_HANDLING, PhysicalConnectionHandlingMode.DELAYED_ACQUISITION_AND_RELEASE_AFTER_TRANSACTION.name());
        properties.put(SchemaToolingSettings.HBM2DDL_AUTO, this.connectionParam.getDdlAuto());
        properties.put(TransactionSettings.ENABLE_LAZY_LOAD_NO_TRANS, "true");
        properties.put(BatchSettings.STATEMENT_BATCH_SIZE, "100");
        properties.put(BatchSettings.ORDER_INSERTS, "true");
        properties.put(BatchSettings.ORDER_UPDATES, "true");
        //properties.put(AvailableSettings.BATCH_VERSIONED_DATA, "true");
        properties.put(AvailableSettings.JAKARTA_LOCK_TIMEOUT, "3000");

        return builder.dataSource(dataSource).packages(PACKAGES).persistenceUnit(PERSISTENCE_UNIT).properties(properties).build();
    }

    @Primary (5)
    @Bean(name = TRANSACTION_MANAGER)
    public PlatformTransactionManager transactionManager(@Qualifier(ENTITY_MANAGER_FACTORY) EntityManagerFactory entityManagerFactory)
    {
        return new JpaTransactionManager(entityManagerFactory);
    }

    /**
     * #know-how:jpa-auditing
     *
     * @return
     */
    @Bean
    public AuditorAware<Long> auditorProvider()
    {
        return new SpringSecurityAuditorAware();
    }
}
```
- (1) Must match with the package name.
- (2), (3) Rename these in the second database configuration.
- (4) This name must be used on the persistence configuration in the application.yaml.
- (5) Remove the `@Primary` annotation in the second database configuration.
- (6) DynamicDatasource is used.

`application.yaml`:

```yaml
datasource:
  demodb:
    db-type: h2
    host: mem
    db-name: test
    username: sa
    password:
    ddl-auto: none
    options: INIT=CREATE SCHEMA IF NOT EXISTS dbo\;SET SCHEMA dbo
```

Or

```yaml
datasource:
  demodb:
    db-type: postgresql
    host: localhost
    db-name: testdb
    username: postgres
    encrypted-password: 1tvmTu8Ya8A=
    ddl-auto: none
```

The `ConnectionParam` class within the `spvitamin-spring-data` package hides all the database specific details. As an example, we do not have to know the syntax of the JDBC connection string, this will be constructed from of the specified parameters. Supported databases are:

- sqlserver
- oracle
- mysql
- h2
- postgresql

Another example is the usage of `socket-timeout` parameter. Most of the databases require this parameter to be given in milliseconds, but postgresql uses seconds. The `ConnectionParam` class knows this and converts milliseconds to other time units when needed. In our configuration we are using always milliseconds.  

For the complete list of configuration parameters please visit: [https://github.com/nagypet/spvitamin](https://github.com/nagypet/spvitamin)

Defaults are set in the `DatasourceProperties` class.

## Retryer

As you have seen, we used the `org.springframework.retry:spring-retry` dependency. We have overwritten the getConnection() method in the `DynamicDataSource` class. 

This is beneficial because if, at the moment when the Hikari connection pool attempts to establish a new database connection, the database is temporarily unavailable, no catastrophe occurs — the Spring Retryer will simply retry the operation. As a result, our connection to the database becomes much more robust.

```java
public class DynamicDataSource implements DataSource, Closeable
{
    @Override
    @Retryable(maxAttempts = 4, backoff = @Backoff(delay = 10_000, multiplier = 2.0, maxDelay = 60_000))
    public Connection getConnection() throws SQLException
    {
        ...
    }

    @Override
    @Retryable(maxAttempts = 4, backoff = @Backoff(delay = 10_000, multiplier = 2.0, maxDelay = 60_000))
    public Connection getConnection(String username, String password) throws SQLException
    {
        ...
    }
}
```

ConnectionTimeout controls the maximum number of milliseconds that a client (that's you) will wait for a connection from the pool. If this time is exceeded without a connection becoming available, a SQLException will be thrown. Lowest acceptable connection timeout is 250 ms. Default: 30000 (30 seconds)
    
Set to 5 seconds, since DynamicDataSource has a retry mechanism with 10 seconds delay multiplied by 2 in each attempt, this sums up to 90 seconds altogether.


## Liquibase

We maintain database evolution with Liquibase - after having used Flyway for many years. Liquibase has the great advantage, that this is completely database independent, therefor we can use the same definitions for h2 and for our production database at the same time.

Liquibase can be integrated into our application simply by applying the dependency.

The usage is very simple, since IDEA can generate the definitions out of the source code. We simply create our entity classes and then we generate the liquibase code. I recommend using the yaml format.

What is even better, IDEA can compare our model with the existing database structure and can generate code only for the change. 

![](docs/images/04_liquibase.jpg)

```yaml
databaseChangeLog:
  - includeAll:
      path: ./changes
      relativeToChangelogFile: true
```

![](docs/images/04_liquibase_idea.jpg)

![](docs/images/04_liquibase_idea_2.jpg)

![](docs/images/04_liquibase_idea_3.jpg)

## Auditing

Tag: `#know-how:jpa-auditing`

To automatically insert auditing data, such as who has created or updated a record and when, we can use the auditing feature of Spring.

```java
@Configuration
@EnableJpaAuditing(auditorAwareRef = "auditorProvider")
public class DemoDbConfig
{
    ...
    @Bean
    public AuditorAware<Long> auditorProvider()
    {
        return new SpringSecurityAuditorAware();
    }
}
```

This bean will return the userId of the logged-in user whenever the `@CreatedBy` or `@LastModifiedBy` annotation is used.

```java
class SpringSecurityAuditorAware implements AuditorAware<Long> {

    @Override
    public Optional<Long> getCurrentAuditor() {
        return Optional.of(SpringContext.getBean(AuthorizationService.class).getAuthenticatedUser().getUserId());
    }
}
```

Use this in the Entity class.
```java
@Entity
@EntityListeners(AuditingEntityListener.class)
public class UserEntity
{
    ...
    @CreatedBy
    @Column(name = "createdbyid", nullable = false, updatable = false)
    private Long createdById;

    // Use Instant to store UTC in the database
    @Column(name = "createdat", nullable = false, updatable = false)
    @CreatedDate
    private Instant createdAt;

    @LastModifiedBy
    @Column(name = "updatedbyid", nullable = false, updatable = true)
    private Long updatedById;

    // Use Instant to store UTC in the database
    @Column(name = "updatedat", nullable = false, updatable = true)
    @LastModifiedDate
    private Instant updatedAt;
}
```

## Optimistic locking

When maintaining master data, we often use this pattern:
- (1) Getting a list of records
- (2) The user picks one and makes some changes
- (3) The user saves changes in the database

Now between getting the list (1) and making the changes in the database (3), a considerable amount of time may elapse. This means there is a good chance that another user makes another change on the very same record. If we think, such a collision is rather unlikely, we are optimistic, that is why **optimistic locking will be used**. (In the other case, if we would think the probability of a collision is rather high, we would use pessimistic locking). 

How the optimistic locking is handled is very simple. We use an additional database field to track versions of the database records.

```java
@Version
@Column(name = "recversion")
private Long recVersion;
```

When we query the user details, we will get back the current version of the record. Whenever an update occurs, Spring increases this field for us. 

```yaml
{
    "userId": 2,
    "displayName": "John Doe",
    ...
    "recVersion": 4
}
```
When we call the update method, we will give the recVersion back. Has anyone else made an update, the recVersion would be already higher, so Spring knows that the current update operation is based on out-of-date data, and throws an `ObjectOptimisticLockingFailureException`.

```
2025-02-16 10:33:01.099 [67b1b0cc01c2aab04ce6faf828ab79bc] ERROR --- [nio-8410-exec-3] DefaultRestExceptionLoggerImpl  56 : path: 'uri=/api/users/2', ex: org.springframework.orm.ObjectOptimisticLockingFailureException: Row was updated or deleted by another transaction (or unsaved-value mapping was incorrect) : [hu.perit.template.authservice.db.demodb.table.UserEntity#2]
    => 1: org.springframework.orm.jpa.vendor.HibernateJpaDialect.convertHibernateAccessException(HibernateJpaDialect.java:325)
    => 14: hu.perit.template.authservice.services.impl.entity.UserEntityServiceImpl.save(UserEntityServiceImpl.java:35)
    => 21: hu.perit.template.authservice.services.impl.entity.UserEntityServiceImpl$$SpringCGLIB$$0.save(<generated>:-1)
    => 22: hu.perit.template.authservice.services.impl.user.UserServiceImpl.update(UserServiceImpl.java:217)
    => 23: hu.perit.template.authservice.rest.controller.TemplateAuthServiceController.updateUser(TemplateAuthServiceController.java:84)
    caused by: org.hibernate.StaleObjectStateException: Row was updated or deleted by another transaction (or unsaved-value mapping was incorrect) : [hu.perit.template.authservice.db.demodb.table.UserEntity#2]
    => 1: org.hibernate.event.internal.DefaultMergeEventListener.targetEntity(DefaultMergeEventListener.java:454) 
```

## Pessimistic locking

There are other cases when we cannot afford to be optimistic, because we simply do not want the database throws exceptions instead of just persisting the data.

An example: let's suppose we want to process records in a large table by more pods running parallel. The records would have a status field, which can be NEW, IN_PROGRESS and DONE. The first process selects 200 records from the table and changes the states to IN_PROGRESS. Selecting the records and updating the status must be done in one database transaction so that other processes may not access the records which have been selected by other processes.

If we had only one running pod, marking the method with `@Transactional` would solve the problem. But if we have more pods running, this would not help, we need a database level locking. In such cases we can use the following in the repository:

```java
public interface MediaRepo extends JpaRepository<MediaEntity, Long>
{
    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @QueryHints({@QueryHint(name = "jakarta.persistence.lock.timeout", value = "3000")})
    @Query("select e from MediaEntity e where e.mediaId = :mediaId")
    Optional<MediaEntity> findByIdWithWriteLock(@Param(value = "mediaId") Long mediaId);
}
```
That means we try to acquire write locks on the selected records for the duration of the transaction with a timeout of 3 seconds. After this select has run, we can update the record, and commit the transaction. 

## No locking

Especially when counting records in a table, very often we do not need the exact number, an approximate record count is enough. In that case we can instruct the underlaying database engine, not to lock the whole table for the duration of counting the records. With that the whole processing can be faster.

```java
public interface UserRepo extends JpaRepository<UserEntity, Long> {
    @Lock(LockModeType.NONE)
    long count();
}
```

## Best practices

### Entity services

It's a good practice to create entity services which only make the very basic CRUD operations.

```java
public interface UserEntityService
{
    List<UserEntity> findAll();
    Optional<UserEntity> findById(Long userId);
    UserEntity save(UserEntity userEntity);
    void deleteById(Long userId);
    Optional<UserEntity> findByUserName(String userName);
    int updateLastLoginTime(Long userId);
}
```

```java
@Service
@RequiredArgsConstructor
public class UserEntityServiceImpl implements UserEntityService
{
    private final UserRepo repo;

    @Override
    public List<UserEntity> findAll()
    {
        return this.repo.findAll();
    }

    @Override
    public Optional<UserEntity> findById(Long userId)
    {
        return this.repo.findById(userId);
    }

    @Override
    public UserEntity save(UserEntity userEntity)
    {
        return this.repo.save(userEntity);
    }

    @Override
    public void deleteById(Long userId)
    {
        this.repo.deleteById(userId);
    }

    @Override
    public Optional<UserEntity> findByUserName(String userName)
    {
        return this.repo.findByUserName(userName);
    }

    @Override
    @Transactional
    public int updateLastLoginTime(Long userId)
    {
        return this.repo.updateLastLoginTime(userId, OffsetDateTime.now());
    }
}
```
The repository is encapsulated in this service. This is the best place of putting the `@Transactional` annotation on methods which update or delete records. 

### Use updaters instead of select, update and save

In the previous example we have seen the method `updateLastLoginTime()`. 
Of course, it could have been done like this.

```java
    @Transactional
    public int updateLastLoginTime(Long userId)
    {
        UserEntity userEntity = this.repo.findById(userId).orElse(null);
        if (userEntity != null)
        {
            userEntity.setLastLoginTime(OffsetDateTime.now());
            this.repo.save(userEntity);
            return 1;
        }
        return 0;
    }
```

This approach only works with one single running pod. As soon we have more pods, the `@Transactional` annotation does not save us from making the data inconsistent.

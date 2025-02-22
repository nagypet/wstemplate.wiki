**Dependencies**: `spvitamin-spring-general`.

Sometimes  configurations depend on the host where the application is running. The `SpvitaminApplication` can load additional profiles depending on the host.

First use the `SpvitaminApplication` instead of `SpringApplication`.

```java
@SpringBootApplication
@ComponentScan(basePackages = {"hu.perit.spvitamin", "hu.perit.template.authservice"})
public class AuthServiceApplication
{
    public static void main(String[] args)
    {
        SpvitaminApplication.run(AuthServiceApplication.class, args);
    }
}
```

The `SpvitaminApplication` supplements the `spring.profiles.active` environment variable, allowing additional profiles to be loaded based on the following algorithm.

If the `spring.profiles.active` variable has a value, the `spvitamin-defaults` and `<hostname>` profiles are added to it.

**Example**:

Assume the hostname is `my-ubuntu`. If `spring.profiles.active=local`, then the following profiles will be activated:

`local`, `spvitamin-defaults`, `my-ubuntu`

If the `spring.profiles.active` variable is not defined, the application checks whether the following files exist:

- `my-ubuntu.profiles`
- `config/my-ubuntu.profiles`

If these files do not exist, it checks for:

- `default.profiles`
- `config/default.profiles`

If any .profiles file is found, the profiles listed in it (comma-separated) will be activated.

**Example**:

Assume the hostname is `my-ubuntu`, and the content of `my-ubuntu.profiles` is: `db-h2, testusers`.

In this case, the following profiles will be activated:

`db-h2`, `testusers`, `spvitamin-defaults`, `my-ubuntu`

## System properties

In files with the .sysprofiles extension, we can define key-value pairs that are equivalent to specifying them with the -D option when starting the JVM. For example:

`application.sysproperties`:
```
user.country=US
user.language=en
file.encoding=utf-8
```
This is equivalent to starting the JVM as follows: 
```
java -Duser.country=HU -Duser.language=en -Dfile.encoding=utf-8 -jar myapp.jar
```
The following files will be searched:
- `application.sysproperties`
- `config/application.sysproperties`
- each activated profile.sysproperties
- each activated profile.sysproperties in the config folder
- `default.sysproperties`
- `config/default.sysproperties`


This was necessary when a client required the following settings for Kafka authentication, but only in the DEV environment, while a different configuration was needed in PROD.
```
java -Djava.security.auth.login.config=config/dev/kafka_client_jaas.conf -Djava.security.krb5.conf=config/dev/krb5.conf -jar myapp.jar
```

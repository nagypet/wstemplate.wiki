Sometimes  configurations depend on the host where the application is running. The `SpvitaminApplication` can load additional profiles depending on the host.

Dependencies: `spvitamin-spring-general`.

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

To be continued...

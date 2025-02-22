**Dependencies**: `spvitamin-spring-general`.

Contents:
<!-- TOC -->
  * [Custom entries](#custom-entries)
  * [Configuring access rights](#configuring-access-rights)
<!-- TOC -->

To easily determine whether a service is running and, if so, which version it is using, the spvitamin package includes an admin GUI. This interface is typically accessible at the service's domain address, but the access path can be configured as needed.

![](docs/images/06_admin_gui.jpg)

You only need to get the `spvitamin-spring-admin` dependency.

Configuration:

```yaml
admin:
  keystore-admin-enabled: true
  copyright: perit.hu (c) 2025
  default-site-url: /app/browser
  default-site-root-filename: index.html
  admin-gui-url: /admin-gui
```

## Custom entries

In the sample above the `(4) GUI` entry is an application specific link. This can be implemented as follows.

```java
@Component
@RequiredArgsConstructor
class SpecialServerParameters
{
    public static final String LINKS = "1-Links";

    private final AdminProperties adminProperties;
    private final ServerProperties serverProperties;

    @Bean(name = "SpecialServerParameters")
    public ServerParameterList getParameterList()
    {
        ServerParameterList params = new ServerParameterListImpl();

        // add sepcial server parameters
        params.add(LINKS, new ServerParameter("(4) GUI", String.format("%s%s/%s", serverProperties.getServiceUrl(), adminProperties.getDefaultSiteUrl(), adminProperties.getDefaultSiteRootFileName()), true));

        return params;
    }
}
```

## Configuring access rights

`application.yml`
```yaml
security:
  swagger-access: "*"
  management-endpoints-access: "*"
  admin-gui-access: "*"
  admin-endpoints-access: "*"
```
Here we can either put "*", which means no restriction, or put a comma separated list of roles, like: ADMIN without the ROLE_ prefix.

These endpoints are always accessible without any restriction:
- `/actuator/health`
- `/actuator/prometheus`

**management-endpoints-access**: `/actuator/**`

**admin-endpoints-access**: `/api/spvitamin/admin/shutdown`, `/api/spvitamin/admin/settings`

These access rights apply to the last logged-in user, regardless of whether the login was performed through the admin GUI or another method. The `/api/spvitamin/authenticate` endpoint is designed to create a persistent session, so after logging in, the browser session remains authenticated. See also: [User accounts and roles](User-accounts-and-roles), `WebSecurityConfig`. 

The shutdown endpoint was extremely useful when I had to develop in a highly restricted client environment where multiple services had to be installed on Windows and run as Windows services, but we didn’t have permission to access the service manager. Every time I wanted to deploy a new version, I had to ask the local administrator to install it on the development machine. Naturally, this was very inconvenient, so I solved it by configuring the service manager to restart the service with a 1-minute delay. By calling the shutdown endpoint, the application would stop, allowing me to quickly replace the JAR file, and after 1 minute, it would restart smoothly.

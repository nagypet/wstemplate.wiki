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

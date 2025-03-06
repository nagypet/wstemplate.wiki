**Dependencies**: `spvitamin-spring-security`.

Contents:
<!-- TOC -->
  * [Local user accounts](#local-user-accounts)
  * [Role mapping](#role-mapping)
  * [Mapping permissions to roles](#mapping-permissions-to-roles)
  * [Configuring the LDAP](#configuring-the-ldap)
  * [WebSecurityConfig](#websecurityconfig)
  * [NullSecurityProvider](#nullsecurityprovider)
<!-- TOC -->


In our applications, we manage permissions based on user account roles. The `spvitamin` library provides a flexible implementation that allows us to handle this comprehensively.

The approach consists of the following steps:

- **Defining accounts**, which can be local users, Active Directory (AD) users, or AD groups.
- **Mapping accounts to roles**, specifying which roles are assigned to each account.
- **Defining role-based permissions**, allowing us to control access at the endpoint level.

Let’s see how this works in practice.

## Local user accounts

Tag: `#know-how:local-user-accounts`

For administrative purposes, it is often a simple solution to define an admin-role user as a local user. This ensures that, regardless of external dependencies, we will always be able to log into the application with this user.

As a first step, import the `spvitamin-spring-security` package. 

Local users can be defined in the application.yml file.

```yaml
localuser:
  admin.encrypted-password: 7ue7FljA4dA=
  user.password: user
```

With the above settings we have created 2 local accounts with names `admin` and `user`.

## Role mapping

Tag: `#know-how:role-mapping`

```yaml
roles:
  ROLE_ADMIN:
    groups: my-application-admin-group
    includes: ROLE_USER
    users: admin

  ROLE_USER:
    users: user
```

With the above definition we have defined two roles: `ROLE_ADMIN` and `ROLE_USER`. The `ROLE_ADMIN` is assigned to the `admin` user, to the AD group `my-application-admin-group`, and we have defined that the `ROLE_ADMIN` includes the `ROLE_USER`, which means the `ROLE_ADMIN` is a superset of the `ROLE_USER`.

Whenever a user is authenticated from AD or from an OAuth2 provider, and the user is not member of any group, the `ROLE_EMPTY` will be assigned to this user.

## Mapping permissions to roles

Tag: `#know-how:mapping-permissions-to-roles`

```yaml
rolemap:
  ROLE_USER:
    - USER_GET_ALL_USERS
    - USER_GET_USER
    - USER_CREATE_USER

  ROLE_ADMIN:
    - USER_UPDATE_USER
    - USER_DELETE_USER
    - USER_ADD_ROLE
    - USER_DELETE_ROLE
```

With the above definitions we have completely configured our security implementation.

## Configuring the LDAP

Tag: `#know-how:ldap`

Put this block into your application.yml

```yaml
ldaps:
  ad1:
    enabled: true
    url: ldap://192.168.128.150:10389
    root-dn: OU=Users,DC=perit,DC=hu
    #ldaps.ad1.filter=(&(objectClass=user)(userPrincipalName={0}))
    filter: (sAMAccountName={0})
    #if this is set to true the domain will be put as postfix to the username when searching the AD. For userPrincipalName
    #it should be true, for sAMAccountName false.
    userprincipal-with-domain: false
    domain: perit.hu
    connect-timeout-ms: 2000
    bind-user-pattern: uid={0},ou=Users,dc=perit,dc=hu
```

## WebSecurityConfig

In the `WebSecurityConfig` class, local users must be enabled using the `@EnableLocalUserAuthProvider` annotation.

Method level security can be enabled with the `@EnableMethodSecurity(securedEnabled = true)` annotation. 

```java
import hu.perit.spvitamin.spring.rest.api.AuthApi;
import hu.perit.spvitamin.spring.security.auth.SimpleHttpSecurityBuilder;
import hu.perit.spvitamin.spring.security.authprovider.localuserprovider.EnableLocalUserAuthProvider;
import hu.perit.spvitamin.spring.security.ldap.LdapAuthenticationProviderConfigurer;
import hu.perit.template.authservice.rest.api.TemplateAuthServiceControllerApi;
import lombok.RequiredArgsConstructor;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.core.annotation.Order;
import org.springframework.security.config.annotation.method.configuration.EnableMethodSecurity;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;

@Configuration
@RequiredArgsConstructor
@EnableWebSecurity
@EnableLocalUserAuthProvider
@EnableMethodSecurity(securedEnabled = true)
public class WebSecurityConfig
{
    private final LdapAuthenticationProviderConfigurer ldapAuthenticationProviderConfigurer;
    
    @Bean
    @Order(1)
    public SecurityFilterChain configureAuthenticateEndpoint(HttpSecurity http) throws Exception
    {
        SimpleHttpSecurityBuilder.newInstance(http)
                .scope(AuthApi.BASE_URL_AUTHENTICATE + "/**")
                .authorizeRequests(r -> r.anyRequest().authenticated())
                .basicAuth()
                .jwtAuth()
                .createSession();

        this.ldapAuthenticationProviderConfigurer.configure(http);

        return http.build();
    }


    @Bean
    @Order(2)
    public SecurityFilterChain configureTokenSecuredEndpoints(HttpSecurity http) throws Exception
    {
        SimpleHttpSecurityBuilder.newInstance(http)
                .scope(TemplateAuthServiceControllerApi.BASE_URL_USERS + "/**", "/h2/**")
                // we do not use secure sessions here: each endpoint has to be authenticated again and again
                .ignorePersistedSecurity()
                .h2()
                .authorizeRequests(r -> r.anyRequest().authenticated())
                .jwtAuth();

        return http.build();
    }
}
```

In the RestController annotate your methods with the permissions defined in the application.yml.
```java
public interface TemplateAuthServiceControllerApi extends TemplateAuthServiceApi
{
    String BASE_URL_USERS = "/api/users";

    @GetMapping(BASE_URL_USERS)
    @Secured("USER_GET_ALL_USERS")
    @Override
    List<UserDTOFiltered> getAllUsers();
    // ...
}
```

## NullSecurityProvider

Tag: `#know-how:disable-ssl-certificate-validation`

In a development environment we generally do not use real certificates. That is why SSL connections can not be established. We receive an exception like this: 

```
PKIX path building failed: sun.security.provider.certpath.SunCertPathBuilderException: unable to find valid certification path to requested target
```

To overcome this problem, we can completely disable the verification of the trust material.

```yaml
server:
  ssl:
    ignore-certificate-validation: true
```

**Of course this should not be used in production environments!**

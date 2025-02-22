**Dependencies**: `spvitamin-spring-security`, `spvitamin-spring-security-ldap`.  

To ensure authentication functions properly, our application must implement the `AuthApi` interface. The `JwtTokenProvider` class generates a token in the form of an `AuthorizationToken` object.

This sample shows how to create a token by the application itself. Of course here any kind of authentication provider could be used. 

```java
@RestController
@RequiredArgsConstructor
public class AuthController implements AuthApi {

    private final JwtTokenProvider tokenProvider;
    private final AuthorizationService authorizationService;


    @Override
    @LoggedRestMethod(eventId = 1, subsystem = Constants.SUBSYSTEM_NAME)
    public AuthorizationToken authenticateUsingGET(String traceId) {
        AuthenticatedUser authenticatedUser = this.authorizationService.getAuthenticatedUser();

        return tokenProvider.generateToken(authenticatedUser.getUsername(),
                new TokenClaims(authenticatedUser.getUserId(), authenticatedUser.getAuthorities(), authenticatedUser.getLdapUrl()));
    }
}
```

The token is signed using the private key stored in keystore.jks.

For the JwtTokenProvider to work correctly, the following configuration is required:

```yaml
jwt:
  private-key-alias: templatekey
  private-key-encryptedPassword: jdP5CKDIu5v2VUafF33pPQ==
  public-key-alias: templatekey
  expiration-in-minutes: 60
```

After this we can use the /authenticate endpoint.

![](docs/images/05_auth_api.jpg)

The received token must be used in all subsequent request for authentication.

The token contains the following information:
```json
{
  "sub": "admin",
  "iat": 1740121139,
  "exp": 1740124739,
  "uid": 1,
  "rls": [
    "USER_ADD_ROLE",
    "USER_CREATE_USER",
    "USER_DELETE_ROLE",
    "ROLE_USER",
    "ROLE_ADMIN",
    "USER_UPDATE_USER",
    "USER_GET_ALL_USERS",
    "USER_GET_USER",
    "USER_DELETE_USER",
    "ROLE_EMPTY"
  ],
  "ldap": "Not an AD user"
}
```

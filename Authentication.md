**Dependencies**: `spvitamin-spring-security`, `spvitamin-spring-security-ldap`, `spvitamin-spring-security-oauth2`.

Contents:
<!-- TOC -->
  * [Overview](#overview)
    * [Required components for operation](#required-components-for-operation)
    * [How it works](#how-it-works)
  * [Frontend](#frontend)
    * [LoginComponent](#logincomponent)
    * [AuthService](#authservice)
    * [app-config.ts](#app-configts)
  * [Backend](#backend)
    * [Username/password authentication](#usernamepassword-authentication)
    * [OAuth2 authentication](#oauth2-authentication)
    * [WebSecurityConfig](#websecurityconfig)
  * [Setting up the providers](#setting-up-the-providers)
    * [Proxy conf for Angular](#proxy-conf-for-angular)
<!-- TOC -->

## Overview

`spvitamin` introduces an **additional abstraction layer on top of Spring Boot to completely decouple frontend-backend
interaction** from different authentication methods during the authentication process.

It supports **username/password-based authentication**, either with a local user or an LDAP user, as well as **OAuth2**
providers, including:

- **Microsoft Entra**
- **Google**
- **Facebook**
- **Keycloak**

Additional providers can be easily integrated.

### Required components for operation

- The **authentication-repository** endpoint: `/api/spvitamin/authentication-repository`
    - Returns the available authentication methods.
- **Authenticate endpoint**: `/api/spvitamin/authenticate`
    - This endpoint generates an `AuthorizationToken` object, which is **independent of the underlying authentication mechanism**. Please see `hu.perit.spvitamin.spring.security.auth.AuthorizationService#getAuthenticatedUser` for how the different principals will be converted to `AuthorizationToken`.
    - It can be invoked in the following ways:
        - **Without authentication**: To check whether the session is authenticated using any method.
        - **With Basic authentication**: It attempts to authenticate the user against the local user database or LDAP.
        - **With a Bearer token**: It extends the validity of the token.
    - It can be configured if the token should really be returned to the caller, or it should be provided only as a cookie. If the call comes from a backend service, the token is returned always. 
- **OAuth2 endpoint**: `/api/spvitamin/oauth2/authorization?provider=microsoft`
    - This acts as a proxy, forwarding the frontend's request to initiate the authentication flow.

### How it works
- Frontend calls the `/api/spvitamin/authentication-repository` endpoint to get the list of configured authentication methods.
- If the user chooses Username/Password, then the frontend displays the fields for entering the data and calls the
  `/api/spvitamin/authenticate` endpoint with basic authentication. This returns immediately an `AuthorizationToken` if the credentials were correct.
- In all the other cases the frontend calls the `/api/spvitamin/oauth2/authorization?provider=microsoft` endpoint with the
  chosen provider.
- The backend initiates the authentication flow.
- The provider calls the `/login` endpoint in the backend and authenticates the session.
- The backend redirects back to the site, which was provided as `referer` in the `/api/spvitamin/oauth2/authorization?provider=microsoft` request.
- The frontend calls the `/api/spvitamin/authenticate` endpoint in the AppComponent to check if the session is authenticated and if so to get the token.

As we can see, the authentication flow is **initiated by the backend** not by the frontend. This has many advantages:
- None of the authentication parameter must be exposed to the frontend, everything is kept securely in the backend.
- The frontend doesn't have to know anything about the underlying authentication mechanism. 
- There is only one common oauth2 authorization endpoint in the backend. One can allow more than one frontend - which might be served on different URLs - to use this kind of authentication. Otherwise, one would have to register each and every Redirect URIs with the provider, if the provider allows more. 

## Frontend

The `/api/spvitamin/authentication-repository` endpoint is configured by the `spvitamin-spring-security` package. It can be called without authentication and returnes a Json structure as follows:

```json
{
  "authenticationTypes": [
    {
      "type": "oauth2",
      "label": "Facebook",
      "provider": "facebook"
    },
    {
      "type": "oauth2",
      "label": "Google",
      "provider": "google"
    },
    {
      "type": "oauth2",
      "label": "Microsoft Entra",
      "provider": "microsoft"
    },
    {
      "type": "basic",
      "label": "Username/Password",
      "provider": null
    }
  ]
}
```

The frontend may use this information to display the list of available authentication methods.

![](docs/images/09_auth_methods.jpg)

If the user chooses Username/Password, then the frontend displays the fields for entering the data and calls the
`/api/spvitamin/authenticate` endpoint with basic authentication.

![](docs/images/09_username_password.jpg)

In all the other cases the frontend calls the `/api/spvitamin/oauth2/authorization?provider=microsoft` endpoint with the
chosen provider.

### LoginComponent

```html

<ngface-form [formdata]="formData" (keyup)="onKeyPress($event)">
    @if (!selectedAuthenticationType) {
    @for (type of this.authenticationTypes; track type) {
    <button class="ngface-button" mat-raised-button color="primary" (click)="onAuthenticationSelect(type)">{{ type.label
        }}
    </button>
    }
    <div responsiveClass="ngface-dialog-actions">
        <ngface-button [formdata]="formData" widgetid="button-cancel" (click)="onCancel()"/>
    </div>
    } @else if (selectedAuthenticationType.type === 'basic') {
    <!-- Basic auth -->
    <ngface-text-input [formdata]="formData" [focused]=true widgetid="username"/>
    <ngface-text-input [formdata]="formData" widgetid="password"/>
    <div responsiveClass="logon-error">{{ errorText }}</div>
    <div responsiveClass="ngface-dialog-actions">
        <ngface-button [formdata]="formData" widgetid="button-login" (click)="onLogin()"/>
        <ngface-button [formdata]="formData" widgetid="button-cancel" (click)="onCancel()"/>
    </div>
    } @else {
    <p>Signing you in...</p>
    <div responsiveClass="ngface-dialog-actions">
        <ngface-button [formdata]="formData" widgetid="button-cancel" (click)="onCancel()"/>
    </div>
    }
</ngface-form>
```

Calling the `/api/spvitamin/authenticate` endpoint with Basic Authentication.

```typescript
onLogin()
{
	this.formGroup.markAllAsTouched();
	if (!this.formGroup.valid)
	{
		console.warn('Data is invalid!');
	}
	else
	{
		const submitData = this.getSubmitData();
		const userName = (submitData['username'] as Ngface.TextInput.Data).value!;
		const password = (submitData['password'] as Ngface.TextInput.Data).value!;

		this.authenticationRepositoryService.authService?.login(userName, password).subscribe({
			next: token =>
			{
				this.router.navigateByUrl(this.returnUrl);
			},
			error: err =>
			{
				this.errorText = 'Invalid username or password!';
			}
		});
	}
}
```

Please note that the `/api/spvitamin/oauth2/authorization` endpoint is not called with the **HttpClient** because the
OAuth2 authentication flow requires a **full-page redirect** to the provider's authorization endpoint, which cannot be
handled via an AJAX request.

```typescript
onAuthenticationSelect(type: AuthenticationType)
{
	console.log(`Selected authentication type: ${type.label}`);
	this.selectedAuthenticationType = type;

	if (type.type === 'oauth2')
	{
		window.location.href = `${environment.baseURL}/api/spvitamin/oauth2/authorization?provider=${type.provider}`;
	}
}
```

### AuthService
```typescript
export interface AuthConfig
{
	baseUrl: string;
	autoRenew: boolean;
}


export function configureAuthService(authService: AuthService, config: AuthConfig)
{
	authService.configure(config);
	return firstValueFrom(
		authService.getProfile().pipe(catchError(() => of(null)))
	);
}


@Injectable({
	providedIn: 'root'
})
export class AuthService extends ConfigurableService<AuthConfig> implements AbstractAuthService
{
	protected token$ = new BehaviorSubject<SpvitaminSecurity.AuthorizationToken | null>(null);
	private refreshing = false;
	private refreshQueue$ = new Subject<void>();
	private refreshTimerSub: any;

	private _displayName$ = this.token$.pipe(map(t => t?.preferred_username ?? t?.sub ?? 'Anonymous'));
	public get displayName$(): Observable<string | undefined>
	{
		return this._displayName$;
	}


	get accessToken(): string | null
	{
		const t = this.token$.value;
		return t && Date.now() < new Date(t.exp).getTime() ? t.jwt : null;
	}


	get isLoggedIn(): boolean
	{
		return this.accessToken !== null;
	}


	constructor(private httpClient: HttpClient)
	{
		super();
	}


	/**
	 * This checks if the session is already authenticated
	 */
	getProfile(): Observable<SpvitaminSecurity.AuthorizationToken>
	{
		console.log('getProfile()');
		return new Observable<SpvitaminSecurity.AuthorizationToken>(observer =>
		{
			this.httpClient.get<SpvitaminSecurity.AuthorizationToken>(`${this.config.baseUrl}/api/spvitamin/authenticate`).subscribe({
				next: token =>
				{
					// OK
					console.log(`getProfile successful for ${token.sub}`);
					this.loginSuccess(token);
					observer.next(token);
				}, error: err =>
				{
					// error
					console.log('getProfile failed', err);
					this.token$.next(null);
					observer.error(err);
				}
			});
		});
	}


	/**
	 * Calling auth with basic header to retrieve token
	 * @param username
	 * @param password
	 * @param withInfo
	 */
	login(username: string, password: string): Observable<void>
	{
		let headers = new HttpHeaders().append(
			'Authorization',
			'Basic ' + btoa(unescape(encodeURIComponent(`${username}:${password}`)))
		);

		return this.logout().pipe(
			switchMap(() => this.httpClient.get<SpvitaminSecurity.AuthorizationToken>(
				`${this.config.baseUrl}/api/spvitamin/authenticate`,
				{
					headers,
					withCredentials: true
				})),
			tap(token => this.loginSuccess(token)),
			map(() => void 0),
			catchError(error =>
			{
				// ha a login hibás, attól még a logout már megtörtént
				return throwError(() => error);
			}),
		);
	}


	/**
	 * logout
	 */
	logout(withWarning?: boolean): Observable<void>
	{
		console.log('logout');

		return this.httpClient.post<void>(`${this.config.baseUrl}/api/spvitamin/logout`, {}).pipe(
			tap(() =>
			{
				console.log('logout successful');
			}),
			catchError(() => of(void 0)),
			finalize(() =>
			{
				this.cleanUpSessionStorage();
			})
		);
	}


	private cleanUpSessionStorage(): void
	{
		console.log('cleanUpSessionStorage()');
		this.clearRefreshTimer();
		this.token$.next(null);
	}


	/**
	 * Handle authorization errors from error interceptor
	 * @param error
	 */
	handleAuthError(error: HttpErrorResponse): void
	{
		this.logout().subscribe();
	}


	refreshToken(): Observable<void>
	{
		const token = this.token$.value;
		if (!token)
		{
			return of(void 0) as Observable<void>;
		}

		if (this.refreshing)
		{
			return this.refreshQueue$.pipe(first(), map(() => void 0));
		}

		const headers = new HttpHeaders().append('Authorization', 'Bearer ' + token.jwt);
		return this.httpClient.get<SpvitaminSecurity.AuthorizationToken>(
			`${this.config.baseUrl}/api/spvitamin/authenticate`,
			{headers}
		).pipe(
			tap(response =>
			{
				this.loginSuccess(response);
			}),
			finalize(() =>
			{
				this.refreshing = false;
				this.refreshQueue$.next();
			}),
			map(() => void 0),
			catchError(err =>
				{
					return this.logout().pipe(
						// ha a logout is hibázik, azt lenyeljük
						catchError(() => of(void 0)),
						// majd az eredeti hibát továbbdobjuk a hívónak
						mergeMap(() => throwError(() => err))
					);
				}
			)
		);
	}


	protected loginSuccess(token: SpvitaminSecurity.AuthorizationToken): void
	{
		console.log(`loginSuccess for ${token.sub}`);

		if (token)
		{
			const tokenValidSeconds = this.getTokenValidSeconds(token);
			console.log(`token expires in: ${tokenValidSeconds} seconds`);
		}
		this.token$.next(token);
		this.scheduleRefresh(token);
	}


	public getTokenValidSeconds(token: SpvitaminSecurity.AuthorizationToken): number
	{
		if (!token)
		{
			return 0;
		}

		return Math.round((new Date(token.exp).getTime() - new Date().getTime()) / 1000);
	}


	private scheduleRefresh(token: SpvitaminSecurity.AuthorizationToken): void
	{
		if (!this.config.autoRenew)
		{
			return;
		}
		this.clearRefreshTimer();
		var validSeconds = this.getTokenValidSeconds(token);
		const delayMs = Math.max(0, validSeconds * 1000 - 30000); // 30 mp ráhagyás
		this.refreshTimerSub = timer(delayMs).pipe(
			switchMap(() => this.refreshToken())
		).subscribe({
			error: () => this.logout()
		});
	}


	private clearRefreshTimer(): void
	{
		if (this.refreshTimerSub)
		{
			this.refreshTimerSub.unsubscribe?.();
			this.refreshTimerSub = null;
		}
	}


	ignoreInTokenInterceptor(url: string): boolean
	{
		const authMarkers = ['/authenticate', '/logout'];
		return authMarkers.some(m => url.includes(m));
	}
}
```

### app-config.ts
Checking if the session is authenticated in the `AppComponent`.
```typescript
export function initSecurity(repositoryService: AuthenticationRepositoryService, authService: AuthService, oAuthService: OAuthService)
{
	return () => configureSecurity(
		repositoryService,
		authService,
		{
			baseUrl: environment.baseURL,
			autoRenew: true,
		},
		oAuthService,
		{
			baseUrl: environment.baseURL,
			clientId: 'e789a21e-1eeb-4081-9a54-6405b5b9dda1',
			clientSecret: '921a0a93-a98a-4111-bb67-09b05c448d3d',
			scope: 'openid profile offline_access',
		});
}

export const appConfig: ApplicationConfig = {
	providers: [
		{provide: APP_INITIALIZER, useFactory: initSecurity, deps: [AuthenticationRepositoryService, AuthService, OAuthService], multi: true}
	]
};
```

## Backend

### Username/password authentication

To ensure authentication functions properly, our application must implement the `AuthApi` interface. The
`JwtTokenProvider` class generates a token in the form of an `AuthorizationToken` object.

This sample shows how to create a token by the application itself. Of course here any kind of authentication provider
could be used.

```java
@RestController
@RequiredArgsConstructor
public class AuthController implements AuthApi
{
    private final JwtTokenProvider tokenProvider;
    private final AuthorizationService authorizationService;


    @Override
    @LoggedRestMethod(eventId = 1, subsystem = Constants.SUBSYSTEM_NAME)
    public ResponseEntity<AuthorizationToken> authenticateUsingGET(String traceId)
    {
        return tokenProvider.generateToken(this.authorizationService.getAuthenticatedUser());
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
  expiration: 5m
  refresh-expiration: 5d
```

After this we can use the /authenticate endpoint.

![](docs/images/05_auth_api.jpg)

The received token must be used in all subsequent request for authentication.

The token contains the following information:

```json
{
  "sub": "admin",
  "iat": 1742897897,
  "exp": 1742901497,
  "uid": 202,
  "rls": [
    [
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
    ]
  ]
}
```

### OAuth2 authentication

We will need the following dependencies: `spvitamin-spring-security-oauth2`,
`org.springframework.boot:spring-boot-starter-oauth2-client`

After this configure the providers in your `application.yml`.

```yaml
security:
  oauth2:
    providers:
      microsoft:
        display-name: Microsoft Entra
        #issuer-uri: https://login.microsoftonline.com/aaef3ba4-e05f-4282-a763-ad4698e5e531/v2.0
        client-id: 48de203b-3973-4e90-875c-d78b27beb2e2
        client-secret: <secret>
        scopes:
          - openid
          - profile
          - email
      google:
        display-name: Google
        issuer-uri: https://accounts.google.com
        client-id: 370433189497-92a3d8tmj779ql49k4amsmde1gd49fg7.apps.googleusercontent.com
        client-secret: <secret>
        scopes:
          - openid
          - profile
          - email
      facebook:
        display-name: Facebook
        client-id: 950011440533819
        client-secret: <secret>
        scopes:
          - public_profile
          - email
```

The RedirectUri has this default value: `{baseUrl}/login/oauth2/code/{registrationId}`. If the server is running behind a reverse proxy this might have to be changed like this:

```yaml
security:
  oauth2:
    providers:
      microsoft:
        display-name: Microsoft Entra
        redirect-uri: https://demo.microdms.com/login/oauth2/code/{registrationId}
        client-id: ...
        client-secret: ...
```

This is because in a K8s or Openshift cluster the server is running on HTTP using port 80. The standard Spring-Boot implementation replaces in such cases the {baseUrl} variable with http://demo.microdms.com. But for the outer word the service is accessible by https, that is why we have to overwrite the default.

Some provider supports the `.well-known` endpoints which returns the URLs for processing the authentication flow.

`https://login.microsoftonline.com/aaef3ba4-e05f-4282-a763-ad4698e5e531/v2.0/.well-known/openid-configuration
`

```json
{
  "token_endpoint": "https://login.microsoftonline.com/aaef3ba4-e05f-4282-a763-ad4698e5e531/oauth2/v2.0/token",
  "token_endpoint_auth_methods_supported": [
    "client_secret_post",
    "private_key_jwt",
    "client_secret_basic"
  ],
  "jwks_uri": "https://login.microsoftonline.com/aaef3ba4-e05f-4282-a763-ad4698e5e531/discovery/v2.0/keys",
  "response_modes_supported": [
    "query",
    "fragment",
    "form_post"
  ],
  "subject_types_supported": [
    "pairwise"
  ],
  "id_token_signing_alg_values_supported": [
    "RS256"
  ],
  "response_types_supported": [
    "code",
    "id_token",
    "code id_token",
    "id_token token"
  ],
  "scopes_supported": [
    "openid",
    "profile",
    "email",
    "offline_access"
  ],
  "issuer": "https://login.microsoftonline.com/aaef3ba4-e05f-4282-a763-ad4698e5e531/v2.0",
  "request_uri_parameter_supported": false,
  "userinfo_endpoint": "https://graph.microsoft.com/oidc/userinfo",
  "authorization_endpoint": "https://login.microsoftonline.com/aaef3ba4-e05f-4282-a763-ad4698e5e531/oauth2/v2.0/authorize",
  "device_authorization_endpoint": "https://login.microsoftonline.com/aaef3ba4-e05f-4282-a763-ad4698e5e531/oauth2/v2.0/devicecode",
  "http_logout_supported": true,
  "frontchannel_logout_supported": true,
  "end_session_endpoint": "https://login.microsoftonline.com/aaef3ba4-e05f-4282-a763-ad4698e5e531/oauth2/v2.0/logout",
  "claims_supported": [
    "sub",
    "iss",
    "cloud_instance_name",
    "cloud_instance_host_name",
    "cloud_graph_host_name",
    "msgraph_host",
    "aud",
    "exp",
    "iat",
    "auth_time",
    "acr",
    "nonce",
    "preferred_username",
    "name",
    "tid",
    "ver",
    "at_hash",
    "c_hash",
    "email"
  ],
  "kerberos_endpoint": "https://login.microsoftonline.com/aaef3ba4-e05f-4282-a763-ad4698e5e531/kerberos",
  "tenant_region_scope": "EU",
  "cloud_instance_name": "microsoftonline.com",
  "cloud_graph_host_name": "graph.windows.net",
  "msgraph_host": "graph.microsoft.com",
  "rbac_url": "https://pas.windows.net"
}
```

If this is the case, we only need to specify the `issuer-uri` endpoint, everything else will be filled out by calling
the above endpoint.

If the provider doesn't support this endpoint, we have to manually configure the endpoints. This can be found in this
file:

`application-spvitamin-defaults.yml`

```yaml
security:
  oauth2:
    well-known-endpoints:
      microsoft:
        authorization-uri: https://login.microsoftonline.com/common/oauth2/v2.0/authorize
        token-uri: https://login.microsoftonline.com/common/oauth2/v2.0/token
        jwk-set-uri: https://login.microsoftonline.com/common/discovery/v2.0/keys
        user-info-uri: https://graph.microsoft.com/oidc/userinfo
        user-name-attribute-name: sub
      facebook:
        authorization-uri: https://www.facebook.com/v12.0/dialog/oauth
        token-uri: https://graph.facebook.com/v12.0/oauth/access_token
        user-info-uri: https://graph.facebook.com/me?fields=id,name,email,picture
        user-name-attribute-name: id
```

The classes `AuthenticatedUserFactoryForDefaultOAuth2User` and `AuthenticatedUserFactoryForOidcUser` transform instances
of `OidcUser` and `DefaultOAuth2User` into a standard `AuthenticatedUser` so that in further parts of the application we
do not have to take care at all, how the authentication was fulfilled.

### WebSecurityConfig

Extending the `WebSecurityConfig` to use with OAuth2.

```java
@Configuration
@EnableWebSecurity
public class WebSecurityConfig
{
    @Bean
    @Order(1)
    public SecurityFilterChain configureOAuth2Login(HttpSecurity http, CustomOAuth2SuccessHandler successHandler) throws Exception
    {
        SimpleHttpSecurityBuilder.newInstance(http)
                .scope(
                        "/login/**",
                        "/oauth2/authorization/*")
                .and()
                .oauth2Login(i -> i.successHandler(successHandler));

        return http.build();
    }


    @Bean
    @Order(2)
    public SecurityFilterChain configureAuthenticateEndpoint(HttpSecurity http) throws Exception
    {
        ...
    }


    @Bean
    @Order(3)
    public SecurityFilterChain configureTokenSecuredEndpoints(HttpSecurity http) throws Exception
    {
        ...
    }
}
```

## Setting up the providers

To enable authentication with Facebook, Google, and Microsoft, you need to create an application in each provider's
developer portal and retrieve an App ID (Client ID) and App Secret.

| Provider  | Developer Portal         | Required Credentials     |
|-----------|--------------------------|--------------------------|
| Facebook  | developers.facebook.com  | App ID, App Secret       |
| Google    | console.cloud.google.com | Client ID, Client Secret |
| Microsoft | entra.microsoft.com      | Client ID, Client Secret |

Each provider requires setting up a **redirect URI** that matches your backend’s authentication flow. After configuring, you can use these credentials in your OAuth2 setup.

On Microsoft we can setup more Redirect URIs, which is good for development purposes. We can even setup a Redirect URI for use when serving the application by ng on the port 4200.

Microsoft
![](docs/images/08_oauth2_microsoft.jpg)
Google
![](docs/images/08_oauth2_google.png)
Facebook
![](docs/images/08_oauth2_facebook.png)

### Proxy conf for Angular

```typescript
const PROXY_CONFIG = [
  {
    context: [
      "/backend"
    ],
    target: "http://192.168.128.150:8410",
    secure: false,
    pathRewrite: {"^/backend": ""}
  },
  {
    context: [
      "/oauth2", "/login"
    ],
    target: "http://192.168.128.150:8410",
    secure: false
  }
]

module.exports = PROXY_CONFIG;
```

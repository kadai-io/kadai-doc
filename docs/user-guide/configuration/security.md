---
sidebar_position: 2
---

# Security

## Users

The configuration of the user-related parameters is in the file ```kadai.properties```. Some parameters allow multiple values specified as a list. In this case, individual values are separated by a configurable separator. Use the *propertiesSeparator* parameter to specify it. If none is provided, the default is "|". If you specify a propertiesSeparator, no list item in the properties file can contain any character from the propertiesSeparator.

| Parameter                                    | Description                                                                                                                                                                                                                                                                                                                                                             | Sample Value |
|----------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------|
                                                                     | EXTERNAL \| manual \| autoMAtic \| Process   |                                                                                                                                                                                                                                                                                                                                                                         |              |
| kadai.user.minimalPermissionsToAssignDomains | The  list of minimal Workbasket permissions of a user needed to belong to  the domain. Needed to determine the domains of a user, which are  aggregated in the getUser() method of the UserService. Values have to match the Enum values of WorkbasketPermission. If this property is not defined the dynamic computation of the domain attribute will not be executed. | READ \| OPEN |
| kadai.addAdditionalUserInfo                  | Add attributes of the user from the USER_INFO table, for example during a Task request or Task Query, the default value is false                                                                                                                                                                                                                                        | true         |

### Roles Mapping

KADAI's Roles and their meaning can be looked up [here](../core-concepts/securityAndPermissions#security-roles-in-kadai).
For each role,
a list of access ids that refer to users or groups can be specified using the following keywords:

| Role           | Keyword                    |
|----------------|----------------------------|
| user           | kadai.roles.user           |
| business_admin | kadai.roles.business_admin |
| task_admin     | kadai.roles.task_admin     |
| admin          | kadai.roles.admin          |
| monitor        | kadai.roles.monitor        |
| task_router    | kadai.roles.task_router    |

The access ids are separated by a configurable separator. If none is provided, the default is "|". The assignment of roles to users or groups can look like this:
```properties title="src/main/resources/kadai.properties"
kadai.roles.user=cn=ksc-users,cn=groups,OU=Test,O=KADAI | teamlead-1 | teamlead-2 | user-1-1 | user-1-2 | user-2-1 | user-2-2 | user-b-1 | user-b-2
kadai.roles.admin=admin | uid=admin,cn=users,OU=Test,O=KADAI
kadai.roles.business_admin=businessadmin | cn=business-admins,cn=groups,OU=Test,O=KADAI
kadai.roles.monitor=monitor | cn=monitor-users,cn=groups,OU=Test,O=KADAI
kadai.roles.task_admin=taskadmin
```

## REST Service Security

As described in [security](../core-concepts/securityAndPermissions.md),
kadai-core uses JAAS Subjects for authentication.
However, when using the REST service of KADAI, you need to provide a mapping to the JAAS Subjects.
KADAI shows
how to do that in the class BootWebSecurityConfigurer in the ```kadai-rest-spring-example-boot``` module using LDAP.
There, you can also look up additional configuration of KADAI on REST level.
This way, KADAI provides LDAP support for its REST Service.
You can read more about LDAP Configuration [here](ldap.md). 

The following additional security parameters can be configured in the ```application.properties```:

| Parameter  | Description                                                                                                                                                                                            | Sample Value | Optional |
|------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------|----------|               
| devMode | For local development only. The login page is turned off and requests need Basic auth credentials; the development server of the UI (`yarn start`) adds those of the example user `admin`. The default value is false. | false | true |
| enableCsrf | Turns on the protection against CSRF attacks: state-changing requests of a browser session need a CSRF token. Requests with Basic auth credentials, for example from Postman, need no token. The default value is true. | true | true |
| kadai.cors.allowed-origins | Comma-separated list of the origins of other web applications whose pages may call the REST API with the session of the user. Only exact origins, no wildcard or patterns. Empty by default, which is right if only the UI served by the same application uses the REST API. | https://portal.example.com | true |
| server.servlet.session.cookie.same-site | Spring Boot property for the `SameSite` attribute of the session cookie. The example application sets it to `lax`. | lax | true |

These properties, except for the last one, are read by the classes of the example application
(`BootWebSecurityConfigurer` and `ExampleWebSecurityConfig`). They have no effect in an application with its own
security configuration.

## CORS, CSRF and Session Cookie

KADAI does not bring a security configuration for your application: who may call the REST API from a browser is decided
by your own Spring Security configuration. We recommend these settings. The example application uses them by default.

:::caution

Up to KADAI 12.2, the example application and the
[getting started guide](../getting-started/exampleSpringBoot.md) allowed every origin to send requests with the
credentials of the user (`addAllowedOriginPattern("*")` together with `setAllowCredentials(true)`) and had the CSRF
protection turned off. If your application is based on them, check your copies of `ExampleWebSecurityConfig`,
`BootWebSecurityConfigurer` and `application.properties`. Updating KADAI does not change them.

:::

### Allow only known origins (CORS)

If your application serves the UI itself, it needs no CORS configuration. If the pages of another web application call the
REST API, allow exactly the origin of this application and never the wildcard:

```java
CorsConfiguration config = new CorsConfiguration();
config.setAllowCredentials(true);
config.setAllowedOrigins(List.of("https://portal.example.com"));
```

CORS alone does not make such calls work with the session of the user: the page has to send its requests with
credentials, with `SameSite=Lax` it has to be on the same site as KADAI (e.g. both below `example.com`), and
state-changing requests need the [CSRF token](#turn-on-the-csrf-protection). The KADAI UI itself does not send cookies
to another origin. Serve the UI and the REST API from the same origin, e.g. with a reverse proxy.

Once origins are configured, Spring rejects requests from every other origin with `403`. Behind a reverse proxy, make
sure that Spring sees the original host and scheme (`X-Forwarded-Host`, `X-Forwarded-Proto` and the property
`server.forward-headers-strategy`). Otherwise, it takes the requests of your own UI for requests from another origin.

### Turn on the CSRF protection

The KADAI UI supports the CSRF protection of Spring Security: it reads the token from the `XSRF-TOKEN` cookie and sends
it in the `X-XSRF-TOKEN` header. Use a `CookieCsrfTokenRepository` whose cookie can be read by JavaScript, together with
the classes `SpaCsrfTokenRequestHandler` and `CsrfCookieFilter` from the
[getting started guide](../getting-started/exampleSpringBoot.md#step-7-add-bootwebsecurityconfigurerjava).

Other clients that work with a session have to send the token as well. Without a valid token, a state-changing request
(`POST`, `PUT`, `PATCH`, `DELETE`) is rejected with `403`.

The example application exempts requests with Basic auth credentials, so that scripts and tools like Postman work
without a token. If you do the same, neither your application nor a proxy in front of it may answer with a
`WWW-Authenticate: Basic` header. Browsers react to it by asking for credentials, which they then add to every request,
including forged ones. The example application therefore sets an `HttpStatusEntryPoint` for Basic auth, which answers
with a plain `401`. Don't use the exemption if a proxy in front of KADAI asks for Basic auth or adds the
`Authorization` header itself.

If you use Swagger UI, set `springdoc.swagger-ui.csrf.enabled=true` so that it sends the token, too.

### Set SameSite on the session cookie

With `SameSite=Lax`, browsers don't send the session cookie with requests that other sites trigger in the background or
with a form:

```properties title="src/main/resources/application.properties"
server.servlet.session.cookie.same-site=lax
```

This property applies to the embedded web server of Spring Boot. If you deploy KADAI to an external server, configure the
cookie there.

`SameSite=Lax` does not replace the other two settings: applications on the same site, e.g. `wiki.corp.example` next to
`kadai.corp.example`, still get the cookie sent.

If you embed the KADAI UI into a page of another site, the browser doesn't send a `Lax` cookie in the iframe, and users
cannot log in there. In this case, you need `same-site=none` together with `server.servlet.session.cookie.secure=true`,
and the CSRF protection is indispensable.

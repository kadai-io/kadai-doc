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
| devMode    | When using frontend with devMode set to true and enableCsrf to false, you will be automatically logged in as admin. The default value is false.                                                        | false        | true     |
| enableCsrf | This property enables the support of CSRF tokens. This will not work together with devMode. You need to set it to false in order to use Basic Auth, for example in Postman.The default value is false. | true         | true     |
| contentSecurityPolicy | The `Content-Security-Policy` header the example application sends with every response except `/docs/**` and `/h2-console/**`. Without this property, the policy recommended [below](#content-security-policy-for-the-web-ui) is sent. An empty value sends no header. | default-src 'self'; frame-src 'self' https://entry-point.example.com; ... | true     |

## Content Security Policy for the Web UI

A Content Security Policy (CSP) tells the browser which sources the KADAI UI may load scripts, styles,
frames and data from. It limits the damage of injection bugs: injected inline scripts, event handlers
and `javascript:` URLs do not run, and injected code cannot send data to other hosts.

### The policy that comes with the UI

The `index.html` of `kadai-web` contains a policy that holds only the directives that are the same in
every deployment:

```html
<meta http-equiv="Content-Security-Policy" content="script-src 'self'; object-src 'none'; base-uri 'self'">
```

The UI loads all scripts from its own origin and does not use `eval`. If you add own scripts to the
`index.html` of the UI, load them from a file on the same origin: inline scripts and scripts from other
origins are blocked. This also applies to scripts that other tools inject into the page, e.g. the
browser agents of monitoring products or a reverse proxy. Configure them to load their script as a file
from the origin of the UI, or replace the `index.html` of `kadai-web` with your own when you build your
application. A `Content-Security-Policy` header cannot allow what the policy in `index.html` forbids.

### Send a full policy from your application

The policy in `index.html` cannot know the parts that depend on your deployment, and a `<meta>` policy
cannot contain `frame-ancestors` at all. Therefore, send a full policy as a `Content-Security-Policy`
response header for the UI, from your Spring application or from a reverse proxy. The browser enforces
the header and the policy in `index.html` together: the header can add restrictions, but it cannot
allow what `index.html` forbids.

We recommend this policy as a starting point:

```text
default-src 'self';
script-src 'self';
style-src 'self' 'unsafe-inline';
img-src 'self' data:;
font-src 'self';
connect-src 'self';
frame-src 'self';
object-src 'none';
base-uri 'self';
form-action 'self';
frame-ancestors 'none'
```

`style-src` needs `'unsafe-inline'` because Angular Material and the notifications of the UI set
inline styles. Adapt these directives to your deployment:

| Directive         | Adapt it when                                                                                                                                                                                                                                                  |
|-------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `frame-src`       | Classifications have an application entry point. The UI shows the entry point of a Task's Classification in an iframe, so add the origin of every application that is configured as an entry point, e.g. `frame-src 'self' https://forms.example.com`. |
| `connect-src`     | The REST API runs on another origin than the UI (see `kadaiRestUrl` in the [UI configuration](ui.md#environment-configuration)). Add the origin of the REST API.                                                                                              |
| `frame-ancestors` | You embed the KADAI UI into another application, e.g. a portal. Replace `'none'` by the origins that may embed it.                                                                                                                                         |
| `form-action`     | Your login form posts to another origin, e.g. a single sign-on server.                                                                                                                                                                                         |

Send the header only for the UI, or exclude pages that need inline scripts, e.g. the H2 console.

With Spring Security, the header can be added to your `SecurityFilterChain`:

```java
http.headers(headers -> headers.contentSecurityPolicy(csp -> csp.policyDirectives(
    "default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' data:; "
        + "font-src 'self'; connect-src 'self'; frame-src 'self'; object-src 'none'; "
        + "base-uri 'self'; form-action 'self'; frame-ancestors 'none'")));
```

The class `BootWebSecurityConfigurer` in the `kadai-rest-spring-example-boot` module shows how to make
the policy configurable and how to exclude paths from it (property `contentSecurityPolicy`, see the
table [above](#rest-service-security)).

To check your policy, open the browser's developer tools: every blocked resource is reported in the
console as a Content Security Policy violation. You can also send the policy as
`Content-Security-Policy-Report-Only` first, which reports violations without blocking anything.

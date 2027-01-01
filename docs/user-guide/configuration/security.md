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

## Free Text Is Untrusted

Names, descriptions, notes, comments, custom attributes, callback info and similar values can be entered by
any user with the necessary permissions, or passed on by a connected system, for example a Task name that is
taken from the subject of an e-mail. KADAI treats these values as plain text. It neither escapes nor rejects
markup in them: the Java API and the REST API return `<b>Invoice</b>` exactly as it was entered.

The KADAI UI shows free text as text. If you use the Java API or the REST API in your own application, **you
have to escape free text where you output it**. This also applies to the values in error messages of the REST
API. What to do depends on the output:

| Output                                   | What to do                                                                                                                                |
|------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------|
| HTML, e.g. your own UI or an e-mail      | Use the text binding of your framework or template engine (e.g. `{{ }}` in Angular, `th:text` in Thymeleaf), which escapes the value.      |
| URLs                                     | Encode the value as a URL component. Do not let free text determine the scheme or host of a link.                                         |
| CSV or Excel exports                     | Quote the value, and make sure that values starting with `=`, `+`, `-` or `@` are not interpreted as formulas.                             |
| Log files                                | Replace line breaks, so that a value cannot forge log entries.                                                                            |

Do not escape values before you pass them to KADAI. Otherwise, the escape sequences become part of the value
and the KADAI UI shows them, e.g. `&lt;b&gt;`.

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

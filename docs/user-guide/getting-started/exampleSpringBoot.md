---
sidebar_position: 1
---

# Example Spring Boot

In the first 4 steps, we will set up KADAI REST API without security. Then, we will show how to use
the resulting REST API with [Postman](https://www.postman.com/). This guide then sets up security.
At the end of the guide, we will add the UI.

import styles from '@site/src/components/HomepageFeatures/styles.module.css';
import Link from '@docusaurus/Link';

## What you'll need

To set up the example, please install:

- An IDE of your choice ([IntelliJ](https://www.jetbrains.com/idea/) recommended)
- Java 21
- [Maven](https://maven.apache.org/)
- [Postman](https://www.postman.com/) or any similar tool for creating API requests
- Node.js 22.22.3+, 24.15.0+, or 26+ (for the UI in steps 14–16)

**Note**: Please name your packages, folders, and files exactly like in the example!

## Set up KADAI REST-API without security

### Step 1: Initialize an empty project

Use
this [Spring Initializr-Configuration](https://start.spring.io/#!type=maven-project&language=java&platformVersion=4.1.0&packaging=jar&jvmVersion=21&groupId=com.example&artifactId=demo&name=demo&description=Demo%20project%20for%20Spring%20Boot&packageName=com.example.demo&dependencies=)
to create an example Maven Project.
It is already configured to our needs, you can simply click `GENERATE`.

Unpack the project and open it in an IDE of your choice. Your project-structure should look like
below:

```
demo
├───.mvn
│   └───wrapper
├───src
│   ├───main
│   └───test
│   .gitignore
│   HELP.md
│   mvnw
│   mvnw.cmd
│   pom.xml
```

### Step 2: Add dependencies

Please add the following dependencies to the `pom`.
All dependencies can be copied as one block at the end
of step 2.
After adding the dependencies, reload maven and recompile the project:

```bash
mvn clean install -DskipTests
```

**1. database dependencies:**

```xml title="pom.xml"

<dependency>
  <groupId>com.h2database</groupId>
  <artifactId>h2</artifactId>
</dependency>
<dependency>
<groupId>org.springframework.boot</groupId>
<artifactId>spring-boot-starter-jdbc</artifactId>
</dependency>
```

**2. kadai dependencies:**

```xml title="pom.xml"

<dependency>
  <groupId>io.kadai</groupId>
  <artifactId>kadai-common-data</artifactId>
  <version>12.2.0</version>
</dependency>
<dependency>
<groupId>io.kadai</groupId>
<artifactId>kadai-common-logging</artifactId>
<version>12.2.0</version>
</dependency>
<dependency>
<groupId>io.kadai</groupId>
<artifactId>kadai-rest-spring</artifactId>
<version>12.2.0</version>
</dependency>
```

**3. tomcat application server dependency:**

```xml title="pom.xml"

<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-web</artifactId>
</dependency>
```

**4. HATEOAS dependency:**

```xml title="pom.xml"

<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-hateoas</artifactId>
</dependency>
```

**All dependencies**

```xml title="pom.xml"

<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-web</artifactId>
</dependency>
<dependency>
<groupId>io.kadai</groupId>
<artifactId>kadai-common-logging</artifactId>
<version>12.2.0</version>
</dependency>
<dependency>
<groupId>io.kadai</groupId>
<artifactId>kadai-rest-spring</artifactId>
<version>12.2.0</version>
</dependency>
<dependency>
<groupId>io.kadai</groupId>
<artifactId>kadai-common-data</artifactId>
<version>12.2.0</version>
</dependency>
<dependency>
<groupId>com.h2database</groupId>
<artifactId>h2</artifactId>
</dependency>
<dependency>
<groupId>org.springframework.boot</groupId>
<artifactId>spring-boot-starter-jdbc</artifactId>
</dependency>
<dependency>
<groupId>org.springframework.boot</groupId>
<artifactId>spring-boot-starter-hateoas</artifactId>
</dependency>
```

### Step 3: Add properties configuration

#### Step 3a: Fill out application.properties

The example already has the configuration file ```application.properties``` in
the ``src/main/resources`` folder.
It's a standard configuration file used by spring.
You can read
more about spring configuration in
the [spring documentation](https://docs.spring.io/spring-boot/docs/current/reference/html/application-properties.html).
You need to add the following content into that file:

```properties title="src/main/resources/application.properties"
logging.level.io.kadai=INFO
logging.level.org.springframework=INFO
server.servlet.context-path=/kadai
kadai.routing.dmn.upload.path=/tmp/routing.dmn
######## Kadai DB #######
######## h2 configuration ########
spring.datasource.url=jdbc:h2:mem:kadai;NON_KEYWORDS=KEY,VALUE;IGNORECASE=TRUE;DB_CLOSE_ON_EXIT=FALSE;LOCK_MODE=0
spring.datasource.driverClassName=org.h2.Driver
spring.datasource.username=sa
spring.datasource.password=sa
kadai.schemaName=KADAI
######## h2 console configuration ########
########spring.h2.console.enabled=true
########spring.h2.console.path=/h2-console
######## db2 configuration ########
########spring.datasource.driverClassName=com.ibm.db2.jcc.DB2Driver
########spring.datasource.url=jdbc:db2://localhost:5101/tskdb
########spring.datasource.username=db2inst1
########spring.datasource.password=db2inst1-pwd
######## Postgres configuration ########
########spring.datasource.url=jdbc:postgresql://localhost:5102/postgres
########spring.datasource.driverClassName=org.postgresql.Driver
########spring.datasource.username=postgres
########spring.datasource.password=postgres
########spring.jpa.generate-ddl=true
########spring.jpa.properties.hibernate.jdbc.lob.non_contextual_creation=true
####### property that control rest api security deploy use true for no security.
devMode=true
# CSRF protection: state-changing requests of a browser session need the token of the XSRF-TOKEN cookie
# in the X-XSRF-TOKEN header. Requests with Basic auth credentials need no token.
enableCsrf=true
# Comma-separated origins of other web applications whose pages may call the REST API with the session
# of the user, e.g. https://portal.example.com. Only exact origins, no patterns. Leave it empty if only
# the UI served by this application uses the REST API.
kadai.cors.allowed-origins=
# Browsers don't send the session cookie with cross-site subrequests and form posts.
server.servlet.session.cookie.same-site=lax
# The embedded LDAP server is added in step 6. Disable its health check until then.
management.health.ldap.enabled=false
####### property that control if the database is cleaned and sample data is generated
generateSampleData=true
####### cache static resources properties
spring.web.resources.cache.cachecontrol.cache-private=true
####### for upload of big workbasket- or classification-files
spring.servlet.multipart.max-file-size=10MB
spring.servlet.multipart.max-request-size=10MB
####### serve compressed files for faster UI loading times
server.compression.enabled=true
server.compression.mime-types=application/json,application/xml,text/html,text/xml,text/plain,application/javascript,text/css,image/svg+xml
server.compression.min-response-size=10240
spring.main.allow-bean-definition-overriding=true
server.tomcat.max-http-form-post-size=-1
server.tomcat.max-save-post-size=-1
server.tomcat.max-swallow-size=-1
####### tomcat is not detecting the x-forward headers from bluemix as a trustworthy proxy
server.tomcat.remoteip.internal-proxies=.*
server.forward-headers-strategy=native
####### Properties for AccessIdController to connect to LDAP
spring.ldap.urls[0]=${kadai.ldap.serverUrl}
kadai.ldap.serverUrl=ldap://localhost:10389
kadai.ldap.bindDn=uid=admin
kadai.ldap.bindPassword=secret
kadai.ldap.baseDn=ou=Test,O=KADAI
kadai.ldap.userSearchBase=cn=users
kadai.ldap.userSearchFilterName=objectclass
kadai.ldap.userSearchFilterValue=person
kadai.ldap.userFirstnameAttribute=givenName
kadai.ldap.userLastnameAttribute=sn
kadai.ldap.userFullnameAttribute=cn
kadai.ldap.userPhoneAttribute=phoneNumber
kadai.ldap.userMobilePhoneAttribute=mobileNumber
kadai.ldap.userEmailAttribute=email
kadai.ldap.userOrglevel1Attribute=orgLevel1
kadai.ldap.userOrglevel2Attribute=orgLevel2
kadai.ldap.userOrglevel3Attribute=someDepartement
kadai.ldap.userOrglevel4Attribute=orgLevel4
kadai.ldap.userIdAttribute=uid
kadai.ldap.userMemberOfGroupAttribute=memberOf
kadai.ldap.userPermissionsAttribute=permission
kadai.ldap.groupSearchBase=
kadai.ldap.groupSearchFilterName=objectclass
kadai.ldap.groupSearchFilterValue=groupofuniquenames
kadai.ldap.groupNameAttribute=cn
kadai.ldap.minSearchForLength=3
kadai.ldap.maxNumberOfReturnedAccessIds=50
kadai.ldap.groupsOfUser.name=uniquemember
kadai.ldap.permissionSearchBase=
kadai.ldap.permissionSearchFilterName=objectclass
kadai.ldap.permissionSearchFilterValue=groupofuniquenames
kadai.ldap.permissionNameAttribute=permission
kadai.ldap.permissionsOfUser.name=uniquemember
kadai.ldap.useDnForGroups=true
# Embedded Spring LDAP server
spring.ldap.embedded.base-dn=OU=Test,O=KADAI
spring.ldap.embedded.credential.username=uid=admin
spring.ldap.embedded.credential.password=secret
spring.ldap.embedded.ldif=classpath:example-users.ldif
spring.ldap.embedded.port=10389
spring.ldap.embedded.validation.enabled=false
```

#### Step 3b: Add kadai.properties

Create ```kadai.properties``` in the "resources" folder.
This file contains KADAI specific
configuration, like custom holidays, etc.
Please
copy the following content into ```kadai.properties```:

```properties title="src/main/resources/kadai.properties"
kadai.roles.user=cn=ksc-users,cn=groups,OU=Test,O=KADAI | teamlead-1 | teamlead-2 | user-1-1 | user-1-2 | user-2-1 | user-2-2 | user-b-1 | user-b-2
kadai.roles.admin=admin | uid=admin,cn=users,OU=Test,O=KADAI
kadai.roles.business_admin=businessadmin | cn=business-admins,cn=groups,OU=Test,O=KADAI
kadai.roles.monitor=monitor | cn=monitor-users,cn=groups,OU=Test,O=KADAI
kadai.roles.task_admin=taskadmin
kadai.domains=DOMAIN_A|DOMAIN_B|DOMAIN_C|DOMAIN_TEST
kadai.user.minimalPermissionsToAssignDomains=READ | OPEN
kadai.classification.types=TASK|DOCUMENT
kadai.classification.categories.task=EXTERNAL| manual| autoMAtic| Process
kadai.classification.categories.document=EXTERNAL
kadai.jobs.maxRetries=3
kadai.jobs.batchSize=50
kadai.jobs.runEvery=P1D
kadai.jobs.firstRunAt=2018-07-25T08:00:00Z
kadai.jobs.cleanup.task.batchSize=5000
kadai.jobs.cleanup.task.minimumAge=P14D
kadai.jobs.cleanup.task.minimumAgeByDomain.DOMAIN_A=P7D
kadai.jobs.cleanup.history.simple.batchSize=50
kadai.jobs.history.cleanup.firstRunAt=2018-07-25T08:00:00Z
kadai.jobs.cleanup.history.simple.minimumAge=P14D
kadai.jobs.history.cleanup.runEvery=P1D
kadai.jobs.refresh.user.runEvery=P1D
kadai.jobs.refresh.user.firstRunAt=2018-07-25T23:00:00Z
kadai.workingTime.holidays.german.enabled=true
kadai.workingTime.holidays.german.corpus-christi.enabled=true
kadai.history.logger.name=AUDIT
kadai.routing.dmn=/dmn-table.dmn
# enable or disable the jobscheduler at all
# set it to false and no jobs are running
kadai.jobs.scheduler.enabled=false
# wait time before the first job run in millis
kadai.jobs.scheduler.initialStartDelay=100
# sleeping time befor the next job runs
kadai.jobs.scheduler.period=12
# timeunit for the sleeping period
# Possible values: MILLISECONDS, SECONDS, MINUTES, HOURS, DAYS
kadai.jobs.scheduler.periodTimeUnit=HOURS
kadai.jobs.cleanup.task.enable=true
kadai.jobs.priority.task.enable=true
kadai.jobs.cleanup.workbasket.enable=true
kadai.jobs.refresh.user.enable=true
kadai.jobs.cleanup.history.simple.enable=false
```

### Step 4: Add rest configuration

First, replace the content of `DemoApplication.java` with the following. The explicit scan is
required so Spring discovers both your application classes and the KADAI REST components.

```java title="src/main/java/com/example/demo/DemoApplication.java"
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication(scanBasePackages = {"com.example.demo", "io.kadai"})
public class DemoApplication {

  public static void main(String[] args) {
    SpringApplication.run(DemoApplication.class, args);
  }
}
```

Then, create a java class with the name ```ExampleRestConfiguration``` in the `com.example.demo`
package. This class defines the Beans and their dependencies. Your project structure should look
like this:

```
demo
├───.mvn
├───src
│   ├───main
│       ├───java
│       │   └───com
│       │       └───example
│       │           └───demo
│       │                   DemoApplication.java
│       │                   ExampleRestConfiguration.java
│       └───resources
│               application.properties
│               kadai.properties
├───target
│   .gitignore
│   HELP.md
│   mvnw
│   mvnw.cmd
│   pom.xml
```

Copy the following content into ```ExampleRestConfiguration.java```:

```java title="src/main/java/com/example/demo/ExampleRestConfiguration.java"
package com.example.demo;

import io.kadai.KadaiConfiguration;
import io.kadai.common.api.KadaiEngine;
import io.kadai.common.internal.SpringKadaiEngine;
import io.kadai.common.internal.configuration.DbSchemaCreator;
import io.kadai.sampledata.SampleDataGenerator;
import java.sql.SQLException;
import javax.sql.DataSource;
import org.h2.tools.Server;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.boot.autoconfigure.condition.ConditionalOnMissingBean;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.context.annotation.DependsOn;
import org.springframework.jdbc.datasource.DataSourceTransactionManager;
import org.springframework.transaction.PlatformTransactionManager;

@Configuration
public class ExampleRestConfiguration {

  @Bean
  public PlatformTransactionManager txManager(DataSource dataSource) {
    return new DataSourceTransactionManager(dataSource);
  }

  @Bean
  @DependsOn("kadaiConfiguration") // generate sample data after schema was inserted
  public SampleDataGenerator generateSampleData(
      KadaiConfiguration kadaiConfiguration,
      DataSource dataSource,
      @Value("${generateSampleData:true}") boolean generateSampleData)
      throws SQLException {
    DbSchemaCreator dbSchemaCreator =
        new DbSchemaCreator(dataSource, kadaiConfiguration.getSchemaName());
    dbSchemaCreator.run();
    SampleDataGenerator sampleDataGenerator =
        new SampleDataGenerator(dataSource, kadaiConfiguration.getSchemaName());
    if (generateSampleData) {
      sampleDataGenerator.generateSampleData();
    }
    return sampleDataGenerator;
  }

  @Bean
  @DependsOn("generateSampleData")
  public KadaiEngine getKadaiEngine(KadaiConfiguration kadaiConfiguration) throws SQLException {
    return SpringKadaiEngine.buildKadaiEngine(kadaiConfiguration);
  }

  // only required to let the adapter example connect to the same database
  @Bean(initMethod = "start", destroyMethod = "stop")
  public Server inMemoryH2DatabaseServer() throws SQLException {
    return Server.createTcpServer("-tcp", "-tcpAllowOthers", "-tcpPort", "9095");
  }

  @Bean
  @ConditionalOnMissingBean(KadaiConfiguration.class)
  public KadaiConfiguration kadaiConfiguration(DataSource dataSource) {
    return new KadaiConfiguration.Builder(dataSource, true, "KADAI")
        .initKadaiProperties("/kadai.properties", "|")
        .build();
  }
}


```

### Step 5: Try out the REST-API

Recompile the project and then start the `DemoApplication` in your IDE.

```bash
mvn spring-boot:run
```

You can now make the following request:

```
GET http://localhost:8080/kadai/api/v1/classifications
```

You should get a list of different Classifications the responses body.
See a snippet of the expected response-body below:

```json
{
  "classifications": [
    {
      "classificationId": "CLI:000000000000000000000000000000000001",
      "key": "L10000",
      "applicationEntryPoint": "",
      "category": "EXTERNAL",
      "domain": "",
      "name": "OLD-Leistungsfall",
      "parentId": "",
      "parentKey": "",
      "priority": 999,
      "serviceLevel": "P1D",
      "type": "TASK",
      "custom1": "VNR,RVNR,KOLVNR",
      "custom2": "",
      "custom3": "",
      "custom4": "",
      "custom5": "",
      "custom6": "",
      "custom7": "",
      "custom8": ""
    },
    ...
  ]
}
```

You can also request Tasks using the following command:

```
GET http://localhost:8080/kadai/api/v1/tasks
```

At this point, full KADAI REST-API functionality is available without security or authorization.
They will be added in the next steps.

## Set up KADAI Security

Our example application uses [ldap](https://ldap.com/learn-about-ldap/) for its authorization.
First, add a ```security``` package into the ```com.example.demo``` package (in
`src/main/java/com/example/demo`). The package will consist of one configurer class:
BootWebSecurityConfigurer (will be replaced), and one example configuration
ExampleWebSecurityConfig. The classes will be created in the next steps.

### Step 6: Add security dependencies and stop disabling security

Add the following dependencies to your pom and reload maven:

```xml title="pom.xml"

<dependency>
  <groupId>org.springframework.ldap</groupId>
  <artifactId>spring-ldap-core</artifactId>
</dependency>
<dependency>
<groupId>org.springframework.security</groupId>
<artifactId>spring-security-ldap</artifactId>
</dependency>
<dependency>
<groupId>com.unboundid</groupId>
<artifactId>unboundid-ldapsdk</artifactId>
</dependency>
<dependency>
<groupId>org.springframework.boot</groupId>
<artifactId>spring-boot-starter-security</artifactId>
</dependency>
<dependency>
<groupId>org.springframework.boot</groupId>
<artifactId>spring-boot-starter-ldap</artifactId>
</dependency>
```

Then, set the ``devMode`` property in ``application.properties`` to false and
`management.health.ldap.enabled` to true. This enables authorization checks and re-enables the
LDAP health check now that the embedded LDAP server is available. 

### Step 7: Add BootWebSecurityConfigurer.java

Create ```BootWebSecurityConfigurer.java``` in the security folder
and copy the following content into
it:

```java title="src/main/java/com/example/demo/security/BootWebSecurityConfigurer.java"
package com.example.demo.security;

import static io.kadai.common.rest.ldap.LdapConfiguration.KADAI_LDAP_CONTEXT_SOURCE;

import io.kadai.common.rest.SpringSecurityToJaasFilter;
import jakarta.servlet.http.HttpServletRequest;
import java.util.List;
import java.util.Map;
import java.util.function.Function;
import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.http.HttpHeaders;
import org.springframework.http.HttpMethod;
import org.springframework.http.HttpStatus;
import org.springframework.ldap.core.ContextSource;
import org.springframework.ldap.core.support.BaseLdapPathContextSource;
import org.springframework.security.authentication.AuthenticationManager;
import org.springframework.security.config.Customizer;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configurers.AbstractHttpConfigurer;
import org.springframework.security.config.annotation.web.configurers.HeadersConfigurer;
import org.springframework.security.config.annotation.web.configurers.RequestCacheConfigurer;
import org.springframework.security.config.ldap.LdapPasswordComparisonAuthenticationManagerFactory;
import org.springframework.security.core.GrantedAuthority;
import org.springframework.security.core.authority.SimpleGrantedAuthority;
import org.springframework.security.core.authority.mapping.GrantedAuthoritiesMapper;
import org.springframework.security.core.authority.mapping.SimpleAuthorityMapper;
import org.springframework.security.crypto.password.NoOpPasswordEncoder;
import org.springframework.security.ldap.DefaultSpringSecurityContextSource;
import org.springframework.security.ldap.userdetails.DefaultLdapAuthoritiesPopulator;
import org.springframework.security.ldap.userdetails.LdapAuthoritiesPopulator;
import org.springframework.security.web.SecurityFilterChain;
import org.springframework.security.web.authentication.HttpStatusEntryPoint;
import org.springframework.security.web.csrf.CookieCsrfTokenRepository;
import org.springframework.security.web.jaasapi.JaasApiIntegrationFilter;
import org.springframework.security.web.servlet.util.matcher.PathPatternRequestMatcher;

/** Default basic configuration for kadai web example. */
@Configuration
public class BootWebSecurityConfigurer {

  private final String ldapServerUrl;
  private final String ldapBaseDn;
  private final String ldapUserDnPatterns;
  private final String ldapGroupSearchBase;
  private final String ldapGroupSearchFilter;

  private final boolean devMode;
  private final boolean enableCsrf;

  public BootWebSecurityConfigurer(
      @Value("${kadai.ldap.serverUrl:ldap://localhost:10389}") String ldapServerUrl,
      @Value("${kadai.ldap.baseDn:OU=Test,O=KADAI}") String ldapBaseDn,
      @Value("${kadai.ldap.userDnPatterns:uid={0},cn=users}") String ldapUserDnPatterns,
      @Value("${kadai.ldap.groupSearchBase:cn=groups}") String ldapGroupSearchBase,
      @Value("${kadai.ldap.groupSearchFilter:uniqueMember={0}}") String ldapGroupSearchFilter,
      @Value("${enableCsrf:true}") boolean enableCsrf,
      @Value("${devMode:false}") boolean devMode) {
    this.enableCsrf = enableCsrf;
    this.ldapServerUrl = ldapServerUrl;
    this.ldapBaseDn = ldapBaseDn;
    this.ldapGroupSearchBase = ldapGroupSearchBase;
    this.ldapGroupSearchFilter = ldapGroupSearchFilter;
    this.ldapUserDnPatterns = ldapUserDnPatterns;
    this.devMode = devMode;
  }

  @Bean
  public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
    http.authorizeHttpRequests(
            authorizeHttpRequests ->
                authorizeHttpRequests
                    .requestMatchers("/css/**", "/img/**")
                    .permitAll()
                    .requestMatchers(HttpMethod.GET, "/docs/**")
                    .permitAll())
        .cors(Customizer.withDefaults())
        // Answer with a plain 401 instead of a "WWW-Authenticate: Basic" challenge. On a challenge,
        // browsers ask for credentials, cache them and add them to every later request, including
        // forged ones. The CSRF exemption of Basic auth requests below relies on this.
        .httpBasic(
            httpBasic ->
                httpBasic.authenticationEntryPoint(
                    new HttpStatusEntryPoint(HttpStatus.UNAUTHORIZED)))
        .addFilter(jaasApiIntegrationFilter())
        .addFilterAfter(new SpringSecurityToJaasFilter(), JaasApiIntegrationFilter.class);

    if (enableCsrf) {
      CookieCsrfTokenRepository csrfTokenRepository = CookieCsrfTokenRepository.withHttpOnlyFalse();
      csrfTokenRepository.setCookiePath("/");
      http.csrf(
              csrf ->
                  csrf.csrfTokenRepository(csrfTokenRepository)
                      .csrfTokenRequestHandler(new SpaCsrfTokenRequestHandler())
                      .ignoringRequestMatchers(BootWebSecurityConfigurer::isBasicAuthRequest))
          .addFilterAfter(new CsrfCookieFilter(), SpringSecurityToJaasFilter.class);
    } else {
      http.csrf(AbstractHttpConfigurer::disable);
    }

    if (devMode) {
      http.headers(
              headers -> headers.frameOptions(HeadersConfigurer.FrameOptionsConfig::sameOrigin))
          .authorizeHttpRequests(
              authorizeHttpRequests ->
                  authorizeHttpRequests
                      .requestMatchers("/h2-console/**")
                      .permitAll()
                      .anyRequest()
                      .fullyAuthenticated())
          .logout(
              logout ->
                  logout
                      // The UI logs out with a GET request, too. With CSRF protection, Spring
                      // Security accepts only POST by default.
                      .logoutRequestMatcher(
                          PathPatternRequestMatcher.withDefaults().matcher("/logout"))
                      .logoutSuccessUrl("http://localhost:4200/#")
                      .permitAll());
    } else {
      addLoginPageConfiguration(http);
    }
    http.requestCache(RequestCacheConfigurer::disable);
    return http.build();
  }

  protected void addLoginPageConfiguration(HttpSecurity http) throws Exception {
    http.authorizeHttpRequests(
            authorizeHttpRequests -> authorizeHttpRequests.anyRequest().fullyAuthenticated())
        .formLogin(
            formLogin ->
                formLogin
                    .loginPage("/login")
                    .failureUrl("/login?error")
                    .defaultSuccessUrl("/index.html")
                    .permitAll())
        .logout(
            logout ->
                logout
                    .invalidateHttpSession(true)
                    .clearAuthentication(true)
                    .logoutRequestMatcher(
                        PathPatternRequestMatcher.withDefaults().matcher("/logout"))
                    .logoutSuccessUrl("/login?logout")
                    .deleteCookies("JSESSIONID")
                    .permitAll());
  }

  @Bean
  public LdapAuthoritiesPopulator authoritiesPopulator(
      @Qualifier(KADAI_LDAP_CONTEXT_SOURCE) ContextSource contextSource) {
    Function<Map<String, List<String>>, GrantedAuthority> authorityMapper =
        recordVar -> new SimpleGrantedAuthority(recordVar.get("spring.security.ldap.dn").get(0));

    DefaultLdapAuthoritiesPopulator populator =
        new DefaultLdapAuthoritiesPopulator(contextSource, ldapGroupSearchBase);
    populator.setGroupSearchFilter(ldapGroupSearchFilter);
    populator.setSearchSubtree(true);
    populator.setRolePrefix("");
    populator.setAuthorityMapper(authorityMapper);
    return populator;
  }

  @Bean(name = KADAI_LDAP_CONTEXT_SOURCE)
  public BaseLdapPathContextSource ldapContextSource() {
    return new DefaultSpringSecurityContextSource(ldapServerUrl + "/" + ldapBaseDn);
  }

  @Bean
  public GrantedAuthoritiesMapper grantedAuthoritiesMapper() {
    SimpleAuthorityMapper grantedAuthoritiesMapper = new SimpleAuthorityMapper();
    grantedAuthoritiesMapper.setPrefix("");
    return grantedAuthoritiesMapper;
  }

  // Requests with Basic auth credentials need no CSRF token: API clients set the header themselves.
  // A foreign web page cannot do that, because the Authorization header needs a CORS preflight.
  // Browsers do not add it on their own as long as neither this application nor a proxy in front of
  // it sends a Basic auth challenge. Remove the exemption if a proxy does or if it adds the header.
  private static boolean isBasicAuthRequest(HttpServletRequest request) {
    String authorization = request.getHeader(HttpHeaders.AUTHORIZATION);
    return authorization != null && authorization.regionMatches(true, 0, "Basic ", 0, 6);
  }

  protected JaasApiIntegrationFilter jaasApiIntegrationFilter() {
    JaasApiIntegrationFilter filter = new JaasApiIntegrationFilter();
    filter.setCreateEmptySubject(true);
    return filter;
  }

  @Bean
  AuthenticationManager ldapAuthenticationManager(
      @Qualifier(KADAI_LDAP_CONTEXT_SOURCE) BaseLdapPathContextSource contextSource,
      LdapAuthoritiesPopulator authorities) {
    @SuppressWarnings("deprecation")
    LdapPasswordComparisonAuthenticationManagerFactory factory =
        new LdapPasswordComparisonAuthenticationManagerFactory(
            contextSource, NoOpPasswordEncoder.getInstance());
    factory.setUserDnPatterns(ldapUserDnPatterns);
    factory.setLdapAuthoritiesPopulator(authorities);
    factory.setAuthoritiesMapper(grantedAuthoritiesMapper());
    factory.setPasswordAttribute("userPassword");
    return factory.createAuthenticationManager();
  }
}

```

Create ```CsrfCookieFilter.java``` in the security folder and copy the following content into it:

```java title="src/main/java/com/example/demo/security/CsrfCookieFilter.java"
package com.example.demo.security;

import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import java.io.IOException;
import org.springframework.security.web.csrf.CsrfToken;
import org.springframework.web.filter.OncePerRequestFilter;

final class CsrfCookieFilter extends OncePerRequestFilter {

  @Override
  protected void doFilterInternal(
      HttpServletRequest request,
      HttpServletResponse response,
      FilterChain filterChain)
      throws ServletException, IOException {
    CsrfToken csrfToken = (CsrfToken) request.getAttribute("_csrf");
    // Render the token value to a cookie by causing the deferred token to be loaded
    csrfToken.getToken();

    filterChain.doFilter(request, response);
  }
}

```

Lastly, create ```SpaCsrfTokenRequestHandler.java``` in the security folder and copy the following
content into it:

```java title="src/main/java/com/example/demo/security/SpaCsrfTokenRequestHandler.java"
package com.example.demo.security;

import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import java.util.function.Supplier;
import org.springframework.security.web.csrf.CsrfToken;
import org.springframework.security.web.csrf.CsrfTokenRequestAttributeHandler;
import org.springframework.security.web.csrf.CsrfTokenRequestHandler;
import org.springframework.security.web.csrf.XorCsrfTokenRequestAttributeHandler;
import org.springframework.util.StringUtils;

final class SpaCsrfTokenRequestHandler extends CsrfTokenRequestAttributeHandler {

  private final CsrfTokenRequestHandler delegate = new XorCsrfTokenRequestAttributeHandler();

  @Override
  public void handle(
      HttpServletRequest request, HttpServletResponse response, Supplier<CsrfToken> csrfToken) {
    /*
     * Always use XorCsrfTokenRequestAttributeHandler to provide BREACH protection of
     * the CsrfToken when it is rendered in the response body.
     */
    this.delegate.handle(request, response, csrfToken);
  }

  @Override
  public String resolveCsrfTokenValue(HttpServletRequest request, CsrfToken csrfToken) {
    /*
     * If the request contains a request header, use CsrfTokenRequestAttributeHandler
     * to resolve the CsrfToken. This applies when a single-page application includes
     * the header value automatically, which was obtained via a cookie containing the
     * raw CsrfToken.
     */
    if (StringUtils.hasText(request.getHeader(csrfToken.getHeaderName()))) {
      return super.resolveCsrfTokenValue(request, csrfToken);
    }
    /*
     * In all other cases (e.g. if the request contains a request parameter), use
     * XorCsrfTokenRequestAttributeHandler to resolve the CsrfToken. This applies
     * when a server-side rendered form includes the _csrf request parameter as a
     * hidden input.
     */
    return this.delegate.resolveCsrfTokenValue(request, csrfToken);
  }
}

```

### Step 8: Add ExampleWebSecurityConfig.java

ExampleWebSecurityConfig specifies which other origins may call the REST API from a browser. By default, there are none:
a UI that is served by this application needs no CORS configuration. See
[CORS, CSRF and Session Cookie](../configuration/security.md#cors-csrf-and-session-cookie) for the details.
Create ```ExampleWebSecurityConfig.java``` in the ```security``` package and copy following content
there:

```java title="src/main/java/com/example/demo/security/ExampleWebSecurityConfig.java"
package com.example.demo.security;

import java.util.List;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.cors.CorsConfiguration;
import org.springframework.web.cors.CorsConfigurationSource;
import org.springframework.web.cors.UrlBasedCorsConfigurationSource;

@Configuration
public class ExampleWebSecurityConfig {

  private final List<String> allowedOrigins;

  public ExampleWebSecurityConfig(
      @Value("${kadai.cors.allowed-origins:}") List<String> allowedOrigins) {
    this.allowedOrigins = allowedOrigins;
  }

  @Bean
  public CorsConfigurationSource corsConfigurationSource() {
    final UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
    if (allowedOrigins.isEmpty()) {
      // No Access-Control-* headers are sent, so browsers keep the responses from other origins.
      return source;
    }
    CorsConfiguration config = new CorsConfiguration();
    config.setAllowCredentials(true);
    config.setAllowedOrigins(allowedOrigins);
    config.addAllowedHeader("*");
    config.addAllowedMethod("*");
    // Fail on startup instead of on the first request if the wildcard "*" is configured.
    config.validateAllowCredentials();
    source.registerCorsConfiguration("/**", config);
    return source;
  }
}
```

### Step 9: Add users

In order for security to work, we need to define ldap users. Please download
the ```example-users.ldif``` file here:

<div className={styles.buttons}>
<Link
            className="button button--secondary button--lg">
  <a
    className="button button--secondary button--lg"
    href={ require("../static/getting-started/example-users.zip").default }
    download
    target="_blank"
  >Download example users </a>
    </Link>
</div> 
<br/>

Please unzip the ```example-users``` file and put it into the ```resources``` folder.

Your project structure should now look like this:

```
demo
├───.mvn
├───src
│   └───main
│       ├───java
│       │   └───com
│       │       └───example
│       │           └───demo
│       │               │───security
│       │               │       BootWebSecurityConfigurer.java
│       │               │       CsrfCookieFilter.java
│       │               │       ExampleWebSecurityConfig.java
│       │               │       SpaCsrfTokenRequestHandler.java
│       │               │───DemoApplication.java
│       │               │───ExampleRestConfiguration.java
│       └───resources
│               application.properties
│               example-users.ldif
│               kadai.properties
├───target
│   .gitignore
│   HELP.md
│   mvnw
│   mvnw.cmd
│   pom.xml
```

### Step 10: Try out the REST-API

First, recompile and restart the `DemoApplication`:

```bash
mvn spring-boot:run
```

Then try to make a request like in the previous step, for example:

```
GET http://localhost:8080/kadai/api/v1/tasks
```

You should get the `401 Unauthorized` response.
Now, you can authorize yourself using `basicAuth`.
In [Postman](https://www.postman.com/), go to the "Authorization" tab.
There, select `basicAuth` and
type `admin` as user and `admin` as password.
Then you can make the following request:

```
GET http://localhost:8080/kadai/api/v1/tasks
```

It should return a list of Tasks in the responses body.
See a snippet of the expected response-body below:

```json
{
  "tasks": [
    {
      "taskId": "TKI:000000000000000000000000000000000000",
      "externalId": "ETI:000000000000000000000000000000000000",
      "created": "2025-01-15T19:27:56.991Z",
      "claimed": "2025-01-16T19:27:56.991Z",
      "completed": null,
      "modified": "2025-01-16T19:27:56.991Z",
      "planned": "2025-01-15T19:27:56.991Z",
      "received": "2025-01-16T19:27:56.991Z",
      "due": "2025-01-16T19:27:56.991Z",
      "name": "Task99",
      "creator": "creator_user_id",
      "note": "Some custom Note",
      "description": "Lorem ipsum was n Quatsch dolor sit amet.",
      ...
    },
    ...
  ]
}
```

## Set up KADAI UI

To set up the Kadai UI we will first need to configure the previously built backend and then clone,
build and start the Angular frontend.

### Step 11: Add web dependencies

Add the following dependencies to your pom and reload maven:

```xml title="pom.xml"

<dependency>
  <groupId>io.kadai</groupId>
  <artifactId>kadai-web</artifactId>
  <version>12.2.0</version>
</dependency>
<dependency>
<groupId>org.springframework.boot</groupId>
<artifactId>spring-boot-starter-thymeleaf</artifactId>
</dependency>
```

### Step 12: Add controllers

Add ```controllers``` package into the ```com.example.demo``` package (in
src/main/java/com/example/demo). This package will contain the controllers for different paths. Our
application needs the following three controllers:

- `LoginController`
- `ResourcesController`
- `ViewController`

These will be added in the steps 12a, 12b and 12c.

#### Step 12a: Add ```LoginController.java```

The LoginController will handle the login into kadai. It will need the ```templates/login.html```
in the ```resources``` folder. You can download the templates folder here:

<div className={styles.buttons}>
<Link
            className="button button--secondary button--lg">
    <a
    className="button button--secondary button--lg"
    href={ require("../static/getting-started/templates.zip").default }
    download
    target="_blank"
  >Download templates </a>
    </Link>
</div>

Please unzip the ```templates``` folder and put it into the ```resources``` folder. Then, copy
following code into ```LoginController.java```:

```java title="src/main/java/com/example/demo/controllers/LoginController.java"
package com.example.demo.controllers;

import org.springframework.core.Ordered;
import org.springframework.stereotype.Controller;
import org.springframework.web.servlet.config.annotation.ViewControllerRegistry;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;

@Controller
public class LoginController implements WebMvcConfigurer {

  @Override
  public void addViewControllers(ViewControllerRegistry registry) {
    registry.addViewController("/login").setViewName("login");
    registry.setOrder(Ordered.HIGHEST_PRECEDENCE);
  }
}
```

#### Step 12b: Add ResourcesController.java

The `ResourcesController` handles resources like images and additional customizations. You'll need
the ```static``` folder for it. You can download the ```static``` folder here:

<div className={styles.buttons}>
<Link
            className="button button--secondary button--lg">
    <a
    className="button button--secondary button--lg"
    href={ require("../static/getting-started/static.zip").default }
    download
    target="_blank"
  >Download static </a>
    </Link>
</div> <br/>

Please unzip the ```static``` folder and copy it into ```resources```.
Additionally, there is
the ```com.example.demo.controllers``` folder for further customizations.
Please download it here:


<div className={styles.buttons}>
<Link
            className="button button--secondary button--lg">
    <a
    className="button button--secondary button--lg"
    href={ require("../static/getting-started/com.zip").default }
    download
    target="_blank"
  >Download controllers </a>
    </Link>
</div> 
<br/>

Unzip the ```com``` folder and put it into ```resources```.
Then, please copy the following code
into ```ResourcesController.java```:

```java title="src/main/java/com/example/demo/controllers/ResourcesController.java"
package com.example.demo.controllers;

import org.springframework.http.MediaType;
import org.springframework.http.ResponseEntity;
import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.GetMapping;

import io.kadai.common.internal.util.ResourceUtil;

import java.io.IOException;

@Controller
public class ResourcesController {

  public static final String KADAI_CUSTOMIZATION_FILE_NAME = "kadai-customization.json";

  @GetMapping(
      value = "/environments/data-sources/kadai-customization.json",
      produces = MediaType.APPLICATION_JSON_VALUE)
  public ResponseEntity<String> kadaiCustomization() throws IOException {
    return ResponseEntity.ok(readResourceAsString(KADAI_CUSTOMIZATION_FILE_NAME));
  }

  private String readResourceAsString(String resource) throws IOException {
    String resourceAsString = ResourceUtil.readResourceAsString(getClass(), resource);
    if (resourceAsString == null) {
      return "{}";
    }
    return resourceAsString;
  }
}
```

#### Step 12c: Add ViewController.java

The ViewController manages the root view of KADAI.
Copy following code
into ```ViewController.java```:

```java title="src/main/java/com/example/demo/controllers/ViewController.java"
package com.example.demo.controllers;

import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.GetMapping;

/** The view controller. */
@Controller
public class ViewController {

  @GetMapping
  public String index() {
    return "forward:/index.html";
  }
}
```

### Step 13: Add WebMvcConfig.java

Create ```WebMvcConfig.java``` in the ``com.example.demo`` package. It handles resources and
messages of the application. Copy following content into ```WebMvcConfig.java```:

```java title="src/main/java/com/example/demo/WebMvcConfig.java"
package com.example.demo;

import org.springframework.boot.jackson.autoconfigure.JsonMapperBuilderCustomizer;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.servlet.config.annotation.EnableWebMvc;
import org.springframework.web.servlet.config.annotation.ResourceHandlerRegistry;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;
import tools.jackson.databind.DeserializationFeature;
import tools.jackson.databind.SerializationFeature;

/**
 * The Web MVC Configuration.
 */
@Configuration
@EnableWebMvc
public class WebMvcConfig implements WebMvcConfigurer {

  private static final String[] CLASSPATH_RESOURCE_LOCATIONS = {
      "classpath:/META-INF/resources/", "classpath:/resources/",
      "classpath:/static/", "classpath:/public/", "classpath:/templates/"
  };

  @Override
  public void addResourceHandlers(ResourceHandlerRegistry registry) {
    if (!registry.hasMappingForPattern("/webjars/**")) {
      registry
          .addResourceHandler("/webjars/**")
          .addResourceLocations("classpath:/META-INF/resources/webjars/");
    }
    if (!registry.hasMappingForPattern("/**")) {
      registry.addResourceHandler("/**").addResourceLocations(CLASSPATH_RESOURCE_LOCATIONS);
    }
  }

  @Bean
  JsonMapperBuilderCustomizer customizer() {
    return builder ->
        builder
            .disable(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES)
            .disable(SerializationFeature.FAIL_ON_EMPTY_BEANS)
            .enable(SerializationFeature.INDENT_OUTPUT);
  }
}

```

Your project structure should look like this:

```
demo
├───.mvn
│
├───src
│   ├───main
│   │   ├───java
│   │   │   └───com
│   │   │       └───example
│   │   │           └───demo
│   │   │               │
│   │   │               ├───controllers
│   │   │               │       LoginController.java
│   │   │               │       ResourcesController.java
│   │   │               │       ViewController.java
│   │   │               │
│   │   │               │───security
│   │   │               │       BootWebSecurityConfigurer.java
│   │   │               │       CsrfCookieFilter.java
│   │   │               │       ExampleWebSecurityConfig.java
│   │   │               │       SpaCsrfTokenRequestHandler.java
│   │   │               │───DemoApplication.java
│   │   │               │───ExampleRestConfiguration.java
│   │   │               │───WebMvcConfig.java
│   │   └───resources
│   │       │   application.properties
│   │       │   example-users.ldif
│   │       │   kadai.properties
│   │       │
│   │       ├───com
│   │       │   └───example
│   │       │       └───demo
│   │       │           └───controllers
│   │       │                   kadai-customization.json
│   │       │
│   │       ├───static
│   │       │   ├───css
│   │       │   ├───environments
│   │       │   └───img
│   │       └───templates
│   └───test
│   .gitattributes
│   .gitignore
│   HELP.md
│   mvnw
│   mvnw.cmd
│   pom.xml
```

### Step 14: Clone, build & bundle the frontend

First, clone the source code of the Angular demo in a separate project:

```bash
git clone https://github.com/kadai-io/kadai.git
```

Second, navigate to the Angular source and build the frontend:

```bash
cd kadai/web
corepack enable
yarn install --immutable
yarn build:prod
```

Then install the frontend:

```bash
cd ..
mvn -B install -pl :kadai-web -am
```

### Step 15: Start backend & frontend

Inside the root of your demo project, now start the application:

```bash
mvn spring-boot:run
```

### Step 16: Explore the Kadai UI

Visit `localhost:8080/kadai` in your browser.
You should see the login screen:

![Log in](../static/getting-started/login.png)

Log in using `admin` as username and `admin` as password. Now, you should see the following:

![Workbaskets](../static/getting-started/workbaskets.png)

Press the menu button in the upper left to navigate.

![Navigate](../static/getting-started/navigate.png)

You're all ready!
Feel free to explore our Angular demo as you wish!

First start keycloak

`docker run -e KEYCLOAK_USER=admin -e KEYCLOAK_PASSWORD=admin -p 8080:8080 -e KEYCLOAK_LOGLEVEL=DEBUG jboss/keycloak:3.4.3.Final`

Next, add new realm and client in keycloak dashboard

Then, you need to to add some dependencies to verify token on backend side and to make rest api request to keycloak admin.

This dependency test in:
* 	scala "2.11.12"
* 	sbt.version 0.13.17
* 	keycloak 3.4.3

`val keycloakAdapter = Seq(`

	`"org.keycloak"              % "keycloak-adapter-core" % "3.4.3.Final",`

	`"org.keycloak"              % "keycloak-core"         % "3.4.3.Final",`

	`"org.jboss.logging"         % "jboss-logging"         % "3.3.1.Final",`

	`"org.apache.httpcomponents" % "httpclient"            % "4.5.5"`
)`

`val keycloakClient = Seq(`

  `"org.jboss.logging" % "jboss-logging" % "3.3.0.Final",`

  `"org.jboss.logging" % "jboss-logging-annotations" % "2.1.0.Final" % "provided",`

  `"org.jboss.logging" % "jboss-logging-processor" % "2.1.0.Final" %`
    `"provided",`

  `"org.keycloak" % "keycloak-admin-client" % "3.4.3.Final",`

  `"org.jboss.resteasy" % "resteasy-jackson2-provider" % "3.0.17.Final",`

  `"org.jboss.resteasy" % "resteasy-client" % "3.0.24.Final" excludeAll(`

    `ExclusionRule("junit", "junit"),`

    `ExclusionRule("org.jboss.logging"),`

    `ExclusionRule("com.fasterxml.jackson.jaxrs"),`

    `ExclusionRule("net.jcip"),`

    `ExclusionRule("org.jboss.spec.javax.ws.rs"),`

    `ExclusionRule("org.jboss.spec.javax.servlet"),`

    `ExclusionRule("org.jboss.spec.javax.annotation"),`

    `ExclusionRule("javax.activation"),`

    `ExclusionRule("commons-io"),`

    `ExclusionRule("org.apache.httpcomponents")),`

  `"org.jboss.resteasy" % "resteasy-jaxrs" % "3.0.24.Final" excludeAll(`

    `ExclusionRule("junit", "junit"),`

    `ExclusionRule("org.jboss.logging"),`

    `ExclusionRule("com.fasterxml.jackson.jaxrs"),`

    `ExclusionRule("net.jcip"),`

    `ExclusionRule("org.jboss.spec.javax.ws.rs"),`

    `ExclusionRule("org.jboss.spec.javax.servlet"),`

    `ExclusionRule("org.jboss.spec.javax.annotation"),`

    `ExclusionRule("javax.activation"),`

    `ExclusionRule("commons-io"),`

    `ExclusionRule("org.apache.httpcomponents")),`

  `"org.apache.httpcomponents" % "httpclient" % "4.5.1",`

  `"javax.ws.rs" % "javax.ws.rs-api" % "2.0",`

  `"org.jboss.spec.javax.annotation" % "jboss-annotations-api_1.2_spec" % "1.0.2.Final",`

  `"commons-io" % "commons-io" % "2.6"`

`)`

Now we can verify token from request

`// keycloak.conf`

```keycloak.public-key = "somepublicKey"```

```keycloak.realm-url = "http://localhost:8080/auth/realms/realmName"```

`val KeyCloakPublicKey = configuration.get[String]("keycloak.public-key")`

`val KeyCloakRealmUrl  = configuration.get[String]("keycloak.realm-url")`

`      val userInfo = RSATokenVerifier.verifyToken(
        token,
        PemUtils.decodePublicKey(KeyCloakPublicKey),
        KeyCloakRealmUrl
      )`

We can create keycloak builder and send api rest request to keycloak admin

`  val kc = KeycloakBuilder.builder()
    .serverUrl("http://localhost:8080/auth")
    .realm("test")
    .clientId("test")
    .clientSecret("dcb51452-e9be-49f4-9686-340670706aa2")
    .grantType(OAuth2Constants.CLIENT_CREDENTIALS)
    .resteasyClient(
      new ResteasyClientBuilder()
        .connectionPoolSize(10).build()
    )
    .build()`
# Keycloak SPI Overview

## What is an SPI?

Keycloak's **Service Provider Interface (SPI)** is its plugin/extension mechanism. It lets you customize or replace core functionality without modifying Keycloak's source code.

Keycloak defines interfaces for various subsystems. You implement those interfaces in a JAR, drop it into Keycloak's `providers/` directory, and Keycloak discovers and loads it at startup via Java's `ServiceLoader` mechanism.

> Keycloak itself runs on **Quarkus** (since v17, replacing WildFly/JBoss). Your SPI JAR runs inside Keycloak's own JVM — there is no separate framework choice. If you need a separate backend service that the SPI calls out to, then Spring Boot, Quarkus, or anything else works fine.

---

## Common SPIs

| SPI | Purpose |
|---|---|
| `UserStorageProvider` | Federate users from an external DB/LDAP/API |
| `AuthenticatorSPI` | Custom authentication flows (MFA, magic links, etc.) |
| `EventListenerProvider` | React to login/logout/register events |
| `ProtocolMapper` | Add custom claims to tokens |
| `PasswordHashProvider` | Custom password hashing algorithms |
| `ThemeProvider` | Custom login/account UI themes |
| `RequiredActionProvider` | Force users to complete steps (e.g. accept terms) |
| `RealmResourceProvider` | Add custom REST endpoints inside Keycloak |

---

## RealmResourceProvider

### Purpose

`RealmResourceProvider` lets you **add custom REST endpoints directly into Keycloak's server**, mounted at:

```
/realms/{realm}/your-custom-path
```

Instead of building a separate microservice, you expose your own API inside Keycloak. The endpoint has direct access to Keycloak internals with no extra auth layer needed.

### What you get out of the box

- Access to `KeycloakSession` (users, realms, clients, events)
- Requests already authenticated by Keycloak's normal token validation
- JAX-RS (Jakarta REST) to define your routes

### Typical use cases

| Use case | Example |
|---|---|
| User self-service | Let users update their own profile via API |
| Admin operations | Bulk user import/export endpoint |
| Custom queries | Search users by custom attributes |
| Webhooks/triggers | Expose endpoints for external systems to call |
| Token introspection extensions | Add extra validation logic |

### Key difference from other SPIs

Most SPIs hook into Keycloak's existing flows (auth, storage, events). `RealmResourceProvider` **adds new surface area** — it embeds a mini REST API inside Keycloak.

---

## Implementation

### Project structure

```
my-spi/
├── src/main/java/com/example/
│   ├── MyResource.java                 # JAX-RS endpoint
│   ├── MyResourceProvider.java         # implements RealmResourceProvider
│   └── MyResourceProviderFactory.java  # creates instances, declares provider ID
├── src/main/resources/META-INF/services/
│   └── org.keycloak.provider.Spi       # ServiceLoader registration
└── pom.xml
```

The **Factory pattern** is central — Keycloak calls `Factory.create()` per request/session, while the factory itself is a singleton.

### Code

```java
// JAX-RS resource
public class MyResource {
    private final KeycloakSession session;

    public MyResource(KeycloakSession session) {
        this.session = session;
    }

    @GET
    @Path("users")
    @Produces(MediaType.APPLICATION_JSON)
    public Response getUsers() {
        RealmModel realm = session.getContext().getRealm();
        // session.users().getUsersStream(realm, ...)
        return Response.ok(...).build();
    }
}

// Provider — wraps the resource
public class MyResourceProvider implements RealmResourceProvider {
    private final KeycloakSession session;

    public MyResourceProvider(KeycloakSession session) {
        this.session = session;
    }

    @Override
    public Object getResource() {
        return new MyResource(session);
    }

    @Override
    public void close() {}
}

// Factory — registered as the SPI entry point
public class MyResourceProviderFactory implements RealmResourceProviderFactory {

    @Override
    public String getId() { return "my-custom-path"; }

    @Override
    public RealmResourceProvider create(KeycloakSession session) {
        return new MyResourceProvider(session);
    }

    @Override
    public void init(Config.Scope config) {}

    @Override
    public void postInit(KeycloakSessionFactory factory) {}

    @Override
    public void close() {}
}
```

This mounts your endpoint at `/realms/{realm}/my-custom-path/users`.

### pom.xml — key dependencies

```xml
<properties>
    <keycloak.version>24.0.0</keycloak.version> <!-- match your Keycloak version exactly -->
</properties>

<dependencies>
    <dependency>
        <groupId>org.keycloak</groupId>
        <artifactId>keycloak-core</artifactId>
        <version>${keycloak.version}</version>
        <scope>provided</scope>
    </dependency>
    <dependency>
        <groupId>org.keycloak</groupId>
        <artifactId>keycloak-server-spi</artifactId>
        <version>${keycloak.version}</version>
        <scope>provided</scope>
    </dependency>
    <dependency>
        <groupId>org.keycloak</groupId>
        <artifactId>keycloak-server-spi-private</artifactId>
        <version>${keycloak.version}</version>
        <scope>provided</scope>
    </dependency>
</dependencies>
```

> `scope=provided` is critical — these libraries are already in Keycloak's classpath. Do not bundle them into your JAR.
> Match `keycloak.version` exactly to your running Keycloak instance — version mismatches cause classloading issues.

### Deployment

- **Keycloak 17+ (Quarkus):** place the JAR in `providers/`, then run `kc.sh build`
- **Older Wildfly-based:** place the JAR in `standalone/deployments/`

---

## Documentation & References

- **Keycloak Server Developer Guide** — official SPI reference, at `keycloak.org` under Documentation → Server Developer Guide
- **`keycloak-quickstarts` repo** — `github.com/keycloak/keycloak-quickstarts` — working Maven projects with ready-to-use POMs for different SPI types (fastest starting point)
- **Keycloak source** — `github.com/keycloak/keycloak`

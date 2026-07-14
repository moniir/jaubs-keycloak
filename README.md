# JAUBS - Spring Boot OAuth2 / Keycloak Demo

## Prerequisites

- Java 21+
- Maven 3.8+
- Keycloak 24+ (standalone ZIP or installer)

---

## Starting Keycloak on Windows

### Development Mode (start-dev)

Runs with an in-memory H2 database. Suitable for local development only.

```cmd
cd C:\path\to\keycloak

bin\kc.bat start-dev --http-port=9090
```

### Production Mode (start)

Requires a database and HTTPS configuration.

```cmd
cd C:\path\to\keycloak

bin\kc.bat start ^
  --http-port=9090 ^
  --hostname=localhost ^
  --db=postgres ^
  --db-url=jdbc:postgresql://localhost:5432/keycloak ^
  --db-username=keycloak ^
  --db-password=secret
```

---

## Keycloak Realm Setup

After Keycloak starts, open the Admin Console:

```
http://127.0.0.1:9090
```

1. Create a realm named **`jaubsrealm`**
2. Create a client with ID **`jaubs`**
   - Client authentication: **ON**
   - Valid redirect URIs: `http://localhost:8080/*`
   - Valid post logout redirect URIs: `http://localhost:8080/main.html`
3. Copy the client secret into `application.properties` under:
   ```
   spring.security.oauth2.client.registration.keycloak-oidc.client-secret=<your-secret>
   ```
4. Create roles: **`jaubs-admin`**, **`jaubs-user`**
5. Add a custom mapper on the client to include roles in the ID token:
   - Mapper type: **User Realm Role**
   - Token claim name: `roles`
   - Add to ID token: **ON**
6. Create users and assign roles

---

## Running the Spring Boot Application

```cmd
cd C:\workspace\keycloak\jaubs-initial

mvnw.cmd spring-boot:run
```

App will be available at: `http://localhost:8080`

---

## Application Config Summary (`application.properties`)

| Property | Value |
|---|---|
| App port | `8080` |
| Keycloak issuer URI | `http://127.0.0.1:9090/realms/jaubsrealm` |
| Client ID | `jaubs` |
| Scopes | `openid, profile, email` |
| Grant type | `authorization_code` + PKCE |

---

## Role-Based Access

| URL | Required Role |
|---|---|
| `/main.html`, `/css/**`, `/js/**` | Public |
| `/jaubs/ui` | Any authenticated user |
| `/jaubs/ui/admin/**` | `jaubs-admin` |
| All other URLs | `jaubs-admin` or `jaubs-user` |

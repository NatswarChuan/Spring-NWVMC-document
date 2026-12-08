# Migration Guide (`Spring-NWVMC`)

Upgrade instructions for moving safely across `0.1.0 -> 0.1.1 -> 0.1.2`.

---

## Upgrading `0.1.1` -> `0.1.2`

### 1. Bump Maven / Gradle Coordinate
```xml
<dependency>
  <groupId>io.github.natswarchuan</groupId>
  <artifactId>spring-nwvmc</artifactId>
  <version>0.1.2</version>
</dependency>
```

### 2. Explicit `springdoc-openapi-starter-webmvc-ui` (Optional Dependency)
`springdoc-openapi-starter-webmvc-ui` is optional so apps running pure headless REST or newer Boot 3.4+/3.5+ minors can match their own Swagger UI version cleanly. Add it explicitly when Swagger UI / OpenAPI is required:
```xml
<dependency>
  <groupId>org.springdoc</groupId>
  <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
  <version>2.6.0</version> <!-- Use 2.8.9+ for Spring Boot 3.4/3.5 -->
</dependency>
```

### 3. Production AppSec Properties (`application.yml`)
Review the `0.1.2` hardening keys added to `app.framework.security.*`:
```yaml
app:
  framework:
    security:
      require-jwt-tenant-claim: true
      trust-forwarded-headers: false
      database-rbac-stale-grace-seconds: 300
      graphql-introspection-enabled: false
      graphql-max-query-depth: 6
      graphql-max-query-complexity: 128
      websocket-allowed-origin-patterns: https://app.example.com
```
- **Local `dev` / `test` profiles**: Set `require-jwt-tenant-claim: false` (unless minting tokens with a `tenantId` claim) and `graphql-introspection-enabled: true` inside `application-dev.yml` / `application-test.yml` when testing ad-hoc dev tokens.

### 4. Standard `Idempotency-Key` Header
Prefer the standard HTTP `Idempotency-Key` header (`HttpHeaderConstant.HEADER_IDEMPOTENCY_KEY`) for `@Idempotent` endpoints (`X-Idempotency-Key` remains accepted if not sent alongside a conflicting `Idempotency-Key`).

### 5. Custom `@AutoCacheable` Regions & `@AutoParam(required = false)`
- `0.1.2` instantiates dynamic `CaffeineCacheManager` and `ConcurrentMapCacheManager` beans automatically — no extra `spring.cache.cache-names` list is required for custom `@AutoCacheable(value = "myCustomCache")` regions.
- Optional query parameters annotated with `@AutoParam` MUST specify `required = false` (`@AutoParam` defaults `required = true`).
- `@EntityWebhook` now supports `events()`, `includeFullPayload()`, and `secretHeader()`; broadcast events apply `@FieldSecurity` least-privilege masking automatically.

---

## Upgrading `0.1.0` -> `0.1.1`
- Set explicit `JWT_SECRET` (>= 32 bytes for HS256 / >= 64 bytes for HS512); default token expiration dropped from 10 years to `3600` seconds.
- Annotate `default-deny-unannotated-entities: true` and `require-authenticated-api-paths: true` in `application.yml` and register explicit public matchers in `SecurityIdentityCustomizer`.
- Add `spring-boot-starter-websocket` explicitly if using STOMP (`/ws`).

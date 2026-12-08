# Spring-NWVMC (`v0.1.2`) — Exact 60 Annotations & Attributes Reference

> **100% Verified 1:1** against `controller-to-api-framework/src/main/java/**/annotation/*.java` (`0.1.2`).
> Always verify exact package, attribute name, Java type, and default here before writing any annotation.

## Quick Package Import Map (`6` Exact Packages · `60` Annotations)

| Package | Annotations |
| :--- | :--- |
| `io.github.natswarchuan.core.annotation` (54) | `@AutoRestController`, `@ServiceOverride`, `@CustomEndpoint`, `@AutoGet`, `@AutoPost`, `@AutoPut`, `@AutoPatch`, `@AutoDelete`, `@AutoParam`, `@AutoVariable`, `@AutoBody`, `@EnableNestedSubResource`, `@BusinessAction`, `@AutoComponent`, `@AutoService`, `@AutoBean`, `@AutoConfigurationBean`, `@OrderPriority`, `@EntitySecurity`, `@FieldSecurity`, `@StateMachine`, `@HumanPolicy`, `@AuditTrail`, `@MultiTenant`, `@UniqueField`, `@AutoCode`, `@AutoSlug`, `@ComputedField`, `@CustomQuery`, `@SecurityRoleEntity`, `@RoleCode`, `@RoleName`, `@RolePermissions`, `@SecurityPermissionEntity`, `@PermissionCode`, `@PermissionResource`, `@PermissionAction`, `@PermissionFieldMask`, `@SecurityUserRoleEntity`, `@UserRoleSubject`, `@UserRoleCode`, `@UserRoleTenantId`, `@SecurityPolicyEntity`, `@PolicyResource`, `@PolicyAction`, `@PolicyAllowedRoles`, `@PolicyEffect`, `@Idempotent`, `@RateLimit`, `@EntityCircuitBreaker`, `@EntityRetry`, `@AutoCacheable`, `@AutoCacheEvict`, `@TrackExecutionTime` |
| `io.github.natswarchuan.module.cache.http.annotation` (1) | `@HttpCacheable` |
| `io.github.natswarchuan.module.datasource.annotation` (2) | `@TargetDataSource`, `@TargetDatabasePlatform` |
| `io.github.natswarchuan.module.event.annotation` (1) | `@PublishCloudEvent` |
| `io.github.natswarchuan.module.lock.annotation` (1) | `@DistributedLock` |
| `io.github.natswarchuan.module.webhook.annotation` (1) | `@EntityWebhook` |

---

## 1. Routing, Parameters & Escape Hatches (`13`)

### `@AutoRestController` (`io.github.natswarchuan.core.annotation.AutoRestController`, `TYPE`)
Turns an interface extending `AutoApiController<E>` (or composable `AutoReadApi<E>`..`AutoAiApi<E>`) into a JDK Dynamic Proxy exposing up to 40 endpoints (38 visible in Swagger UI). Do not place on non-entity workflows; always set `basePath` on proxy interfaces (`path` is ignored by proxy registrar).

| Attribute | Type | Default | Caveat / Example |
| :--- | :--- | :--- | :--- |
| `path` | `String` | `""` | Ignored on dynamic proxy interfaces; only read on concrete controllers. |
| `basePath` | `String` | `""` | **Always use** on interfaces (`basePath = "/api/v1/storefront-products"`). |
| `entityName` | `String` | `""` | Overrides inferred OpenAPI/Dev Studio entity name. |
| `enabledEndpoints` | `String[]` | `{}` | Allowlist of `AutoApiController` method names (e.g., `{"getPage", "getById"}`). |
| `disabledEndpoints` | `String[]` | `{}` | Denylist evaluated before `enabledEndpoints` (`{"deleteById", "importCsv"}`). |
| `enableNestedSubResources` | `boolean` | `false` | Enables `/{id}/<relation>` navigation when paired with `@EnableNestedSubResource`. |
| `readDto` | `Class<?>` | `Void.class` | DTO projection for `GET` responses; preserves `@FieldSecurity`. |
| `createDto` | `Class<?>` | `Void.class` | Validated `POST` payload contract (requires no-arg ctor or Lombok `@Builder`). |
| `updateDto` | `Class<?>` | `Void.class` | Recommended `PUT`/`PATCH` contract preventing mass assignment of unrestricted fields. |

### `@ServiceOverride` (`io.github.natswarchuan.core.annotation.ServiceOverride`, `TYPE, METHOD`)
Delegates an auto-generated controller method to a Spring bean via cached `MethodHandle`.

| Attribute | Type | Default | Caveat / Example |
| :--- | :--- | :--- | :--- |
| `targetBean` | `Class<?>` | `Void.class` | Target Spring bean class (`OrderPricingHelper.class`); evaluated before `beanName`. |
| `beanName` | `String` | `""` | Spring bean name if `targetBean` is unset; avoid setting conflicting values. |
| `methodName` | `String` | `""` | Exact case-sensitive target method name. |
| `bypassAutoDispatch` | `boolean` | `true` | `true`: target owns full execution/TX; `false`: falls back to built-in CRUD. |

### `@CustomEndpoint` (`io.github.natswarchuan.core.annotation.CustomEndpoint`, `METHOD`)
Mounts domain workflow actions (e.g., `/reserve`, `/checkout-summary`) inside an entity interface. Executes via `invokeProtectedOperation` (`@EntitySecurity` HTTP verb mapping + `@RateLimit` + `@Idempotent` + field masking); place `@Transactional` on the delegated non-final `@Lazy @Service` bean.

| Attribute | Type | Default | Caveat / Example |
| :--- | :--- | :--- | :--- |
| `path` | `String` | `""` | Sub-route appended to controller `basePath` (`"/reserve"`). |
| `httpMethod` | `String` | `"GET"` | HTTP verb (`"GET"`, `"POST"`, `"PUT"`, `"PATCH"`, `"DELETE"`). |
| `delegateBean` | `String` | `""` | Spring bean name (`ObjectProvider`-safe lazy dispatch recommended). |
| `delegateMethod` | `String` | `""` | Exact case-sensitive method name on `delegateBean`. |
| `summary` | `String` | `""` | OpenAPI operation summary. |
| `description` | `String` | `""` | OpenAPI operation description. |

### Pure-Java HTTP Verb & Parameter Binding Annotations (`9`)
Use inside pure-Java controller interfaces instead of `org.springframework.web.bind.annotation.*`:

| Annotation | Package / Target | Attributes & Defaults | Critical Caveat (`0.1.2`) |
| :--- | :--- | :--- | :--- |
| `@AutoGet` | `core.annotation` (`METHOD`) | `value=""`, `produces={}` | Safe read-only GET mapping. |
| `@AutoPost` | `core.annotation` (`METHOD`) | `value=""`, `consumes={}`, `produces={}` | Non-idempotent POST route. |
| `@AutoPut` | `core.annotation` (`METHOD`) | `value=""`, `consumes={}`, `produces={}` | Full replacement PUT route. |
| `@AutoPatch` | `core.annotation` (`METHOD`) | `value=""`, `consumes={}`, `produces={}` | Partial PATCH update route. |
| `@AutoDelete` | `core.annotation` (`METHOD`) | `value=""` | Deletion route (subject to `@StateMachine.deletableStates`). |
| `@AutoParam` | `core.annotation` (`PARAMETER`) | `value=""`, `name=""`, **`required=true`**, `defaultValue="<NONE>"` | **Always set `required = false`** for optional query params (`timestamp`, `folder`, filters) or omitted params return `400` (`InvalidParameterException`). |
| `@AutoVariable` | `core.annotation` (`PARAMETER`) | `value=""`, `name=""`, `required=true` | Binds URI path template variables (`/{id}`). |
| `@AutoBody` | `core.annotation` (`PARAMETER`) | `required=true` | JSON request body deserialization + Jakarta `@Valid`. |
| `@EnableNestedSubResource` | `core.annotation` (`TYPE, METHOD`) | `targetEntities={}`, `allowedRelationships={}` | Explicit allowlist required before exposing nested sub-resource traversal. |

---

## 2. Security, RBAC, Ownership & Multi-Tenancy (`4`)

### `@EntitySecurity` (`io.github.natswarchuan.core.annotation.EntitySecurity`, `TYPE`)
Declarative RBAC, resource ownership, and permission guard enforced across REST, GraphQL, WebSocket, and webhooks. Unannotated entities are **denied fail-closed** when `default-deny-unannotated-entities: true`.

| Attribute | Type | Default | Caveat / Example |
| :--- | :--- | :--- | :--- |
| `readRoles` | `String[]` | `{}` | Authorities allowed for `GET`/`HEAD` (`{"ROLE_USER", "ROLE_ADMIN"}`). |
| `writeRoles` | `String[]` | `{}` | Authorities allowed for `POST`/`PUT`/`PATCH` (`{"ROLE_ADMIN"}`). |
| `deleteRoles` | `String[]` | `{}` | Authorities allowed for `DELETE`. |
| `permitAll` | `boolean` | `false` | Allows unauthenticated reads ONLY; avoid on sensitive entities. |
| `ownerField` | `String` | `""` | Entity property storing principal owner (`"createdBy"`); enforces row-level ownership. Anonymous principals fail closed (`401`). |
| `bypassOwnerRoles` | `String[]` | `{"ROLE_ADMIN", "ROLE_SUPER_ADMIN"}` | Roles bypassing `ownerField` ownership filtering. |
| `permissions` | `String[]` | `{}` | Fine-grained permission codes matched alongside Dynamic DB-RBAC. |

### `@FieldSecurity` (`io.github.natswarchuan.core.annotation.FieldSecurity`, `FIELD`)
Protects sensitive fields during serialization AND in `0.1.2` masks detached payload copies (`FieldSecurityMaskingHelper.maskBroadcastDetachedCopy`) before WebSocket STOMP broadcasts or `@EntityWebhook` deliveries.

| Attribute | Type | Default | Caveat / Example |
| :--- | :--- | :--- | :--- |
| `viewRoles` | `String[]` | `{}` | Roles permitted to read the unmasked value (`{"ROLE_ADMIN", "ROLE_SUPER_ADMIN"}`). |
| `maskPattern` | `String` | `"******"` | Replacement string when caller lacks `viewRoles` (String fields). |
| `nullifyInsteadOfMask` | `boolean` | `false` | **Required `true`** on numeric/date/UUID fields (`BigDecimal`, `Instant`) so masking emits `null` rather than throwing type coercion errors. |

### `@MultiTenant` (`io.github.natswarchuan.core.annotation.MultiTenant`, `TYPE`)
Binds tenant column equality (`X-Tenant-ID` / `TenantContextHolder`). In `0.1.2`, when `app.framework.security.require-jwt-tenant-claim: true`, non-bypass callers MUST present a `tenantId` JWT claim matching `X-Tenant-ID`.

| Attribute | Type | Default | Caveat / Example |
| :--- | :--- | :--- | :--- |
| `tenantField` | `String` | `"tenantId"` | JPA field name holding tenant ID (`"merchantTenantId"`). |
| `bypassTenantRoles` | `String[]` | `{"ROLE_SUPER_ADMIN"}` | Cross-tenant admin roles allowed to specify arbitrary `X-Tenant-ID`. |

### `@HumanPolicy` (`io.github.natswarchuan.core.annotation.HumanPolicy`, `TYPE`)
Declarative natural-language lifecycle/security/masking DSL parsed via `HumanPolicyProperties`.

| Attribute | Type | Default | Caveat / Example |
| :--- | :--- | :--- | :--- |
| `lifecycle` | `String` | `""` | Transition rule DSL expression. |
| `security` | `String` | `""` | Role access policy DSL expression. |
| `masking` | `String` | `""` | Field masking DSL expression. |
| `stateField` | `String` | `""` | Target lifecycle field name override. |

---

## 3. Dynamic Database-Driven RBAC (`14` Annotations — `core.annotation`)

Fail-fast duplicate checks (`DatabaseRbacFailFastValidatorUtil`) prohibit declaring the same marker twice on one entity. Annotate ALL 4 entities with `@EntitySecurity(writeRoles={"ROLE_SUPER_ADMIN"}, deleteRoles={"ROLE_SUPER_ADMIN"})`.

| Category | Entity / Field Annotations & Attributes |
| :--- | :--- |
| **Role Entity** | `@SecurityRoleEntity(cacheTtlSeconds=60L)` (`TYPE`) + markers (`FIELD`): `@RoleCode`, `@RoleName`, `@RolePermissions` |
| **Permission Entity** | `@SecurityPermissionEntity(cacheTtlSeconds=60L)` (`TYPE`) + markers (`FIELD`): `@PermissionCode`, `@PermissionResource`, `@PermissionAction`, `@PermissionFieldMask` |
| **User-Role Assignment** | `@SecurityUserRoleEntity(enabled=true)` (`TYPE`) + markers (`FIELD`): `@UserRoleSubject`, `@UserRoleCode`, `@UserRoleTenantId` |
| **Access Policy (`DENY > ALLOW`)** | `@SecurityPolicyEntity(priority=100)` (`TYPE`) + markers (`FIELD`): `@PolicyResource`, `@PolicyAction`, `@PolicyAllowedRoles`, `@PolicyEffect` |

---

## 4. State Machine, Business Actions, Auditing & Custom Queries (`4`)

### `@StateMachine` (`io.github.natswarchuan.core.annotation.StateMachine`, `FIELD`)
Always use **colon syntax** (`"DRAFT:PENDING_PAYMENT,CANCELLED"`), never `"->"`. Invoke via `POST /api/v1/{entity}/{id}/transition?targetState=...`; illegal jumps and non-deletable deletes throw `422 Unprocessable Entity`.

| Attribute | Type | Default | Caveat / Example |
| :--- | :--- | :--- | :--- |
| `initial` | `String` | `"ACTIVE"` | Enforced on entity creation (`"DRAFT"`). |
| `transitions` | `String[]` | `{}` | `"SOURCE:TARGET1,TARGET2"` adjacency rules. |
| `deletableStates` | `String[]` | `{}` | Only states listed here allow `DELETE`; when non-empty, others return `422`. |

### `@BusinessAction` (`io.github.natswarchuan.core.annotation.BusinessAction`, `METHOD`)
| Attribute | Type | Default | Caveat / Example |
| :--- | :--- | :--- | :--- |
| `targetStateField` | `String` | `""` | Entity field to transition. |
| `targetStateValue` | `String` | `""` | Destination state literal. |
| `adjustNumericField` | `String` | `""` | Numeric field to increment/decrement. |
| `deltaParamIndex` | `int` | `-1` | 0-based method argument index holding numeric delta. |
| `fixedDelta` | `String` | `""` | Constant BigDecimal/numeric delta string. |
| `entityMethod` | `String` | `""` | Zero-arg or payload method on `@Entity` invoked inside write transaction. |

### `@AuditTrail` (`TYPE`) & `@CustomQuery` (`METHOD`)
| Annotation | Attributes & Defaults | Caveat / Example |
| :--- | :--- | :--- |
| `@AuditTrail` | `category=""`, `recordFieldDiffs=true` | Enables `/api/v1/system/time-travel/{Entity}/{id}` snapshots; mark `timestamp` param optional. |
| `@CustomQuery` | `value=""`, `nativeQuery=true`, `resultClass=Void.class`, `sqlProvider=Void.class`, `providerMethod=""`, `modifying=false` | Custom JPQL/SQL or provider class method; never bypass `@MultiTenant`/`@EntitySecurity`. |

---

## 5. Data Generation, Persistence & Computed Fields (`4` — `core.annotation`)

Never use `@Data` on JPA entities (`@Getter @Setter @SuperBuilder @NoArgsConstructor @AllArgsConstructor @EqualsAndHashCode(callSuper = true)` with `BaseAuditEntity`). Never invent `@SoftDelete` (`BaseAuditEntity` already provides `id`, `deleted`, `version`, `createdAt`, `updatedAt`, `createdBy`, `updatedBy`).

| Annotation | Target | Attributes & Defaults | Caveat / Example |
| :--- | :--- | :--- | :--- |
| `@AutoCode` | `FIELD` | `prefix` (**required**, no default) | Generates deterministic domain code (`@AutoCode(prefix = "NVM-")`). |
| `@AutoSlug` | `FIELD` | `sourceField` (**required**, no default) | Derives URL-safe slug from named source field (`"name"` or `"title"`). |
| `@UniqueField` | `FIELD` | *(marker, no attributes)* | Pre-write DB uniqueness check throwing `409 Conflict`. |
| `@ComputedField` | `FIELD` | `operation="MULTIPLY"`, `sourceFields={}`, `collectionField=""`, `itemField=""`, `subtractField=""`, `addField=""` | Protected against client mass-assignment via `EntityPropertyGuardUtil`. |

---

## 6. Resilience, Caching, Multi-Datasource, Events & Webhooks (`10`)

- **Bean Ordering Rule:** All AOP-intercepted consumer `@Service` classes (`@DistributedLock`, `@AutoCacheable`, `@AutoCacheEvict`, `@TargetDataSource`) MUST be **non-final**, annotated **`@Lazy`**, and injected via `ObjectProvider<T>` or `@Lazy` in callers.
- **Single-JVM Note:** Built-in `@DistributedLock`, `@RateLimit`, and `@Idempotent` default to in-memory Caffeine (`Single-JVM`); register Redis/DB `DistributedLockProvider`, `IdempotencyStoreProvider`, and `RateLimiterProvider` SPI `@Bean`s for multi-pod clusters.

| Annotation | Package & Target | Exact Attributes & Defaults | `0.1.2` Behavioral Notes |
| :--- | :--- | :--- | :--- |
| `@Idempotent` | `core.annotation` (`TYPE, METHOD`) | `headerName="X-Idempotency-Key"`, `ttlSeconds=300L` | Accepts standard **`Idempotency-Key`** (`HttpHeaderConstant.HEADER_IDEMPOTENCY_KEY`) and `"X-Idempotency-Key"`; rejects mismatched conflicting dual headers; first call creates (`201`/`200`), replay returns `409` or cached payload. |
| `@RateLimit` | `core.annotation` (`TYPE, METHOD`) | `requests=60`, `windowSeconds=60`, `partitionKey="IP"` | `partitionKey`: `"IP"`, `"USER"`, `"TENANT"`, `"GLOBAL"`, or SpEL `#arg`; respects `trust-forwarded-headers` before trusting `X-Forwarded-For`; returns `429` + `Retry-After`. |
| `@EntityCircuitBreaker` | `core.annotation` (`TYPE, METHOD`) | `name=""`, `failureRateThreshold=50.0f`, `waitDurationInOpenStateSeconds=10`, `slidingWindowSize=20`, `permittedNumberOfCallsInHalfOpenState=5` | 4xx `BaseBusinessException` instances do NOT trip the Resilience4j breaker. |
| `@EntityRetry` | `core.annotation` (`TYPE, METHOD`) | `name=""`, `maxAttempts=3`, `waitDurationMs=500L`, `backoffMultiplier=2.0d` | Immediately rethrows 4xx `BaseBusinessException` without retry exhaustion wrapping. |
| `@AutoCacheable` | `core.annotation` (`TYPE, METHOD`) | `value={}`, `key=""` | **`0.1.2` Dynamic Cache Regions:** `CaffeineCacheManager()` / `ConcurrentMapCacheManager()` use zero-arg constructors so arbitrary region names (`"novaCategorySalesAnalytics"`) resolve dynamically. |
| `@AutoCacheEvict` | `core.annotation` (`METHOD`) | `value={}`, `key=""`, `allEntries=false` | Evicts across L1/L2 tiers (`SpringCacheManagerBridge`); supports `allEntries = true`. |
| `@HttpCacheable` | `module.cache.http.annotation` (`TYPE, METHOD`) | `maxAgeSeconds=60`, `isPrivate=false`, `mustRevalidate=true`, `generateETag=true` | Emits deterministic `ETag` (ignoring random `traceId`/`timestamp`) + `Cache-Control` + `304 Not Modified`. |
| `@TargetDataSource` | `module.datasource.annotation` (`TYPE, METHOD`) | `value="PRIMARY"` | Switches `DynamicRoutingDataSource` key (`"PRIMARY"`, `"REPLICA"`) and restores thread-local stack cleanly. |
| `@TargetDatabasePlatform` | `module.datasource.annotation` (`TYPE, METHOD`) | `platform="H2"`, `cluster="PRIMARY"`, `readOnly=false` | Declares target platform/cluster telemetry & read-only routing hint. |
| `@DistributedLock` | `module.lock.annotation` (`METHOD`) | `key=""`, `waitTimeMs=3000L`, `leaseTimeMs=5000L` | Mutex guarded by `AtomicInteger` active ref-count (`DistributedLockManagerHelper`). |
| `@PublishCloudEvent` | `module.event.annotation` (`TYPE, METHOD`) | `eventType=""`, `source=""`, `publishOnCreate=true`, `publishOnUpdate=true`, `publishOnDelete=true` | Emits CNCF CloudEvents v1.0 envelope to registered `OutboxEventDispatcherProvider`. |
| `@EntityWebhook` | `module.webhook.annotation` (`TYPE`) | `events={"CREATED","UPDATED","DELETED","STATE_CHANGED"}`, `secretHeader="X-Webhook-Signature"`, `includeFullPayload=true` | **`0.1.2` Hardened:** Filters events against `events()`, strips `data` when `includeFullPayload=false`, signs HMAC header using `secretHeader()`, masks `@FieldSecurity` fields on detached copies, and enforces SSRF guard (`WebhookSsrfGuardUtil`). |

---

## 7. Pure-Java DI, Configuration & Observability (`6` — `core.annotation`)

Used inside pure-Java framework extensions and framework modules declaring zero compile-time `org.springframework.*` imports:

| Annotation | Target | Attributes & Defaults | Purpose |
| :--- | :--- | :--- | :--- |
| `@AutoComponent` | `TYPE` | `value=""` | Registers component without `@Component`. |
| `@AutoService` | `TYPE` | `value=""` | Registers business service bean without `@Service`. |
| `@AutoBean` | `METHOD` | `value={}`, `targetTypeName=""`, `primary=false` | Declares factory bean inside `@AutoConfigurationBean`. |
| `@AutoConfigurationBean` | `TYPE` | `value=""`, `prefix=""` | Pure-Java configuration class registered at bootstrap. |
| `@OrderPriority` | `TYPE, METHOD` | `value=Integer.MAX_VALUE` | Bean registration priority (`@Order` equivalent). |
| `@TrackExecutionTime` | `TYPE, METHOD` | `warningThresholdMs=500L` | Logs structured slow-call warning telemetry beyond threshold. |

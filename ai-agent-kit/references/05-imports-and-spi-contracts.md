# Spring-NWVMC (`0.1.2`) — Exact Non-Annotation Class, Constant & SPI Imports

> **Zero `javap` Guarantee:** Every import path, method signature, and constant below is verified 1:1 against `io.github.natswarchuan:spring-nwvmc:0.1.2` (optional JitPack mirror `v0.1.2`) and `controller-to-api-framework/`.
> Use this table whenever writing consumer entities, controllers, helpers, services, exceptions, customizers, or tests — never guess package names.

---

## 1. Base Entity, Controllers & Response Envelope

| Class / Interface | Exact Import | Key Methods / Signature |
| :--- | :--- | :--- |
| `BaseAuditEntity` | `io.github.natswarchuan.common.entity.BaseAuditEntity` | UUIDv7 `id`, `createdAt`, `updatedAt`, `createdBy`, `updatedBy`, `deleted`, `@Version version` |
| `ApiResponse<T>` | `io.github.natswarchuan.common.response.ApiResponse` | `ApiResponse.success(T data)`, `ApiResponse.<T>builder().code(...).message(...).data(...).build()` |
| `AutoApiController<E>` | `io.github.natswarchuan.core.controller.AutoApiController` | Master interface exposing all 40 contracts |
| `AutoReadApi<E>` | `io.github.natswarchuan.core.controller.AutoReadApi` | 5 read routes (`/`, `/all`, `/count`, `/exists`, `/{id}`) |
| `AutoKeysetApi<E>` | `io.github.natswarchuan.core.controller.AutoKeysetApi` | `GET /keyset` O(1) cursor pagination |
| `AutoAnalyticsApi<E>` | `io.github.natswarchuan.core.controller.AutoAnalyticsApi` | `/aggregate`, `/distinct`, `/top`, `/group-by` |
| `AutoSchemaApi<E>` | `io.github.natswarchuan.core.controller.AutoSchemaApi` | `/metadata`, `/schema/{json,typescript,zod,client}` |
| `AutoApiReadController<E>` | `io.github.natswarchuan.core.controller.AutoApiReadController` | Composite of the 4 read interfaces (15 routes) |
| `AutoWriteApi<E>` | `io.github.natswarchuan.core.controller.AutoWriteApi` | 6 single-record mutations: `POST /`, `/upsert`, `PUT /{id}`, `PATCH /{id}`, `DELETE /{id}`, `POST /{id}/restore` |
| `AutoBatchApi<E>` | `io.github.natswarchuan.core.controller.AutoBatchApi` | 4 bulk routes: `POST /batch`, `POST /upsert-batch`, `POST /batch-chunked`, `PATCH /batch-update` |
| `AutoExportImportApi<E>` | `io.github.natswarchuan.core.controller.AutoExportImportApi` | `/export/{csv,jsonl}`, `/import/{csv,jsonl}` |
| `AutoWorkflowApi<E>` | `io.github.natswarchuan.core.controller.AutoWorkflowApi` | 9 workflow routes: `/{id}/transition`, `/{id}/clone`, `/{id}/increment`, `/{id}/patch-rfc6902`, `/{id}/diff`, `/human-policy`, `/health`, `/events` (`@Hidden`), `/{id}/**` |
| `AutoAiApi<E>` | `io.github.natswarchuan.core.controller.AutoAiApi` | `GET /ai/context`, `POST /ai/query` |
| `AutoApiEnterpriseController<E>` | `io.github.natswarchuan.core.controller.AutoApiEnterpriseController` | Composite of `AutoWorkflowApi` + `AutoAiApi` (11 routes) |

---

## 2. Exceptions, HTTP Status & UUIDv7 Utility

| Class | Exact Import | Key Constructor / Methods |
| :--- | :--- | :--- |
| `BaseBusinessException` | `io.github.natswarchuan.exception.BaseBusinessException` | `super(StandardHttpStatus status, String errorCode, String message)` |
| `StandardHttpStatus` | `io.github.natswarchuan.common.constant.StandardHttpStatus` | `BAD_REQUEST`, `UNAUTHORIZED`, `FORBIDDEN`, `NOT_FOUND`, `CONFLICT`, `UNPROCESSABLE_ENTITY`, `TOO_MANY_REQUESTS`, `INTERNAL_SERVER_ERROR`, `NOT_MODIFIED` (`.value()` / `.getCode()`) |
| `UuidUtil` | `io.github.natswarchuan.common.util.UuidUtil` | `UuidUtil.generateUuidV7()` (RFC 9562 time-ordered UUIDv7; NEVER use `UUID.randomUUID()`) |

---

## 3. Framework Constants (Zero Magic Strings)

| Constant Class | Exact Import | Frequently Used Constants |
| :--- | :--- | :--- |
| `RoleConstant` | `io.github.natswarchuan.common.constant.RoleConstant` | `ROLE_USER`, `ROLE_ADMIN`, `ROLE_SUPER_ADMIN` |
| `HttpHeaderConstant` | `io.github.natswarchuan.common.constant.HttpHeaderConstant` | `HEADER_AUTHORIZATION`, **`HEADER_IDEMPOTENCY_KEY`** (`"Idempotency-Key"`, preferred standard), `HEADER_X_IDEMPOTENCY_KEY` (`"X-Idempotency-Key"`, SPA alias), `HEADER_TENANT_ID` (`"X-Tenant-ID"`), **`HEADER_TRACE_ID`** (`"X-Request-ID"`) |
| `AopConstant` | `io.github.natswarchuan.common.constant.AopConstant` | `HEADER_IDEMPOTENCY_KEY` (`"X-Idempotency-Key"`), `SECONDS_PER_DAY` (`86400L`), `DEFAULT_IDEMPOTENCY_TTL_SECONDS` (`300L`) |
| `AspectOrderConstant` | `io.github.natswarchuan.common.constant.AspectOrderConstant` | `ORDER_DATASOURCE_ROUTING` (`HIGHEST_PRECEDENCE + 100`), `ORDER_DISTRIBUTED_LOCK` (`+110`), `ORDER_IDEMPOTENCY` (`+120`), `ORDER_AUTO_CACHE` (`+130`), `ORDER_EXECUTION_PROFILING` (`+140`) |
| `EventConstant` | `io.github.natswarchuan.common.constant.EventConstant` | `EVENT_TYPE_CREATED` (`"ENTITY_CREATED"`), `EVENT_TYPE_UPDATED` (`"ENTITY_UPDATED"`), `EVENT_TYPE_DELETED` (`"ENTITY_DELETED"`), `EVENT_TYPE_STATE_CHANGED` (`"ENTITY_STATE_CHANGED"`) |
| `SecurityConstant` | `io.github.natswarchuan.common.constant.SecurityConstant` | `READ_OPERATIONS` (fallback read method-name set when HTTP mapping annotations are absent; annotated `@AutoGet`/`@CustomEndpoint(httpMethod="GET")` resolve by verb first) |
| `DataSourceConstant` | `io.github.natswarchuan.module.datasource.constant.DataSourceConstant` | `DATASOURCE_PRIMARY` (`"PRIMARY"`), `DATASOURCE_REPLICA` (`"REPLICA"`) |
| `DatabasePlatformConstant` | `io.github.natswarchuan.module.datasource.constant.DatabasePlatformConstant` | `CLUSTER_PRIMARY`, `CLUSTER_REPLICA`, `PLATFORM_H2`, `PLATFORM_POSTGRESQL`, `PLATFORM_MYSQL` |

---

## 4. Framework `@AutoComponent` Helpers & Services (ALWAYS Inject via `ObjectProvider<T>`)

> **CRITICAL:** In consumer `@Component` / `@Service` / `@SpringBootTest` classes, inject these via `org.springframework.beans.factory.ObjectProvider<T>` and resolve with `.getObject()` (or `.getIfAvailable()`) at runtime.

| Class | Exact Import | Verified Method Signatures |
| :--- | :--- | :--- |
| `JwtTokenService` | `io.github.natswarchuan.module.security.service.JwtTokenService` | **`generateToken(String username, String userId, Set<String> roles)`** — **WARNING: `username` is FIRST, `userId` is SECOND!** |
| `DynamicEntityCrudService` | `io.github.natswarchuan.core.service.DynamicEntityCrudService` | Dynamic JPA CRUD engine backing all `@AutoRestController` proxies |
| `HttpCacheEvaluatorHelper` | `io.github.natswarchuan.module.cache.http.helper.HttpCacheEvaluatorHelper` | `computePayloadHash(Object dto)`, `buildCacheControlDirective(HttpCacheable)`, `isIfNoneMatchMatching(String ifNoneMatch, String eTag)` |
| `DynamicEntityAiMetadataProviderHelper` | `io.github.natswarchuan.module.ai.helper.DynamicEntityAiMetadataProviderHelper` | `generateSystemContextPrompt(Class<?> entityClass)` |
| `AiNaturalLanguageQueryParserHelper` | `io.github.natswarchuan.module.ai.helper.AiNaturalLanguageQueryParserHelper` | `executeNaturalLanguageQuery(Class<E> entityClass, AiQueryRequestDto request)` |
| `ThirdPartyRestClientHelper` | `io.github.natswarchuan.module.integration.helper.ThirdPartyRestClientHelper` | `executeOutboundCall(ThirdPartyCallRequestDto request)` → `ThirdPartyCallResponseDto` (auto-propagates `X-Request-ID` & W3C `traceparent`) |
| `WebhookDispatcherHelper` | `io.github.natswarchuan.module.webhook.helper.WebhookDispatcherHelper` | `registerSubscription(WebhookSubscriptionDto subscription)`, `dispatchToSubscribers(...)`, `getDeliveryAuditHistory()` |
| `MultiPlatformDataSourceRegistryHelper` | `io.github.natswarchuan.module.datasource.helper.MultiPlatformDataSourceRegistryHelper` | `registerCluster(String clusterName, DataSource ds, String platform, boolean readOnly)` |

---

## 5. Datasource Routing, Outbox Events, AI, Integration & Webhook DTOs

| Class / Interface | Exact Import | Purpose |
| :--- | :--- | :--- |
| `DynamicRoutingDataSource` | `io.github.natswarchuan.module.datasource.routing.DynamicRoutingDataSource` | `registerDataSourceEntry(String key, DataSource ds)` + `setDefaultTargetDataSource(DataSource ds)` |
| `DataSourceContextHolder` | `io.github.natswarchuan.module.datasource.context.DataSourceContextHolder` | `getDataSourceKey()`, `setDataSourceKey(String key)`, `isReplica()`, `clear()` |
| `OutboxEvent` | `io.github.natswarchuan.module.event.OutboxEvent` | Committed outbox event (`getAggregateType()`, `getAggregateId()`, `getEventType()`, `getStatus()`, `getPayload()`, `getTraceId()`) |
| `OutboxEventDispatcherProvider` | `io.github.natswarchuan.module.event.provider.OutboxEventDispatcherProvider` | Active Runtime SPI (`@Component`): `boolean dispatch(OutboxEvent event, Map<String, String> headers) throws Exception` |
| `DistributedLockProvider` | `io.github.natswarchuan.module.lock.provider.DistributedLockProvider` | Active Runtime SPI (`@Component`) to plug in Redis / Redisson / JDBC locks (multi-pod required!) |
| `IdempotencyStoreProvider` | `io.github.natswarchuan.module.idempotent.provider.IdempotencyStoreProvider` | Active Runtime SPI (`@Component`) to plug in Redis / DB idempotency storage (multi-pod required!) |
| `WebhookHttpTransportProvider` | `io.github.natswarchuan.module.webhook.provider.WebhookHttpTransportProvider` | Active Runtime SPI (`@Component`): `WebhookDeliveryReceiptDto dispatchPost(WebhookDispatchRequestDto request)` (default: `JavaHttpClientWebhookTransportProvider` + `WebhookSsrfGuardUtil`) |
| `WebhookDispatchRequestDto` | `io.github.natswarchuan.module.webhook.dto.WebhookDispatchRequestDto` | Outbound payload container passed to `WebhookHttpTransportProvider.dispatchPost(...)` (`deliveryId`, `endpointUrl`, `eventAction`, `timestamp`, `serializedJson`, `signature`, `startTimeMs`) |
| `WebhookDeliveryReceiptDto` | `io.github.natswarchuan.module.webhook.dto.WebhookDeliveryReceiptDto` | Delivery receipt returned by `WebhookHttpTransportProvider.dispatchPost(...)` (`deliveryId`, `endpointUrl`, `status`, `httpStatusCode`, `latencyMs`, `attemptCount`, `errorMessage`, `completedAt`) |
| `WebhookSsrfGuardUtil` | `io.github.natswarchuan.module.webhook.util.WebhookSsrfGuardUtil` | `validateRegistrationEndpoint(url, allowLoopback)`, `assertDispatchSafe(url, allowLoopback)` |
| `RateLimiterProvider` | `io.github.natswarchuan.core.provider.RateLimiterProvider` | Active Runtime SPI (`@Component`): `int checkAndConsume(String partitionKey, int maxRequests, int windowSeconds)`, `void resetKey(String partitionKey)` (supersedes default `DeclarativeRateLimiterHelper`) |
| `AiQueryRequestDto` | `io.github.natswarchuan.common.dto.AiQueryRequestDto` | Builder: `.prompt(...)`, `.page(0)`, `.size(10)`, `.sort(...)`, `.dir("asc")` |
| `AiQueryExecutionResultDto<E>` | `io.github.natswarchuan.common.dto.AiQueryExecutionResultDto` | Result wrapper returned by `AiNaturalLanguageQueryParserHelper` |
| `ThirdPartyCallRequestDto` | `io.github.natswarchuan.module.integration.dto.ThirdPartyCallRequestDto` | Builder: `.serviceName(...)`, `.targetUrl(...)`, `.httpMethod("GET"/"POST")`, `.headers(...)`, `.payload(...)` |
| `ThirdPartyCallResponseDto` | `io.github.natswarchuan.module.integration.dto.ThirdPartyCallResponseDto` | `.getServiceName()`, `.getStatusCode()`, `.getResponseBody()`, `.getResponseHeaders()`, `.getExecutionTimeMs()` |
| `WebhookSubscriptionDto` | `io.github.natswarchuan.module.webhook.dto.WebhookSubscriptionDto` | Builder: `.subscriptionId(...)`, `.endpointUrl(...)`, `.secretKey(...)`, `.targetEntity(...)`, `.subscribedEvents(...)`, `.active(true)` |

---

## 6. Extension Customizer SPIs (`8` Interfaces — Active Runtime vs Metadata/Telemetry Hooks)

All 8 non-invasive customizer interfaces use Java `default` methods under `io.github.natswarchuan.customization.customizer.*`:

### Active Runtime Security Interceptor (Invoked on Boot & Every Request in `0.1.2`)
- **`io.github.natswarchuan.customization.customizer.SecurityIdentityCustomizer`** — Active runtime hook wired into `SecurityFilterChainBridge` (applied strictly before `anyRequest()` in `0.1.2`), `PureJavaSecurityFilterBridge`, and `SecurityAuthorityDecisionHelper` (`customizeSecurityFilterChain`, `augmentSubjectAuthorities`, `evaluateCustomAuthorization` ABAC voting, and JWT `tenantId` vs `X-Tenant-ID` verification).

### Metadata / Telemetry Registration Hooks (`GET /api/v1/system/customizers` & `StorageCustomizerRegistryHelper`)
> **Honesty Note (`0.1.2`):** The 7 customizers below register context descriptors (`*CustomizerContextDto`) indexed for platform telemetry and extension metadata; they do **not** intercept live JPA, Resilience4j, or STOMP request pipelines in `0.1.2` (use `@ServiceOverride`, `@CustomEndpoint`, `OutboxEventDispatcherProvider`, `WebhookHttpTransportProvider`, `DistributedLockProvider`, or `IdempotencyStoreProvider` for live request/event interception):
- `io.github.natswarchuan.customization.customizer.SpringCoreCustomizer`
- `io.github.natswarchuan.customization.customizer.PlatformAiCustomizer`
- `io.github.natswarchuan.customization.customizer.DataAccessCustomizer`
- `io.github.natswarchuan.customization.customizer.SpringCloudCustomizer`
- `io.github.natswarchuan.customization.customizer.MessagingIntegrationCustomizer`
- `io.github.natswarchuan.customization.customizer.ArchitectureExtensionCustomizer`
- `io.github.natswarchuan.customization.customizer.StorageCustomizer`

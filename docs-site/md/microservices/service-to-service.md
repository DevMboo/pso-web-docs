# Service-to-service communication

> What PSO provides for calls between services - the gateway path, the Spring HTTP client with TLS and mTLS, events - and what you decide yourself, with the safety rules each path enforces.

> Status: PARTIALLY implemented — read the limitations.

> [!STATUS]
> Gateway forwarding, synchronous clients in every runtime and Dispatch events are implemented and verified.
>
> **Not implemented:** a circuit breaker (neither in the orchestrator's upstream calls nor in `PsoHttpClient`), retries in the orchestrator's upstream calls (`PsoHttpClient` retries idempotent requests), and a client generated from another service's contract (`pso make:client` writes the skeleton; you write the DTOs).
>
> **By design:** a service mesh. TLS and mutual TLS between services are configuration, with certificates from the [infrastructure engine](infrastructure/security-and-certificates.md) or your own authority.

There are three ways for work to cross a service boundary. They have different guarantees; choosing among them is a design decision ([HTTP or Dispatch?](decisions/http-or-dispatch.md)).

| Path | Direction | Use for | Guarantees |
|---|---|---|---|
| **Gateway forward** | client to orchestrator to service | requests that start at a user | route policy, JWT checked at the gateway and again in the service, rate limits, correlation id |
| **Spring `PsoHttpClient`** | service to service, synchronous | a service needs another service's answer | declared destinations only, strict URL rules, no redirects, optional TLS/mTLS, bounded retries, correlation propagation |
| **Dispatch events** | service to any number of services, asynchronous | announcing facts | at-least-once delivery, retries, dead letters, optional transactional outbox ([Dispatch](dispatch/overview.md)) |

**Distributed communication.** One public entry point. Services are declared, never discovered by scanning, and discovery never grants authorization.

1. **Client** (browser, app, API consumer): Talks only to the orchestrator. Services are not published outside the private network.
2. **PSO orchestrator** (Node.js + TypeScript): Validates tokens, applies route policy, then forwards the request with hygienic headers (spoofed x-pso-* headers dropped, Authorization forwarded only on guarded routes, timeouts and body limits).
3. **Users service** (Spring Boot): Example service. It validates the JWT itself, so bypassing the orchestrator gains nothing, and enforces scopes with method security.
4. **Orders service** (Spring Boot): Example service with its own database; services never share a database by default. Declared in pso.workspace.json with a port and dependencies.
5. **Notifications service** (Spring Boot): Example consumer. Event-driven delivery between services is part of the optional dispatch subsystem (Redis Streams, RabbitMQ or Kafka), installed with `pso dispatch:install`.
## 1. Through the orchestrator

The orchestrator forwards a request with a verified bearer token (only on guarded routes, and only under the upstream's policy); the service validates it again. This is the default path for anything that originates from a user request, because route policy and token validation apply. [Upstream clients](orchestrator/upstream-clients.md) explains the forwarding rules, including what is stripped (`x-pso-*`, `x-forwarded-for`, a client-supplied `x-correlation-id`).

## 2. Direct calls from a service

Each runtime's kit has the client that calls another service **by its declared name** (never by an address you write):

```java tech="spring"
// PsoHttpClient, starter pso-http-spring-boot-starter
return http.get("customers", "/customers/{id}", CustomerDto.class, id);
```

```csharp tech="dotnet"
// IPsoServiceClient, registered by the PSO SDK
var customer = await services.GetAsync<CustomerDto>("customers", $"/customers/{Uri.EscapeDataString(id)}", ct);
```

```php tech="laravel"
// Pso\Laravel\ServiceClient, from the container
$customer = app(\Pso\Laravel\ServiceClient::class)->get('customers', '/customers/' . rawurlencode($id));
```

```python tech="fastapi"
# pso.http.ServiceClient, in a router: client = Depends(pso.get_client)
customer = await client.get("customers", f"/customers/{quote(customer_id)}")
```

```python tech="django"
# pso.http.SyncServiceClient over the service's settings (pso_django.apps.service())
from pso.http import SyncServiceClient
from pso_django.apps import service

customer = SyncServiceClient(service().settings).request("customers", "GET", f"/customers/{quote(customer_id)}").json()
```

The first argument must be a declared service (`pso.http.client.services` in Spring Boot, `PSO_UPSTREAM_<NAME>` in the native runtimes); anything else is refused before any network I/O. Redirects are never followed; plain `http` to a non-loopback host is refused unless explicitly allowed; the caller's bearer token is forwarded only to services configured with `forward-bearer: true`, and only when the audience matches. Full reference: [Spring HTTP client](spring/http-client.md).

For back-channel calls that are not on behalf of a user, give the caller its **own** credentials (a service identity: a client certificate with mTLS, or its own token with a dedicated audience and scopes) and let the callee validate it like any other. Do not rely on network location for trust ([service identity](security/service-identity.md)).

## 3. Events

When the caller does not need an answer, publish an event. The consumer is invisible to the publisher, and the broker absorbs downtime. The cost is at-least-once delivery: consumers must be idempotent.

## Making the dependency visible

A call between services is a dependency; record it:

- `pso services:register ... --depends-on` (or `dependsOn` in `pso.workspace.json`) records start-up order.
- Describe the operation in a [service contract](microservices/service-contracts.md).
- Declare event types with their producers and consumers ([event declarations](dispatch/contracts.md)); `pso dispatch:graph` shows the topology.

## What is not provided

- A generated client for another service's API (you write the DTOs and call `PsoHttpClient`).
- A circuit breaker. The client has timeouts and bounded retries (idempotent methods only by default), not a breaker.
- A service mesh. TLS and mTLS between services are available as configuration; certificate issuance and distribution are yours.

## Common mistakes

- Calling a service by a hard-coded URL instead of a declared one.
- Forwarding the user's token everywhere. Forward only where the callee should act as the user, and bind it to an audience.
- Chaining many synchronous calls in a request path: availability multiplies down.
- Using events for something that needs an answer.

## Next steps

- [Spring HTTP client](spring/http-client.md)
- [Service identity and mTLS](security/service-identity.md)
- [Event dispatch](dispatch/overview.md)

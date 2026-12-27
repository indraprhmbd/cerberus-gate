<div align="center">
  <h1>Cerberus Gate</h1>
  <p><strong>One key. Multiple models. Zero signup.</strong></p>
  <p>A guest-first LLM API gateway for claiming free, quota-limited API access and using it from the tools you already work with.</p>
  <p>
    <a href="https://www.apache.org/licenses/LICENSE-2.0"><img src="https://img.shields.io/badge/license-Apache--2.0-blue.svg" alt="Apache License 2.0"></a>
    <img src="https://img.shields.io/badge/status-early%20development-orange.svg" alt="Early development">
    <img src="https://img.shields.io/badge/API-OpenAI--compatible-412991.svg" alt="OpenAI-compatible API target">
    <img src="https://img.shields.io/badge/deployment-self--hosted-2f855a.svg" alt="Self-hosted">
  </p>
  <p>
    <a href="#the-idea">The idea</a> ·
    <a href="#how-it-works">How it works</a> ·
    <a href="#architecture">Architecture</a> ·
    <a href="#security-model">Security</a> ·
    <a href="#roadmap">Roadmap</a> ·
    <a href="#contributing">Contributing</a>
  </p>
</div>

## The idea

Most LLM APIs start with an account, billing setup, and a provider-specific API key. Cerberus Gate explores a different entry point: a visitor claims a free, quota-limited API key and uses it directly from an existing application, script, CLI, agent, or OpenAI-compatible SDK.

The website is an access point, not the product's main interface. It is designed to let a visitor claim a key, copy it, review basic usage information, and leave. Inference happens through the API from the developer's own tools.

```text
Visit the key-claim page
          |
          v
Request a guest grant
          |
          v
Risk and eligibility checks
          |
          v
Receive a free API key
          |
          v
Use the key in an app, SDK, CLI, script, or agent
          |
          v
Cerberus Gate routes requests to configured LLM providers
```

Cerberus Gate is intended to provide:

- **Low-friction access:** no conventional account or signup flow for an initial guest grant.
- **A familiar API:** an OpenAI-compatible interface for supported inference operations.
- **One integration point:** a unified endpoint in front of multiple configured upstream providers.
- **Bounded free usage:** per-key quotas, request limits, concurrency controls, and global spending safeguards.
- **Abuse-aware access:** layered risk evaluation that raises the cost of automated grant farming without treating every VPN or proxy user as malicious.
- **Self-hosting:** an architecture that can be deployed and operated independently.

> **Project status:** Cerberus Gate is in early development. This README describes the intended product and architecture. A described capability should not be interpreted as implemented or production-ready unless the relevant code, tests, and documentation are present in the repository.

## What Cerberus Gate is, and is not

| Cerberus Gate is | Cerberus Gate is not |
|---|---|
| A guest-first API key issuance service | A consumer AI chat application |
| A unified gateway for configured LLM providers | A model hosting or model-training platform |
| A quota-aware proxy for inference requests | An unlimited free API service |
| A self-hostable infrastructure project | A way to bypass upstream provider terms |
| An engineering project focused on access control and abuse resistance | A browser-based playground that users must use for inference |

The key-claim website may provide a small amount of accountless key management, such as showing the remaining quota or explaining how to configure an SDK. It is not intended to become a chat application.

## Why build it?

Free API access has a difficult operational constraint: the service must make access easy for legitimate developers while controlling the cost and abuse exposure created by anonymous traffic.

A conventional signup wall can reduce some abuse, but it also creates friction and introduces account management. IP-only controls are insufficient because clients can move between networks, use VPNs, or rotate proxies. Per-key controls alone are insufficient because an automated client can attempt to obtain many keys. Token limits alone are insufficient when concurrent requests can reserve the same remaining balance.

Cerberus Gate explores a layered design in which no single signal is treated as a complete identity or a complete abuse verdict. Cryptographic guest identity, network reputation, browser signals, atomic quota accounting, and global spending limits serve different purposes and are evaluated together.

The engineering challenge is not simply forwarding an HTTP request. It is making guest access predictable, bounded, observable, and difficult to exploit.

## Product experience

### 1. Claim a guest API key

A visitor opens the Cerberus Gate website and requests a guest grant. The browser can create a cryptographic identity keypair and submit privacy-minimized signals used by the admission system. The backend evaluates eligibility and may request an additional verification step when risk is elevated.

If approved, Cerberus Gate issues a high-entropy API key. The secret is displayed once for the visitor to copy. The visitor does not need to keep the claim page open to make inference requests.

### 2. Use the key in existing tools

The API key is sent as a standard bearer credential:

```http
Authorization: Bearer YOUR_CERBERUS_API_KEY
```

The intended integration model is familiar to developers using OpenAI-compatible clients. For example, a client can be configured with a Cerberus Gate base URL and the guest API key. Exact SDK compatibility depends on the endpoints and request fields implemented by the deployed version.

### 3. Requests are checked and routed

For each inference request, the gateway authenticates the API key, checks policy and available quota, reserves an estimated token budget, selects an eligible upstream provider, and streams the response when supported. Once usage is known, the gateway reconciles the reservation against actual consumption.

### 4. Usage remains bounded

Guest access is limited by configured policies. Limits may include token budgets, requests per minute, concurrent streams, model tiers, grant issuance velocity, and global upstream spending. Availability and quotas can change based on operator configuration and provider capacity.

## How it works

### Guest key issuance

```mermaid
sequenceDiagram
    autonumber
    participant V as Visitor browser
    participant G as Go gateway
    participant R as Redis
    participant P as PostgreSQL
    participant I as IP and ASN data

    V->>V: Create browser identity keypair
    V->>V: Collect minimized browser signals
    V->>G: POST /v1/guest/init
    G->>R: Check IP and subnet velocity
    G->>I: Resolve country and ASN reputation
    G->>P: Check identity and fingerprint uniqueness
    G->>G: Calculate admission risk
    alt Additional verification required
        G-->>V: STEP_UP_REQUIRED
        V->>G: Submit verification result
        G->>G: Re-evaluate admission
    else Grant approved
        G->>P: Persist guest grant metadata
        G->>R: Initialize quota and velocity state
        G->>G: Generate high-entropy API key
        G-->>V: Return API key once
    end
```

The browser identity keypair and the API key have separate responsibilities:

- **Browser identity keypair:** intended for guest enrollment and identity continuity checks. Its private key remains in browser storage and is not sent to the gateway.
- **API key:** the bearer credential used by applications and SDKs for inference requests. It is displayed once and must be treated as a secret.

The inference API is not intended to require a custom Ed25519 signature for every request. Standard bearer authentication keeps integration practical for existing OpenAI-compatible clients.

### Inference request lifecycle

```mermaid
sequenceDiagram
    autonumber
    participant C as Client application or SDK
    participant G as Cerberus Gate API
    participant R as Redis
    participant P as Provider adapter
    participant U as Upstream LLM provider

    C->>G: POST /v1/chat/completions
    G->>G: Authenticate bearer API key
    G->>G: Validate model and guest policy
    G->>R: Atomically check limits and reserve tokens
    alt Request rejected
        R-->>G: Limit or quota rejection
        G-->>C: Standardized API error
    else Request admitted
        R-->>G: Reservation accepted
        G->>P: Route normalized request
        P->>U: Provider request
        U-->>P: Streaming response
        P-->>G: Normalized SSE chunks
        G-->>C: Stream response
        U-->>P: Final usage metadata, when available
        P-->>G: Usage result
        G->>R: Reconcile reservation
        G->>P: Record usage and outcome
    end
```

The implementation must also handle client cancellation, upstream timeouts, missing usage metadata, provider errors, and process restarts. Quota settlement must be idempotent so a request cannot be refunded or charged twice during retries or recovery.

## Architecture

The target architecture separates durable guest records from hot request-time state.

```mermaid
flowchart TB
    subgraph ClientSide[Client side]
        WEB[Key claim website]
        SDK[Developer application, SDK, CLI, or agent]
        ID[Browser identity keypair and local storage]
    end

    subgraph Edge[Trusted edge]
        CF[Reverse proxy or edge network]
    end

    subgraph Gateway[Cerberus Gate]
        API[Go HTTP API gateway]
        AUTH[API key authentication]
        POLICY[Guest policy and risk engine]
        ROUTER[Model and provider router]
        STREAM[SSE streaming proxy]
        SETTLE[Usage reconciliation]
    end

    subgraph State[State and intelligence]
        REDIS[(Redis\nrate limits and reservations)]
        PG[(PostgreSQL\ngrants, metadata, audit records)]
        GEO[GeoIP Country and ASN data]
    end

    subgraph Providers[Configured upstreams]
        A[Provider adapter A]
        B[Provider adapter B]
        N[Provider adapter N]
    end

    WEB --> ID
    ID --> CF
    SDK --> CF
    CF --> API
    API --> AUTH
    AUTH --> POLICY
    POLICY <--> REDIS
    POLICY <--> PG
    POLICY --> GEO
    AUTH --> ROUTER
    ROUTER --> A
    ROUTER --> B
    ROUTER --> N
    A --> STREAM
    B --> STREAM
    N --> STREAM
    STREAM --> CF
    CF --> SDK
    STREAM --> SETTLE
    SETTLE <--> REDIS
    SETTLE --> PG
```

### Components

| Component | Responsibility | Target technology |
|---|---|---|
| Key claim website | Guest grant initiation, one-time key display, integration guidance | React or Svelte, to be selected |
| API gateway | HTTP API, authentication, policy enforcement, streaming proxy | Go |
| Hot state | Atomic rate limits, reservations, short-lived counters | Redis and Lua scripts |
| Durable state | Guest grants, identity metadata, audit records, recovery data | PostgreSQL |
| Network intelligence | Country and ASN classification | Local GeoIP Country and ASN databases, with optional reputation sources |
| Provider adapters | Normalize requests, responses, errors, and usage | Go interfaces and provider-specific adapters |
| Local development | Reproducible dependencies and service configuration | Docker Compose, planned |

### Design boundaries

- PostgreSQL is the durable record of guest grants and accounting metadata.
- Redis is used for low-latency decisions that require atomic operations under concurrency.
- Redis state that affects quota correctness must have a documented recovery and reconciliation strategy. A Redis key expiring or being lost must not silently mint additional quota.
- Provider-specific behavior belongs behind adapters. The public API should not expose provider credentials or unnecessary provider-specific response details.
- Trusted proxy configuration is explicit. Forwarded IP headers from arbitrary clients are not trusted.
- The website handles grant issuance and key presentation. Inference clients communicate directly with the API endpoint.

## Security model

Cerberus Gate is designed for public access. Its threat model assumes that some visitors will automate requests, clear browser storage, rotate IP addresses, use VPNs or proxies, and attempt to obtain multiple guest grants.

The design uses layered controls rather than claiming that anonymous traffic can be perfectly identified.

### Three security heads

| Head | Responsibility | Main controls |
|---|---|---|
| Cryptographic identity | Make guest identity claims harder to duplicate casually | Browser-generated Ed25519 keypair, proof of key ownership during enrollment, public-key uniqueness, API key secrecy |
| Velocity and quota accounting | Prevent bursts and concurrent quota overdrafts | Redis Lua, sliding-window limits, atomic token reservation, concurrency controls, reconciliation |
| Durable abuse resistance | Correlate claims and retain evidence across sessions | PostgreSQL uniqueness constraints, fingerprint correlation, IP and subnet history, ASN and reputation signals, audit records |

### Proxy and VPN resistance

A proxy changes the network address observed by the gateway. It does not automatically create a new browser identity or restore a consumed API key quota. Cerberus Gate should therefore correlate identity and network signals rather than relying on a single IP address.

The risk engine may consider:

- Per-key request and token velocity.
- Per-fingerprint guest grant history.
- Per-IP and per-subnet grant and request velocity.
- ASN classifications and known hosting or data-center ranges.
- Country changes and unusual network transitions.
- Proxy or VPN reputation signals when a suitable data source is configured.
- CAPTCHA outcomes and repeated verification patterns.
- Global guest issuance and upstream spending trends.

These signals have limitations. Residential proxies can resemble ordinary consumer networks. Mobile carriers can change IP addresses frequently. VPNs are legitimate privacy tools. GeoIP is approximate. A hosting ASN is not proof of abuse. Network signals should influence risk and rate limits, not automatically determine intent.

### Browser identity and fingerprinting

A browser-generated keypair can provide a stable enrollment identifier while its private key remains available to the browser through local storage mechanisms. It is not hardware-backed device attestation. Clearing browser data, using a different profile, or moving to another browser can break continuity.

Browser fingerprinting is probabilistic and can be unstable. The implementation should collect only signals that have a documented security purpose, avoid retaining raw high-entropy data where possible, publish a clear privacy notice, and provide an appropriate retention policy. Browser geolocation permission is not required for the intended guest flow.

### API key handling

The API key is a bearer secret. Anyone who obtains it can use its remaining quota within the configured policy.

The implementation should:

- Generate API keys using a cryptographically secure random number generator.
- Show the full secret only once at issuance.
- Store a one-way verifier or keyed digest rather than the plaintext secret.
- Use a non-secret key identifier or prefix to locate the verifier efficiently.
- Redact API keys from application logs, traces, errors, and analytics.
- Support revocation and expiration policies.
- Enforce per-key quotas and concurrency limits after authentication.
- Avoid placing API keys in URLs or query parameters.

### Trusted client IP extraction

The backend must determine the real client IP only from a configured trusted proxy chain. Headers such as `CF-Connecting-IP` and `X-Forwarded-For` are not trustworthy when supplied directly by an arbitrary client. The deployment must document which proxy is trusted and how it overwrites or sanitizes forwarding headers.

### Abuse response

Risk decisions should use graduated enforcement rather than a single binary block wherever practical:

1. Normal access within the standard guest limits.
2. Reduced request velocity or quota for elevated risk.
3. Additional interactive verification.
4. Temporary restrictions on guest grant issuance.
5. Temporary identity or network restrictions for high-confidence abuse.

Error responses should not disclose the exact internal risk signals or thresholds used by the admission system.

## Quotas, reservations, and cost controls

A free guest grant is a bounded allowance, not a promise of unlimited or permanent access. Operators need controls at several levels.

| Scope | Example controls |
|---|---|
| API key | Token budget, requests per minute, concurrent requests, allowed model tiers |
| Browser identity | Guest grant count, initialization velocity, identity status |
| Network | IP, subnet, and ASN request or grant velocity |
| Provider | Rate limits, model availability, provider-specific spend ceiling |
| Service | Global daily budget, concurrent streams, emergency circuit breaker |

### Why reserve tokens before inference?

If two requests arrive at the same time, both must not read the same balance and independently assume the full amount is available. A pre-flight reservation makes the quota decision and reservation atomic.

The intended lifecycle is:

1. Estimate the request's input and maximum output token exposure.
2. Execute one atomic operation that checks rate limits and available balance, then records the reservation.
3. Forward the request only after the reservation succeeds.
4. Read actual usage from the provider response when reliable usage metadata is available.
5. Settle the reservation exactly once and refund unused capacity.
6. Apply a documented conservative policy when actual usage is unavailable or the stream ends unexpectedly.
7. Reconcile incomplete reservations after failures or restarts.

A request reservation is not a substitute for a durable accounting ledger. The implementation must define which store is authoritative, how Redis and PostgreSQL stay consistent, and how incomplete reservations are recovered.

## API surface

The initial API design targets an OpenAI-compatible inference interface and a separate guest initialization endpoint.

| Method | Endpoint | Purpose | Status |
|---|---|---|---|
| `POST` | `/v1/guest/init` | Evaluate a guest claim and issue a quota-limited API key | Planned |
| `POST` | `/v1/chat/completions` | Create a chat completion, including streaming responses where supported | Planned |
| `GET` | `/v1/models` | List models available to the current guest policy | Proposed |
| `GET` | `/healthz` | Health check for deployment monitoring | Planned |

The exact schema, supported OpenAI request fields, error format, model identifiers, and provider compatibility matrix must be defined and tested before claiming full compatibility.

### Example inference request

The following is an illustrative target request. Replace the hostname, key, and model with values from your deployment.

```bash
curl https://api.example.com/v1/chat/completions \
  -H "Authorization: Bearer $CERBERUS_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "<available-model-id>",
    "messages": [
      {"role": "user", "content": "Explain how an HTTP reverse proxy works."}
    ],
    "stream": false,
    "max_tokens": 512
  }'
```

### Example OpenAI-compatible SDK configuration

```python
from openai import OpenAI
import os

client = OpenAI(
    api_key=os.environ["CERBERUS_API_KEY"],
    base_url="https://api.example.com/v1",
)

response = client.chat.completions.create(
    model="<available-model-id>",
    messages=[
        {"role": "user", "content": "Give me a concise explanation of Redis Lua scripts."}
    ],
    max_tokens=512,
)

print(response.choices[0].message.content)
```

This example shows the intended integration pattern. Compatibility depends on the deployed version implementing the relevant endpoint and fields.

## Technology direction

The following stack is the current architectural direction. Some choices remain open and should be finalized through implementation and testing.

| Layer | Direction | Notes |
|---|---|---|
| Backend | Go | HTTP gateway, middleware, provider adapters, SSE proxy |
| Browser cryptography | Web Crypto API with Ed25519 where supported | Guest enrollment identity, not per-request inference signing |
| Browser storage | IndexedDB | Store the non-extractable private key handle where supported |
| Hot state | Redis | Lua scripts for atomic limits and reservations |
| Durable storage | PostgreSQL | Guest grants, identity records, audit data, reconciliation metadata |
| Network intelligence | GeoIP Country and ASN data | Separate datasets; local lookup preferred for predictable latency |
| Frontend | React or Svelte | Final choice remains open |
| Local services | Docker Compose | PostgreSQL, Redis, and backend for development |

### Why Go?

Go is the target backend language because it provides a straightforward concurrency model, a compact deployment artifact, standard cryptographic libraries, and practical HTTP streaming support. Performance claims should be established through benchmarks under realistic traffic rather than assumed from language choice.

### Why Redis Lua?

Rate-limit checks and token reservations need atomicity. A Lua script can perform the related reads and writes as one Redis operation, preventing concurrent requests from independently spending the same remaining balance. Script behavior, key design, cluster constraints, and recovery semantics still need careful validation.

### Why PostgreSQL?

Guest grants and audit records need durable storage, uniqueness constraints, and queryable history. PostgreSQL provides the relational constraints needed for public-key and fingerprint uniqueness checks, while Redis handles low-latency request-time state.

## Local development

The local development environment is intended to run the gateway with PostgreSQL and Redis. The setup below is the target workflow and should be updated to match the actual repository scripts and Compose configuration as they are implemented.

### Prerequisites

- Go toolchain compatible with the version declared by the repository.
- Docker and Docker Compose.
- Git.
- PostgreSQL and Redis are provided by the local Compose environment when available.

### Target workflow

```bash
git clone https://github.com/<owner>/cerberus-gate.git
cd cerberus-gate

# Create local configuration from the example file when it is added.
cp .env.example .env

# Start local dependencies and services when compose.yaml is available.
docker compose up --build
```

Do not commit `.env`, provider credentials, signing secrets, or production data. The repository should include a sanitized `.env.example` containing variable names and safe local defaults only.

### Configuration categories

The final environment variable names should be documented alongside the configuration implementation. Expected categories include:

| Category | Example settings |
|---|---|
| Server | Listen address, public base URL, request timeout |
| PostgreSQL | Connection URL, pool size, migration settings |
| Redis | Connection URL, key prefix, reservation TTL, script configuration |
| Trusted proxies | Explicit proxy CIDRs and trusted header configuration |
| Network intelligence | GeoIP Country and ASN database paths, update policy |
| Guest policy | Initial quota, request limits, grant limits, expiration policy |
| Risk engine | Stage thresholds, step-up provider, policy weights |
| Provider routing | Enabled providers, model mapping, provider timeouts |
| Provider secrets | Upstream API keys supplied through environment or secret manager |
| Global protection | Spending ceilings, concurrency limits, circuit-breaker thresholds |

Never put real upstream provider keys in source control, frontend bundles, example files, screenshots, or logs.

## Testing and verification

Security and quota correctness are core product behavior. They should be verified with automated tests and reproducible experiments.

| Area | Required verification |
|---|---|
| API key generation | Entropy, uniqueness, one-time display, verifier storage, redaction |
| Guest enrollment | Public-key proof, duplicate claims, idempotency, step-up flow |
| Browser identity | Supported browser behavior, storage failure, key loss, profile changes |
| Request authentication | Valid and invalid bearer keys, revocation, expiry |
| Rate limiting | Window boundaries, concurrent requests, subnet aggregation |
| Quota reservation | Parallel reservation, insufficient balance, duplicate settlement |
| Stream lifecycle | Client cancellation, upstream disconnect, timeout, partial response |
| Provider routing | Provider errors, health state, retry boundaries, model mapping |
| Network intelligence | Trusted proxy parsing, IPv4 and IPv6, stale database behavior |
| Abuse controls | Rotating IPs, repeated guest claims, shared networks, false-positive review |
| Recovery | Redis restart, process restart, orphan reservation reconciliation |
| Financial protection | Per-key limits, provider caps, global circuit breaker |

### Adversarial test scenarios

The project should include repeatable tests for scenarios such as:

- Many concurrent requests attempting to reserve the same remaining quota.
- Repeated guest initialization from one IP, subnet, or ASN.
- One browser identity attempting claims through different network addresses.
- Different browser identities sharing a corporate or campus network.
- Browser storage being cleared between guest claims.
- A client disconnecting during an upstream stream.
- A provider returning no usage metadata.
- Redis becoming unavailable during reservation or settlement.
- A process restarting while reservations remain open.
- An untrusted client attempting to spoof forwarding headers.

Tests should measure both abuse resistance and false positives. A control that blocks legitimate users too often is not a successful control.

## Observability

The gateway needs enough telemetry to operate safely without recording secrets or unnecessary personal data.

Useful metrics include:

- Guest claim attempts, approvals, step-up challenges, and rejections.
- Request counts and rejection reasons by safe policy category.
- Requests and tokens by model and provider.
- Estimated, reserved, actual, refunded, and reconciled token usage.
- Active inference streams and concurrency saturation.
- Provider latency, time to first token, error rates, and fallback counts.
- Redis script latency and errors.
- PostgreSQL query latency and connection pool saturation.
- Global spending and circuit-breaker state.

Do not use API keys, raw private keys, full authorization headers, or raw high-entropy browser fingerprint data as metric labels. Keep sensitive values out of logs and traces.

## Privacy and responsible operation

Guest-first access does not remove the need for privacy and operational transparency.

Before public launch, the operator should publish a privacy notice explaining what information is collected, why it is used, how long it is retained, and how users can contact the operator. Browser fingerprinting should be minimized and reviewed against applicable privacy requirements. GeoIP and ASN results are approximate network metadata, not precise location evidence.

The operator should also publish the applicable usage policy, service availability expectations, quota rules, retention behavior, and abuse-reporting contact. Free access may be paused or limited when upstream capacity, provider policy, or service budgets require it.

### Upstream provider terms

Cerberus Gate must only route requests through provider accounts and plans whose terms permit the intended gateway, pooling, and access model. A self-hosted gateway does not grant permission to redistribute provider access or resell usage. Provider-specific restrictions, data handling requirements, rate limits, and user disclosure obligations must be reviewed before enabling each integration.

## Roadmap

The roadmap is organized around verifiable milestones. Update this section as implementation progresses. Do not mark a milestone complete until code, tests, and documentation support it.

- [ ] **Milestone 1: API and system contracts**
  - [ ] Define repository structure and service boundaries.
  - [ ] Specify guest initialization and inference request schemas.
  - [ ] Define standardized errors and compatibility requirements.
  - [ ] Document threat model, trust boundaries, and data retention.

- [ ] **Milestone 2: Atomic quota and velocity controls**
  - [ ] Implement Redis sliding-window scripts.
  - [ ] Implement atomic token reservation.
  - [ ] Implement idempotent settlement and refund.
  - [ ] Define durable reconciliation and recovery behavior.

- [ ] **Milestone 3: Backend gateway**
  - [ ] Implement API key authentication and lifecycle.
  - [ ] Implement guest grant persistence and risk evaluation.
  - [ ] Implement trusted proxy and network metadata handling.
  - [ ] Implement provider adapters and OpenAI-compatible routing.
  - [ ] Implement SSE streaming, cancellation, and timeouts.

- [ ] **Milestone 4: Guest key claim experience**
  - [ ] Build the minimal claim and one-time key display flow.
  - [ ] Implement browser identity key generation and persistence where supported.
  - [ ] Add privacy-minimized signal collection and disclosure.
  - [ ] Add step-up verification for elevated risk.
  - [ ] Provide copyable integration examples and basic quota information.

- [ ] **Milestone 5: Local deployment and operational readiness**
  - [ ] Add Docker Compose for PostgreSQL, Redis, and the gateway.
  - [ ] Add sanitized environment templates and migrations.
  - [ ] Add structured logs, metrics, and health checks.
  - [ ] Add load, concurrency, abuse, and recovery tests.
  - [ ] Document deployment, backups, upgrades, and incident response.

## Collaboration opportunities

Cerberus Gate is intended to be developed in the open. The most useful contributions are not limited to writing code. Architecture reviews, threat modeling, test design, and reproducible measurements are valuable contributions too.

| Area | Useful background | Possible contribution |
|---|---|---|
| Go backend | Go, HTTP services, API design | Middleware, provider adapters, streaming, API contracts |
| Distributed systems | Redis, Lua, concurrency, consistency | Atomic quota reservation, rate limiting, recovery design |
| Application security | Cryptography, API security, threat modeling | Guest identity review, key lifecycle, replay and abuse testing |
| Network security | IP reputation, ASN, GeoIP, proxy behavior | Network risk signals, trusted proxy handling, evaluation datasets |
| Frontend | React or Svelte, Web Crypto, IndexedDB | Minimal key claim interface and browser identity flow |
| Reliability | Load testing, observability, incident response | Benchmarks, fault injection, operational tooling |
| Developer experience | OpenAI SDKs, API documentation | Compatibility tests, examples, integration guides |

### Good first contributions

If you are new to the project, consider starting with one focused issue:

1. Review the guest identity and API key separation.
2. Threat-model the guest initialization endpoint.
3. Propose an atomic Redis quota reservation contract.
4. Design tests for rotating IP and duplicate guest claims.
5. Review the OpenAI-compatible request and error schemas.
6. Build a minimal integration example using a standard SDK.

Before implementing a large feature, open an issue or discussion describing the problem, proposed behavior, and alternatives. This helps avoid duplicated work and makes architectural decisions visible to contributors.

## Project principles

- **Integrate with existing tools:** users should be able to use a standard API key and familiar client libraries.
- **Keep the claim flow small:** the website exists to issue and explain access, not to replace users' development environments.
- **Make limits explicit:** free access must have understandable quotas and predictable rejection behavior.
- **Prefer layered controls:** no single fingerprint, IP, ASN, or CAPTCHA result should be treated as perfect identity proof.
- **Make accounting recoverable:** token reservations and settlements must remain correct across concurrency and failures.
- **Protect upstream credentials:** provider secrets stay on the server and never reach clients.
- **Measure before optimizing:** publish reproducible benchmarks and explain the test environment.
- **Document uncertainty:** distinguish verified implementation behavior from design assumptions.

## Security reporting

Do not publish exploitable vulnerabilities, leaked credentials, or sensitive abuse techniques in public issues. Until a dedicated security contact is configured, use the repository's private vulnerability reporting feature if it is enabled. Otherwise, contact the maintainers through the security contact published in the repository profile or project website.

Never include real API keys, provider credentials, personal data, or production logs containing secrets in an issue or pull request.

## License

Cerberus Gate is intended to be released under the [Apache License, Version 2.0](LICENSE).

Unless a file states otherwise, contributions submitted to this repository are expected to be provided under the repository's license. See the license text for the exact terms.

## Acknowledgements

Cerberus Gate builds on the wider open-source ecosystem around Go, Redis, PostgreSQL, browser cryptography, and OpenAI-compatible APIs. Provider integrations and third-party dependencies remain subject to their own licenses and terms.

## Get involved

The project is looking for people interested in building practical LLM infrastructure, especially around anonymous access, API gateway design, quota correctness, and abuse resistance.

- **Explore the code:** browse the repository and open issues.
- **Discuss architecture:** propose improvements before large implementation changes.
- **Contribute:** submit focused pull requests with tests and documentation.
- **Share findings:** benchmarks, threat models, compatibility reports, and failure cases are useful contributions.

**One key. Multiple models. Zero signup.**

The goal is to make free LLM API access practical for developers while keeping the infrastructure accountable, bounded, and operable.

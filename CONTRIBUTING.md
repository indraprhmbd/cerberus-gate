# Contributing to Cerberus Gate

Thank you for considering a contribution to Cerberus Gate.

Cerberus Gate is a guest-first LLM API gateway. Its website lets visitors claim a free, quota-limited API key. That key can then be used from existing applications, scripts, agents, and OpenAI-compatible clients. The gateway handles authentication, quota enforcement, abuse controls, provider routing, and usage accounting.

We welcome contributions across backend engineering, infrastructure, security, testing, documentation, and developer experience.

## Our Core Principle

**AI-assisted development is welcome. Unverified development is not.**

You may use AI coding assistants, code completion, agents, and other tools. We do not judge a contribution by whether a human or an AI produced its first draft. We judge it by the quality of the result and the contributor's responsibility for it.

The standard is to use the best engineering practice appropriate to the problem. A fast implementation is not a good contribution if it introduces hidden complexity, weakens security, skips necessary tests, or leaves future maintainers unable to understand it.

Every contributor is responsible for the code they submit, including code generated or modified with AI assistance. You must be able to explain its behavior, assumptions, dependencies, and failure modes.

## What Good Contributions Look Like

A strong contribution should:

- Solve a clear problem or improve an existing behavior.
- Fit the project's architecture and established conventions.
- Prefer simple, maintainable solutions over unnecessary abstractions.
- Handle errors and failure conditions deliberately.
- Include tests appropriate to the risk and complexity of the change.
- Update documentation when behavior, configuration, or interfaces change.
- Avoid unrelated changes that make review harder.
- Preserve security, privacy, and cost controls.

Best practice does not mean adding every possible pattern or abstraction. Choose the least complex design that meets the requirements reliably, and explain important tradeoffs when they are not obvious.

## Using AI Tools

AI-assisted contributions are allowed and encouraged when they improve the work. The following expectations apply to all contributors, whether or not AI tools are used.

### Before using generated code

- Understand the problem and relevant project context before accepting a proposed implementation.
- Check generated APIs, library versions, configuration options, and protocol behavior against authoritative documentation or the codebase.
- Review dependency suggestions for maintenance status, license compatibility, security posture, and whether the dependency is actually necessary.
- Treat generated explanations, comments, benchmarks, and security claims as unverified until checked.

### Before submitting

- Read and understand every changed line, including generated code and tests.
- Run the relevant formatter, linter, type checks, tests, and build commands available in the repository.
- Add or update tests that verify behavior, not merely the implementation's structure.
- Check edge cases, error paths, resource cleanup, and concurrency behavior where relevant.
- Remove placeholder code, invented APIs, dead code, irrelevant comments, and unnecessary abstractions.
- Ensure the change does not contain secrets, private keys, credentials, personal data, or proprietary material copied into prompts or source files.

Do not submit code on the assumption that it is correct because an AI tool generated it, because it compiles, or because a test written alongside it passes. Tests should independently verify the intended behavior.

### AI disclosure

You do not need to disclose routine use of autocomplete or AI assistance. In the pull request description, disclose AI assistance when it materially generated a substantial implementation, security-sensitive logic, or a large portion of the tests. State what was generated and what you independently reviewed or verified. Disclosure does not replace code ownership or review.

## Security and Privacy Expectations

Security-sensitive changes require particular care. Cerberus Gate is designed to expose a public API while protecting guest identity, provider credentials, quotas, and upstream spending.

Do not weaken or bypass security controls to make a feature easier to implement. In particular:

- Never commit API keys, provider credentials, signing keys, access tokens, or production configuration containing secrets.
- Never trust client-supplied identity, risk scores, quota values, proxy classifications, or forwarding headers without a defined trusted boundary.
- Treat IP addresses, browser fingerprints, request metadata, and usage records as potentially sensitive data. Collect and retain only what the feature needs.
- Do not log bearer API keys, private keys, full authorization headers, or sensitive request bodies.
- Keep authentication, authorization, rate limiting, quota reservation, and settlement behavior explicit and testable.
- Consider replay, concurrency, race conditions, resource exhaustion, and partial failures when changing request processing.
- Use constant-time comparison where required for secret material, and use established cryptographic libraries rather than custom cryptography.
- Validate input at trust boundaries and return errors that do not expose internal secrets or unnecessary implementation details.
- Preserve spending limits, concurrency limits, and circuit breakers when modifying provider routing or accounting.

If you discover a vulnerability, exposed credential, or weakness that could put users or provider accounts at risk, do not publish exploit details in a public issue. Use the repository's private security reporting channel if one is configured. Otherwise, contact the maintainers privately before disclosing the issue. Do not test against infrastructure or accounts you do not own or have explicit permission to assess.

## Before You Start

1. Read the `README.md` to understand the product and current architecture.
2. Inspect the relevant code and existing tests before proposing a new abstraction or dependency.
3. Search existing issues and pull requests to avoid duplicating work.
4. For substantial changes, open an issue or discussion first to agree on the problem and approach.
5. For security-sensitive or architecture-changing work, get maintainer alignment before implementation.

A good issue describes the problem, expected behavior, constraints, and evidence. Feature proposals should explain who benefits and why the change belongs in the gateway rather than in a separate tool or integration.

## Areas for Contribution

Examples of useful contributions include:

| Area | Examples |
|---|---|
| API gateway | OpenAI-compatible request handling, response normalization, streaming correctness, provider adapters |
| Identity and access | Guest enrollment, API key lifecycle, authentication middleware, key revocation |
| Abuse resistance | Rate limiting, risk signals, proxy and ASN intelligence, adaptive verification |
| Quota accounting | Atomic reservations, usage settlement, idempotency, recovery from interrupted requests |
| Reliability | Timeouts, cancellation, provider health, graceful shutdown, failure handling |
| Security | Threat modeling, security tests, dependency review, privacy improvements |
| Operations | Metrics, structured logs, tracing, configuration, deployment documentation |
| Developer experience | API examples, SDK compatibility, integration guides, clear error messages |
| Testing | Unit tests, integration tests, concurrency tests, load tests, reproducible benchmarks |

These are contribution areas, not a promise that every capability is already implemented. Check the current code and roadmap before working on a feature.

## Development Workflow

The exact commands depend on the current repository setup. Use the commands documented in the relevant package or development guide. Do not assume that a command exists if it is not defined in the project.

A typical workflow is:

1. Fork the repository and create a branch from the current default branch.
2. Keep the branch focused on one issue or coherent change.
3. Make the smallest complete implementation that solves the problem.
4. Add or update tests and documentation.
5. Run the relevant checks locally.
6. Review the final diff for unrelated changes, generated artifacts, secrets, and accidental configuration changes.
7. Open a pull request with the context and verification details described below.

Suggested branch names:

```text
feat/short-description
fix/short-description
security/short-description
test/short-description
docs/short-description
```

## Engineering Guidelines

### Architecture and scope

- Follow the repository's existing package boundaries and dependency direction.
- Keep business rules out of transport handlers where practical.
- Avoid coupling provider-specific behavior to the public API contract.
- Keep configuration explicit. Do not introduce hidden defaults for security-sensitive behavior.
- Avoid adding a dependency when the standard library or an existing project dependency is sufficient.
- Do not introduce a framework, service, database, queue, or abstraction solely for hypothetical future needs.
- When changing an API or data model, consider compatibility, migration, rollback, and existing clients.

### Go code

For Go changes:

- Follow standard Go formatting and idioms. Use `gofmt` and the repository's configured linting tools.
- Return and handle errors explicitly. Add context when it helps identify the failed operation.
- Pass `context.Context` through request-scoped operations and respect cancellation and deadlines.
- Set appropriate timeouts and resource limits for network and database operations.
- Close response bodies and other resources. Avoid goroutine leaks and unbounded background work.
- Protect shared mutable state and explain synchronization assumptions.
- Keep interfaces small and define them where they are consumed when that improves testability.
- Avoid panics for expected runtime failures.

### API compatibility and streaming

- Preserve the documented OpenAI-compatible request and response behavior unless a deliberate compatibility change is approved.
- Keep provider-specific differences inside provider adapters or explicit normalization layers.
- Handle streaming cancellation, upstream errors, client disconnects, flush behavior, and connection cleanup.
- Do not silently retry a request after response streaming has started. Retrying after partial output can duplicate work or produce invalid client responses.
- Do not claim compatibility with an SDK or endpoint without a reproducible integration test or clearly documented limitation.

### Redis and quota accounting

- Make multi-step quota decisions atomic where correctness depends on them.
- Keep Lua scripts deterministic and bounded. Document key names, key types, argument order, return values, and expiration behavior.
- Consider duplicate requests, concurrent reservations, timeouts, partial streams, missing usage metadata, and process restarts.
- Make settlement and refund operations idempotent where retries are possible.
- Define behavior for Redis unavailability. Do not silently fail open on quota or spending controls.
- Add concurrency or integration tests for changes to reservation, rate-limit, and settlement logic.

### Cryptography and identity

- Use established, maintained cryptographic implementations. Do not design custom cryptographic primitives or protocols without explicit review.
- Define what each key represents, where it is stored, and what possession of it proves.
- Keep browser enrollment identity separate from the bearer API key used by normal API clients.
- Never store or log plaintext API keys when a verifiable hash or derived representation is sufficient.
- Use cryptographically secure randomness for tokens and secrets.
- Document key rotation, revocation, recovery, and loss behavior when changing key lifecycle logic.
- Treat browser fingerprints and IP reputation as probabilistic risk signals, not proof of identity.

### Tests and benchmarks

- Test externally observable behavior and important failure modes.
- Include boundary cases, invalid input, dependency failures, and cancellation where relevant.
- Use deterministic tests where possible. Avoid relying on real upstream provider calls in ordinary unit tests.
- Keep test credentials fictional and isolated from production accounts.
- Make benchmarks reproducible. State the environment, workload, sample size, and relevant configuration.
- Do not publish performance or security claims without evidence.

### Documentation and configuration

- Update the README, API documentation, configuration examples, or operational guides when a change affects them.
- Document new environment variables, defaults, valid values, and whether they contain secrets.
- Keep examples safe to copy. Use clearly fake credentials and non-production endpoints.
- Explain operational consequences for changes involving migrations, Redis keys, provider configuration, or deployment.

## Pull Request Guidelines

A pull request should be reviewable as a standalone change. Keep it focused and provide enough context for someone unfamiliar with the implementation to verify it.

Include:

- **Problem:** What issue or requirement does this address?
- **Approach:** What changed, and why was this design chosen?
- **Scope:** Which components, APIs, data models, or configurations are affected?
- **Verification:** Which tests, builds, linters, or manual checks were run? Include relevant results.
- **Tradeoffs:** What limitations, risks, or follow-up work remain?
- **Documentation:** Which documentation was updated, or why is no update needed?
- **AI assistance:** Disclose substantial AI-generated implementation or security-sensitive logic when applicable, including what you verified.

For changes that affect user-visible behavior, include example requests and responses where useful. For UI changes, include screenshots. For performance claims, include reproducible measurements. For security changes, explain the threat addressed and the tests that support the mitigation without publishing sensitive exploit details.

### Pull request checklist

Before requesting review, confirm that:

- [ ] The change solves the stated problem and stays within scope.
- [ ] I understand the code I am submitting, including AI-generated code.
- [ ] I followed relevant project conventions and engineering practices.
- [ ] I added or updated tests for the changed behavior.
- [ ] Relevant tests, formatters, linters, and builds pass, or failures are clearly explained.
- [ ] I reviewed error paths, edge cases, and failure behavior.
- [ ] I updated affected documentation and configuration examples.
- [ ] I removed secrets, credentials, personal data, and unrelated artifacts.
- [ ] I considered security, privacy, compatibility, and operational impact.
- [ ] I described limitations and remaining work honestly.

## Commit Messages

Use clear, imperative commit messages. Conventional Commit prefixes are recommended:

```text
feat: add provider health checks
fix: prevent duplicate quota settlement
security: validate trusted proxy headers
test: cover concurrent token reservations
docs: clarify guest key lifecycle
refactor: isolate provider response normalization
chore: update development tooling
```

Keep commits logically grouped. Avoid mixing formatting-only changes with unrelated behavior changes unless the repository's tooling requires it.

## Review and Maintainer Decisions

Maintainers may request changes, additional tests, a narrower scope, or a different design. A technically functional implementation may still be declined if it creates unnecessary complexity, conflicts with the project direction, weakens security, or is difficult to maintain.

Review feedback should focus on the code, evidence, and engineering tradeoffs. Contributors are expected to discuss disagreements constructively and revise or explain their approach with technical reasons.

Do not interpret an open issue as approval to implement a particular solution. For larger changes, wait for agreement on the approach before investing in a substantial pull request.

## License

By submitting a contribution, you agree that your contribution will be distributed under the project's [Apache License 2.0](LICENSE), subject to the license terms. You are responsible for ensuring that you have the right to submit the code, documentation, and other materials you contribute.

Do not submit code copied from incompatible licenses, proprietary projects, leaked sources, or material whose origin and licensing you cannot establish. When incorporating third-party material, preserve required notices and document its source and license.

## Thank You

The goal is not to maximize the amount of code merged. It is to build a gateway that is understandable, reliable, secure, and useful to the people integrating with it.

AI tools can help us move faster. Good engineering judgment is what makes the result worth maintaining.

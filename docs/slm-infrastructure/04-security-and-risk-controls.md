# Security, resilience and inference evidence

**Draft · PRE_RC_NON_PRODUCTION · Execution gated**

The [EPIC-10 security baseline](../epics/epic-10/security.md) defines the authority and credential boundaries. Treat user input, retrieved content and model output as untrusted. The control plane authenticates the actor, checks tenant and purpose, and authorizes the route, model, schema and data class.

Use validated TLS, approved destinations and scoped credentials. Enforce destination and redirect policy, timeouts and byte limits at the transport boundary. Keep credentials separate by environment and route. Resolve them through the approved secret store, with rotation and revocation. Keep upstream credentials out of the browser, model context and logs.

Validate responses deterministically before displaying them. Require strict JSON with unique keys, exact fields and allowed values. Reject refusals, truncation, unexpected tool calls, stale evidence and route mismatches. Verify facts and calculations that affect the outcome independently of the model. Keep execution closed at the execution boundary.

| Failure | Proposed treatment |
| --- | --- |
| Connection error, timeout or transient server failure | Count against a circuit breaker scoped to the route. Permit one already authorized and healthy local fallback within the original deadline, with equivalent schema and data permissions. Otherwise block. |
| Rate limit | Honor retry guidance in a later scheduling window. Enforce the original deadline and bounded queue. |
| Authentication, authorization, TLS or destination mismatch | Block and record a sanitized reason. Review configuration before retrying. |
| Unsupported schema, unexpected model or invalid response | Block and require qualification of the corrected route. |
| Evidence expires while inference is in flight | Discard the result. Apply the earliest required evidence deadline to any fallback. |

Record request and attempt IDs, policy version, artifact digests, resolved route, application validation result, timing and measured cost units. Token counts and latency estimates should be distinguishable from observations. Use scoped identity references and controlled retention. Exclude raw prompts, response bodies, authorization headers and secrets from operational evidence. Use tenant-scoped HMAC when integrity evidence requires correlating sensitive or predictable inputs.

Before any request to promote a route, demonstrate rejection of unauthorized calls, duplicate keys, wrong aliases and late responses. Exercise circuit breaker recovery, bounded fallback and concurrent tenant and adapter isolation with fixtures. Confirm that logs record reasons without including sensitive content. Publish capacity and compatibility claims only after measurements support them.

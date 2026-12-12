# ACS API integration for SLM inference

**Draft · PRE_RC_NON_PRODUCTION · Execution gated**

| ACS source | Current responsibility |
| --- | --- |
| [Provider interface](../../src/intelligence/model-provider.ts) | Health and model catalogue, plus route selection inputs through primary and fallback model strategies. |
| [OpenAI BYOK provider](../../src/intelligence/openai-byok-provider.ts) | Model discovery through `/v1/models` and `/v1/models/{id}`. The optional `baseUrl` is an origin here, before those paths are appended. |
| [Control plane composition](../../src/http/control-plane-context.ts) | Provider registration and catalogue configuration. |
| [BYOK HTTP transport](../../src/intelligence/byok-http-transport.ts) | Generic HTTP transport with timeouts. A remote inference boundary would require the [additional controls](04-security-and-risk-controls.md). |

A future adapter can expose an OpenAI-compatible client contract with `/v1/chat/completions` and a policy-approved model alias. Require demonstrated schema enforcement for the particular gateway and engine. The ACS catalogue's capability declaration is a routing input. Keep upstream credentials within the backend credential boundary and resolve them for the authorized route only. Use authenticated TLS for remote traffic. An isolated loopback listener can serve synthetic local fixtures.

An example response object for a synthetic compatibility fixture follows. It demonstrates response shape for a case where required evidence is missing. Production domain schemas and execution authorization are outside this fixture.

```json
{
  "state": "UNKNOWN",
  "reason": "The synthetic fixture omits a required completed candle.",
  "execution_gate": "CLOSED_NON_PRODUCTION"
}
```

For qualification, require one strict JSON object with these exact fields. Assert that the state and closed gate equal the fixture values. Test transport failures, refusals, duplicate keys and missing evidence, as well as syntactically valid responses with incorrect facts. A qualified response remains advisory. The control plane governs routes and execution targets enforce execution authority.

For an expiring development environment, use synthetic data and place authentication, destination policy and request limits at its gateway. Keep temporary addresses and credential material out of source and logs. After the test, retire the temporary endpoint and revoke its dedicated access.

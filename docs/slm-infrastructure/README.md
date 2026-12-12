# SLM inference infrastructure for ACS

**Draft · PRE_RC_NON_PRODUCTION · Execution gated**

This guide proposes an infrastructure qualification path for small language models (SLMs) used by ACS. Models provide advisory output. The control plane owns route and credential policy, the serving runtime runs inference, and execution targets enforce authority independently of model output. The guide provides no evidence of production readiness.

Start with one specialist, a pinned base model and a small response schema. Compare a dedicated GPU reference route and a local route using the same synthetic cases. Measure latency, memory, schema conformance and evidence quality before adding more adapters. Keep inference outside the required path for deterministic calculations and execution.

1. [Platforms and cost](01-production-platforms.md) compares serving and billing models.
2. [Serving and Multi-LoRA](02-serving-and-multilora.md) covers shared base weights, GGUF and qualification.
3. [ACS API integration](03-acs-api-integration.md) describes the existing provider boundary and a synthetic protocol fixture.
4. [Security and risk controls](04-security-and-risk-controls.md) covers validation, fallback and operational evidence.

The current ACS provider interface supplies catalog, health and capability information. Its OpenAI BYOK implementation discovers models through `/v1/models`. Local and remote generation through a common configuration requires a future inference adapter. See the [EPIC-10 provider contract](../epics/epic-10/model-provider-contract.md) and [security baseline](../epics/epic-10/security.md).

| Qualification stage | Evidence |
| --- | --- |
| Offline | Pinned artifact identities, synthetic fixtures, deterministic validation, and rejection of malformed or unsupported outputs. |
| Staging | Measured memory, cost, latency and failure rates on each route, with adapter and tenant isolation tested. |
| Architecture review | A documented route, allowed data class, model license, fallback policy and limits supported by the measurements. |

The validation scope for these documents is static review of the ACS source and example formats. GPU benchmarks, remote serving and runtime integration require separate evidence.

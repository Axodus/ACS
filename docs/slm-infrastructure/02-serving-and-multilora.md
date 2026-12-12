# Remote serving, Multi-LoRA and local inference

**Draft · PRE_RC_NON_PRODUCTION · Execution gated**

In the proposed topology, ACS identifies the agent and records the permitted route. The serving backend runs the pinned model. A deterministic validator evaluates the response before the interface presents advisory output. Record the provider and model identifiers together with the base revision, adapter, tokenizer, chat template, schema and authorized data class.

## Shared base weights and multiple adapters

A vLLM replica can load one base and select a named LoRA per request. The configured catalogue and the number of distinct LoRAs a batch can use are separate controls. Set the rank limit to cover the authorized adapters. Keep their artifacts read-only and use a fixed allowlist at the gateway. See the [vLLM LoRA guide](https://docs.vllm.ai/en/latest/features/lora/).

Verify that every adapter in a shared pool targets the same base revision, tokenizer and supported modules. An adapter trained on a checkpoint with earlier merged changes requires its own compatibility review. Pin the serving image by digest, verify hardware support for the chosen engine and quantization, then measure memory under representative load. See the [vLLM GPU installation documentation](https://docs.vllm.ai/en/latest/getting_started/installation/gpu/).

## Local route and compatibility

Compare merged weights against base-plus-adapter output on the same qualification fixtures before quantization. Run a separate check after exporting to GGUF to estimate regressions from quantization. Start local tests with one request at a time and a small context budget. Measure RAM, VRAM, prompt processing time, first token, total response time and output validity before raising concurrency. See [llama.cpp](https://github.com/ggml-org/llama.cpp) and the [Ollama model import guide](https://docs.ollama.com/import).

Qualify structured decoding for the exact engine version, route and API. Test unsupported schema elements, refusals, truncation and schema enforcement. When comparing local and remote serving, measure both with identical synthetic tasks and evaluate the evidence and response contract. Run concurrent adapter tests with distinguishable fixtures to detect route mixups. See the [vLLM structured output guide](https://docs.vllm.ai/en/latest/features/structured_outputs/) and the [Ollama structured output guide](https://docs.ollama.com/capabilities/structured-outputs).

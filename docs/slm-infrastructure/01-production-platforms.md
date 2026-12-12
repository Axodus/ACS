# Inference platforms and cost

**Draft · PRE_RC_NON_PRODUCTION · Execution gated**

Use short notebook sessions for development with synthetic fixtures. In notebooks, local disks, GPU allocation and session lifetime are subject to the service plan. A notebook session provides no persistent serving guarantee. Review service terms before testing any inbound access. See the [Colab FAQ](https://research.google.com/colaboratory/faq.html).

| Serving option | What to verify |
| --- | --- |
| Scale-to-zero inference | Measure startup, model and adapter loading, active execution and billable idle time separately. Check queue behavior and request deadlines when replicas resume. [Modal cold starts](https://modal.com/docs/guide/cold-start) |
| Managed inference endpoint | Verify GPU availability, region, data retention, private access and structured output on the selected image. Check the billing unit and behavior at zero replicas. [Hugging Face Inference Endpoints autoscaling](https://huggingface.co/docs/inference-endpoints/guides/autoscaling) |
| Dedicated GPU host | Account for allocated time, storage and network charges. Measure sustained load and recovery after a restart or model reload. |
| Managed adapter serving | Verify the exact base revision and tokenizer, PEFT format and rank, and the terms for storing private adapters before any transfer. Qualify the endpoint and schema on the chosen SKU. |

For the initial comparison, choose one base after checking its license and revision. Use separate compatibility records for distinct base models. GPU memory budgeting includes loaded weights, KV cache, adapters and runtime overhead. Benchmark the actual workload and concurrency.

Compare the same request volume, token budget and arrival profile for each candidate. For on-demand service, multiply measured billable seconds by the quoted rate and add CPU, RAM, storage and network charges where applicable. For dedicated service, multiply allocated hours by the instance rate and add extras. For token billing, calculate input and output separately and account for minimums. Record the quote date, region, currency, provisioned GPU and billing unit.

When both options serve the same workload and other usage-dependent costs are already included in the variable rate, the break-even hours equal the dedicated monthly total minus the on-demand fixed monthly cost, divided by the on-demand cost per billable hour. Use the [risk controls](04-security-and-risk-controls.md) to record separate cold and warm latency, failure rates and cost assumptions.

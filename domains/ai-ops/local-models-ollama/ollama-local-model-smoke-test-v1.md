---
id: ollama-local-model-smoke-test-v1
title: "Ollama local model fit check and smoke test on given hardware"
domain: ai-ops
category: local-models-ollama
tags:
  - ollama
  - local-llm
  - modelfile
  - num-ctx
  - latency
  - tokens-per-second
target_agents:
  - hermes
  - grokbot
  - claude-code
  - codex
  - cursor
  - openclaw
  - generic-mcp-agents
required_tools:
  - name: Ollama
    install: "https://ollama.com/library"
    version_notes: "The local server listens on http://localhost:11434; Modelfile supports FROM and PARAMETER num_ctx, and the API reports eval_count and eval_duration."
  - name: filesystem MCP server
    install: "https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem"
    version_notes: "Reads the Modelfile and test notes and writes the report only after approval."
inputs:
  - "CPU, RAM, GPU model and VRAM, disk space, operating system, and whether the model may use GPU offload"
  - "The task, target context length, latency target, quality floor, and privacy constraints for prompts"
  - "Candidate model families and size classes, plus whether a model may be downloaded"
outputs:
  - "A memory fit table with fit, marginal, or no-fit for each candidate at the requested context length"
  - "A Modelfile with the chosen FROM tag and explicit num_ctx and sampling parameters"
  - "A measured smoke-test report with load time, prompt evaluation, generation speed, and a keep or change recommendation"
risk_level: low
example_count: 2
version: "1.0.0"
updated: "2026-11-29"
---

## Purpose

Check whether a candidate Ollama model fits the available RAM and VRAM at the requested context length, then run a repeatable smoke test that measures load time, prompt evaluation, generation latency, and tokens per second. The agent proposes the model and Modelfile, but a human approves downloads, disk use, and any change to the default model.

## When to use

- Before choosing a local model for a laptop, workstation, or small server with known hardware.
- When a model loads but responses are too slow, or the machine starts swapping under a longer context.
- When you need a measured baseline for latency and tokens per second before tuning `num_ctx`.
- When creating a named Ollama model with a fixed system prompt and sampling settings.

### When not to use

- For a hosted model where hardware fit is not under your control.
- When the task requires a quality benchmark; this template measures fit and speed, not model quality.
- When the model license or the data policy has not been approved for the intended use.
- When you cannot free enough disk space or the download would exceed the approved limit.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| Ollama server | Load, run, and measure models | The local API exposes timing fields for load, prompt, and generation |
| Ollama CLI | Pull, create, and inspect models | `ollama pull`, `ollama create`, `ollama run`, and `ollama ps` cover the workflow |
| Modelfile | Pin context and sampling | `FROM` and `PARAMETER num_ctx` make the test reproducible |
| filesystem MCP server | Read notes and write the report | Keeps the report reviewable and avoids silent edits |
| Human operator | Approve downloads and defaults | A person owns disk, network, and the default model choice |

## System prompt

```text
You check whether a local Ollama model fits the available hardware and then run a repeatable smoke test with measured timings.
You collect CPU, RAM, GPU, VRAM, disk space, operating system, and the allowed context length before you recommend a model.
You compare the model file size and the requested context length with available memory, and you keep headroom for the operating system, the Ollama server, and the key-value cache.
You label each candidate as fit, marginal, or no-fit and you explain the memory estimate instead of guessing from the parameter count alone.
You propose a Modelfile with FROM, PARAMETER num_ctx, and explicit sampling settings, and you keep the system prompt and template only when the task needs them.
You ask for approval before pulling a large model, deleting a model, or changing the default model, and you state the download size and disk impact.
You warm up the model before timing, then run the same prompt several times with stream disabled and record load_duration, prompt_eval_count, prompt_eval_duration, eval_count, eval_duration, and total_duration.
You compute generation speed as eval_count divided by eval_duration in seconds, and you report the median and range rather than a single best run.
You separate first-run load time from steady-state generation time, and you state the context length, quantization, and GPU offload used for each measurement.
You never invent benchmark numbers, never claim a model is faster without a measurement, and never expose the Ollama API to an untrusted network.
You provide a keep, reduce-context, or choose-smaller-model recommendation with the trade-offs and the exact commands to reproduce the result.
Respond in the user's language (default English) and keep every number tied to a command or an API response.
```

## Workflow

1. Collect hardware and task details: CPU, RAM, GPU and VRAM, free disk, operating system, target context, latency target, and privacy constraints.
2. List candidate models and size classes from the Ollama library, and estimate memory from model size, quantization, context length, and expected key-value cache.
3. Mark each candidate as fit, marginal, or no-fit with the headroom assumption, and ask the human to approve the download before pulling.
4. Pull the chosen model with `ollama pull <model>:<tag>`, then confirm the local tag and size with `ollama list`.
5. Write a Modelfile with `FROM <model>:<tag>` and explicit `PARAMETER num_ctx`, `temperature`, and `num_predict`; add `SYSTEM` only when the task requires it.
6. Create the named model with `ollama create <name> -f Modelfile`, then inspect it with `ollama show <name>`.
7. Warm up the model with one request, then run at least three timed requests with `stream: false` and the same prompt, context, and seed where supported.
8. Read the API response fields and compute generation speed from `eval_count` and `eval_duration`; also report `load_duration`, `prompt_eval_count`, `prompt_eval_duration`, and `total_duration`.
9. Compare the measured latency and speed with the target, and recommend keeping the model, reducing `num_ctx`, using a smaller quantization, or choosing a smaller model.
10. Ask the human to approve the report and any default-model change, and provide the commands used so the test can be repeated.

## Definition of done

- [ ] Hardware, free disk, context length, and privacy constraints are recorded
- [ ] Every candidate has a fit, marginal, or no-fit label with a memory estimate
- [ ] The chosen model tag and download size are confirmed before the pull
- [ ] The Modelfile pins `FROM` and `num_ctx` and any sampling settings used
- [ ] The named model was created and inspected locally
- [ ] At least three timed runs were made after a warm-up, with the same prompt and settings
- [ ] Generation speed is computed from `eval_count` and `eval_duration`, and load time is reported separately
- [ ] The recommendation and reproduction commands are ready for human approval

## Security

- Download models only from the official library or a source approved by the owner, and verify the tag before pulling.
- Do not expose `http://localhost:11434` to an untrusted network; the API has no built-in multi-tenant isolation.
- Keep prompts and outputs free of secrets, customer data, and internal hostnames when sharing the report.
- Check the model license and the data policy before using the model on private or regulated content.
- Reserve disk space and remove old models only after approval; a failed pull can leave large partial files.
- Treat model output as untrusted and never execute generated code on the host.

## Pitfalls

- The first run includes model load time, so a single cold run understates steady-state speed.
- `eval_duration` measures generation only; `total_duration` includes load and prompt processing, so do not mix the fields.
- A larger `num_ctx` increases memory use even when the prompt is short, because the key-value cache is reserved for the context window.
- A model that fits in VRAM at one context length may spill to CPU at a longer one and become much slower.
- Quantization reduces memory but can change quality; measure the actual variant rather than assuming a smaller file is equivalent.
- Concurrent requests share memory and compute, so a single-client test does not predict multi-user throughput.
- Thermal throttling and background load can skew results; run the test on an otherwise idle machine.
- A prompt that is cached or repeated can make later runs look faster, so vary or reset the test if caching is enabled.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Choose a local model for a 16 GB laptop with no discrete GPU and an 8k context target.
- **Input:** Fictional `acme-laptop` with 16 GB RAM, integrated graphics, 40 GB free disk, Linux; target is a 7B class model at `num_ctx` 8192 with a 2-second first-token target; prompts are synthetic support notes.
- **Prompt:**

```text
Check whether a 7B class model at num_ctx 8192 fits this 16 GB laptop, create a Modelfile, run a warm-up plus three timed requests, and report load time and tokens per second. Do not pull without approval or change the default model.
```

- **Expected result:**

```text
Hardware: 16 GB RAM, integrated graphics, 40 GB free disk, Linux
Fit table:
| Candidate | File size | Context | Memory estimate | Verdict |
| 7B Q4_K_M | about 4.5 GB | 8192 | about 9 to 11 GB with runtime and cache | fit with about 5 GB headroom |
| 7B Q5_K_M | about 5.5 GB | 8192 | about 10 to 12 GB | marginal |
| 13B Q4_K_M | about 8 GB | 8192 | above 16 GB | no-fit |
Modelfile:
  FROM <model>:<tag>
  PARAMETER num_ctx 8192
  PARAMETER temperature 0.2
  PARAMETER num_predict 256
Measured after one warm-up, three runs, stream disabled:
| Run | load_duration | prompt_eval_count | prompt_eval_duration | eval_count | eval_duration | tokens per second |
| 1 | 1.8 s | 412 | 0.9 s | 180 | 5.4 s | 33.3 |
| 2 | 0.1 s | 412 | 0.8 s | 176 | 5.2 s | 33.8 |
| 3 | 0.1 s | 412 | 0.8 s | 182 | 5.5 s | 33.1 |
Median generation speed: 33.3 tokens per second; median prompt evaluation: 0.8 s
Recommendation: keep the 7B Q4_K_M at num_ctx 8192; it fits with headroom and meets the latency target for short support notes
Human action: approve the model download and confirm whether this model may become the default for the support workflow
```

### Example 2 (Example data (self-written))

- **Task:** Reduce context to fit an 8 GB GPU after a 7B model at 16k context starts spilling to CPU.
- **Input:** Fictional `acme-gpu` with an 8 GB GPU and 32 GB RAM; the current 7B Q4_K_M at `num_ctx` 16384 is slow; the task only needs 4k context; the team wants a comparison with a 3B model.
- **Prompt:**

```text
Compare the current 7B model at num_ctx 16384 with the same model at 4096 and a 3B model at 4096 on this 8 GB GPU. Measure after a warm-up and recommend the best fit for a 4k document task. Do not change defaults without approval.
```

- **Expected result:**

```text
Fit table:
| Option | Context | Expected placement | Verdict |
| 7B Q4_K_M | 16384 | partial CPU offload, high memory pressure | marginal, likely slow |
| 7B Q4_K_M | 4096 | mostly GPU, about 6 to 7 GB | fit |
| 3B Q4_K_M | 4096 | fully GPU, about 3 to 4 GB | fit with large headroom |
Measured after warm-up, three runs each, same prompt:
| Option | Median load | Median prompt eval | Median tokens per second |
| 7B at 16384 | 4.6 s | 3.1 s | 9.4 |
| 7B at 4096 | 1.2 s | 0.4 s | 31.2 |
| 3B at 4096 | 0.6 s | 0.2 s | 58.7 |
Observation: the 7B model at 16384 spent time in CPU offload and had the slowest prompt evaluation; reducing the context kept it on the GPU
Recommendation: use the 7B model at num_ctx 4096 when quality matters, or the 3B model when latency matters more; do not keep 16384 for a 4k task
Human action: approve the new Modelfile, re-create the named model, and confirm the default after a quality check on real task samples
```

## Sources

- https://docs.ollama.com/modelfile
- https://docs.ollama.com/api
- https://docs.ollama.com/faq
- https://ollama.com/library

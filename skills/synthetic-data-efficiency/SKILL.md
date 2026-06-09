---
name: synthetic-data-efficiency
description: Trigger when generating synthetic datasets with an LLM (queries, Q&A pairs, labels, augmentations, distillation data) at scale and the user wants to cut cost or raise throughput — symptoms include slow/expensive large runs, 429 rate-limit churn, thread livelock, re-sending big documents every call, mode-collapse/duplicate outputs, or crashes losing progress.
---

# Synthetic data generation — efficiency playbook

Practical, battle-tested tips for high-volume LLM synthetic-data runs. Grouped by Cost, Throughput,
Quality/validation, Robustness. Numbers are illustrative defaults — confirm against your provider's docs.

## Cost

- **Use a Batch API for anything that can wait.** Anthropic/OpenAI/Together batch endpoints run async at
  **~50% off** input+output, with best-effort 24h turnaround (often hours), separate rate limits, and
  up to ~50k requests / 10M tokens per batch. Synthetic data is the canonical batch workload — if you
  don't need results live, batching is free money. https://www.together.ai/blog/batch-api
- **Prefix/prompt caching for any repeated prefix.** Put the *stable* part first (system prompt, schema,
  few-shot examples, the source document) and only vary the tail. Cached input bills at **~10%** of
  normal (Anthropic `cache_control`, DeepSeek auto; OpenAI auto at 25–50% over 1024-token threshold).
  Break-even after ~2 reads on Anthropic's 1.25x write. 40–80% lower TTFT.
  https://futureagi.com/blog/understanding-prompt-caching-for-faster-ai-responses/
- **Reuse expensive context across related outputs.** When generating N items from one big document,
  cache the doc once and emit all N from the cached prefix rather than re-paying per item.
- **Distill: generate with a strong teacher, then fine-tune a cheap model on its outputs.** A few hundred
  to a few thousand diverse samples often suffices; serve the cheap student afterward. Gate teacher choice
  with a quality check — don't pay frontier prices for items a mid model passes.
  https://www.digitalapplied.com/blog/synthetic-data-generation-llm-training-decision-guide-2026
- **Quality-per-token beats volume.** A well-engineered prompt at 100k samples beats an indiscriminate
  generator at 10M. Prompt engineering is where the time should go, not raw scale.

## Throughput

- **Use a response-agnostic ASYNC submitter, not thread-per-request.** One asyncio event loop fires at a
  steady paced rate and holds **rate × latency** requests in-flight (Little's Law). Thread-per-request
  couples throughput to latency (rate = N_threads / latency) and, scaled up, **GIL-livelocks**
  (~100 threads → near-0 requests sent at 150% CPU). Real run: async took 1.6 → 4 doc/s with 0 livelock.
- **Pace just UNDER the provider's RPM cap with ONE coordinated limiter.** Multiple independent per-process
  pacers bunch over the cap and trigger a **429-retry churn that silently halves throughput**. Watch the
  raw 429 counter, not just final failure count — retries land late, so qfail stays low while you bleed
  throughput. Token-bucket or sliding-window limiter; cap concurrency with one `asyncio.Semaphore`.
  https://orq.ai/blog/api-rate-limit
- **Rate-limit on tokens too, not just requests.** A 10k-token prompt and a 50-token prompt both count as
  "1 request" but differ by orders of magnitude — TPM, not just RPM, is usually the real ceiling.
- **Exponential backoff with jitter on 429/5xx**, and prefer fewer, larger batches to cut connection
  overhead.

```python
# Async paced submitter: steady rate, in-flight = rate * latency, one shared limiter.
sem = asyncio.Semaphore(int(rate_per_s * p50_latency_s * 1.2))  # one coordinated cap
interval = 1.0 / rate_per_s                                     # pace UNDER the RPM cap

async def submit(item, client):
    async with sem:                       # bound concurrency, decouple from latency
        for attempt in range(6):
            try:
                return await client.generate(item)   # awaits, never blocks the loop
            except RateLimited:                       # COUNT these, don't just retry blindly
                await asyncio.sleep((2 ** attempt) + random.random())

async def run(items, client):
    tasks = []
    for it in items:
        tasks.append(asyncio.create_task(submit(it, client)))
        await asyncio.sleep(interval)     # paced launch; loop fires steadily, not in bursts
    return await asyncio.gather(*tasks)
```

## Quality / validation

- **Force diversity at generation time to dodge mode collapse.** Vary along *explicit* dimensions
  (audience × style × format), not just reworded prompts. Cosmopedia hit **<1% duplicates** across 25B
  tokens via multi-dimensional variation; plain rewording stayed highly duplicative. Seed/persona lists.
  https://www.digitalapplied.com/blog/synthetic-data-generation-llm-training-decision-guide-2026
- **Seed from real user inputs, not topic lists alone**, and mix in real data — don't replace it.
  Accumulating synthetic *alongside* real keeps test error bounded; pure synthetic self-training diverges.
- **Dedup aggressively + quality-filter.** N-gram/embedding dedup and perplexity/reward signals are not
  hygiene — they keep the effective distribution broad enough to avoid collapse. An unfiltered set is
  worse than a smaller filtered one.
- **Structured output + schema validation as a hard gate.** Emit JSON to a fixed schema; validate
  structurally (Pydantic/Zod) AND semantically. Wire schema pass-rate as a CI gate.
  https://collinwilkins.com/articles/structured-output
- **LLM-as-judge / self-critique pass is the single highest-value filter.** Re-score generated rows with a
  rubric'd judge (or a cheap distilled judge) before they enter the set. A multi-turn reviewer turn over
  the *already-cached* document is nearly free. https://futureagi.com/blog/synthetic-data-fine-tuning-llms/

## Robustness

- **Resumable, append-only checkpointing keyed by a stable item id.** Mark an item "done" ONLY if fully
  valid (e.g. parses to exactly N items) so partials get retried, not silently dropped. Crash-safe resume.
- **Validate config under SUSTAINED load by PARSING output + checking outbound connection count.** Burst
  HTTP-200 micro-benchmarks lie: they miss parse failures and the rate-limit-after-a-minute / livelock
  failure modes that only show up after the limiter warms or the pool saturates.
- **Treat content-filter (RAI) refusals as an irreducible ~0.5–3% floor.** Capture a `needs_retry` list
  plus a softened-prompt retry or a flag-and-skip terminal state, so the run actually converges instead of
  looping on the same blocked items.

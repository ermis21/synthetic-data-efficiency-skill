# synthetic-data-efficiency-skill

A standalone single-plugin [Claude Code](https://claude.com/claude-code) marketplace
packaging the **synthetic-data-efficiency** skill.

## What it is

This skill triggers when you are generating synthetic datasets with an LLM (queries,
Q&A pairs, labels, augmentations, distillation data) at scale and want to cut cost or
raise throughput — symptoms include slow/expensive large runs, 429 rate-limit churn,
thread livelock, re-sending big documents every call, mode-collapse/duplicate outputs,
or crashes losing progress. It is a practical, battle-tested efficiency playbook for
high-volume synthetic-data runs.

## Install

```
/plugin marketplace add ermis21/synthetic-data-efficiency-skill
/plugin install synthetic-data-efficiency
```

## What's inside

- **Cost** — Batch APIs, prompt/prefix caching, context reuse, teacher→student distillation, quality-per-token.
- **Throughput** — Async paced submitter (vs. thread-per-request livelock), one coordinated rate limiter, token-based limiting, backoff with jitter.
- **Quality / validation** — Forced diversity to dodge mode collapse, seeding from real inputs, dedup + quality filtering, structured-output schema gates, LLM-as-judge.
- **Robustness** — Resumable append-only checkpointing, validating config under sustained load, handling content-filter refusals as an irreducible floor.

---
name: spawn-model-selection
description: Shared single-source-of-truth for choosing which model to run a sub-agent on when dispatching via the dispatch tool (sub-dispatch extension). Referenced by impl-with-spawn and how to avoid maintaining the model-priority list in multiple places. Not meant to be invoked standalone.
disable-model-invocation: true
---

# Sub-agent Model Selection

Single source of truth for picking which model to run a spawned sub-agent on. Providers / agents vary by machine (pi, cursor, opencode-go, etc. differ from machine to machine). **Never hard-code a mapping — probe the environment before dispatching and choose heuristically.**

## Decision rules

1. **User explicitly names an agent** → use it directly.
2. **User names a model** → use `pi --list-models` to find which agent can run it. **pi runs every provider configured on pi and is the universal fallback.**
3. **Neither specified** → pick from what is **actually available on this machine** (see `pi --list-models`):
   - **Flash models only.** Pick a model whose **id contains `flash`**. Do not reach for anything heavier; sub-agent work here is orchestration-heavy (refactor, tests, exploration, review fan-out) and flash is what it runs on.
   - **Lowest thinking level.** Set the reasoning / thinking variant to `off` (or `low` when `off` is unavailable). Escalation is opt-in per task, never the default.
   - **Fallback** on rate limits: another provider's `flash` model — still flash, still `off`/`low`.

## Hard rules

- **Always pass the model as `provider/model` (fully qualified)** in the dispatch `model` parameter. Bare model ids are ambiguous whenever more than one provider exposes the same id — pi errors out with `Model "x" is ambiguous across providers`, the spawn fails with `exitCode null`, and the failure looks like a mystery. Popular ids are routinely mirrored by several providers, so treat the prefix as mandatory, not optional.
- **Local Ollama concurrency cap**: an ollama model shares this machine's GPU/CPU with the main agent — never keep more than **2 sub-agents running concurrently**. Dispatch at most 2 at a time, wait for completions, then dispatch the next batch.
- **Trust the actual `pi --list-models` output**; model ids and provider availability drift over time — **never assume they exist**. When unsure, default to `pi` (the dispatch default agent). When `pi --list-models` shows a model only once, the provider prefix is still required by the rule above; copy the `provider/model` string verbatim from the listing.

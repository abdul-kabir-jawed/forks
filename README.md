# Open-source contributions — Abdul Kabir Jawed

Merged contributions to [openai/openai-agents-python](https://github.com/openai/openai-agents-python),
the official Python SDK for the OpenAI Agents platform.

## PR #1296 — fix `Agent.clone()` crash on `NoneType` tools

**Found it, reproduced it, fixed it.** I opened
[issue #1293](https://github.com/openai/openai-agents-python/issues/1293) after hitting a
`TypeError` when calling `Agent.clone()` on an agent whose `tools` was `None`, wrote a minimal
reproduction, then submitted the fix in
[PR #1296](https://github.com/openai/openai-agents-python/pull/1296). **Merged.**

### What was wrong

`Agent.clone()` performs a **shallow copy**, so mutable attributes are shared between the
original and the clone rather than duplicated. The failure surfaced when a `None` value reached
code that assumed an iterable.

### Why it matters if you use the SDK

`clone()` is the idiomatic way to derive a variant agent — same instructions, a different model
or tool set. Because the copy is shallow, **mutating a list on the clone mutates the original**.
The fix removed the crash; the sharing behaviour is inherent to shallow copying, and it is the
thing to know before you rely on `clone()`.

```python
base = Agent(name="base", instructions="...", tools=[search])
variant = base.clone(model="gpt-4o-mini")

variant.tools.append(calculator)   # also appears on `base` — same list object
variant.tools = [*base.tools, calculator]   # do this instead
```

## PR #1734 — tracing module fix

[PR #1734](https://github.com/openai/openai-agents-python/pull/1734). **Merged.** The merged diff
touches `src/agents/tracing/processor_interface.py`, `spans.py` and `traces.py`.

## Also submitted, not merged

Six further pull requests — to `openai/openai-agents-python`, `modelcontextprotocol/*`,
`n8n-io/n8n-docs` and `github/spec-kit` — were closed without merging. Listed for completeness:
they are **not** merged contributions.

---

**Abdul Kabir Jawed** — Full-Stack & Agentic AI Engineer, Karachi, Pakistan ·
[GitHub](https://github.com/abdul-kabir-jawed) ·
[LinkedIn](https://www.linkedin.com/in/abdul-kabir-8924a4327)

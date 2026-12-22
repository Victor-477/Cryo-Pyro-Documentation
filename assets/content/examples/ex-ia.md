---
title: "AI agents & skills"
group: "Examples"
lead: "Structured output, multi-agent LLM orchestration, and autonomous `.pyro` security agents across `go` and `pyro`."
---
## 1. Typed LLM output & agent loop (`go` backend)

Typed structured output and a tool-calling loop, built into the language.

```cryo
schema Invoice { string customer; number total; string[] items; }
tool fn fetch_price(string sku) -> number ={ return 19.90; }

// the model fills a validated Invoice
Invoice inv = llm("gpt-x", "Extract the invoice: " + text) as Invoice;

// the model asks for tools; the runtime runs them and loops
string answer = agent("gpt-x", "Price of SKU-1 with 10% off?");
```

```bash
python Burnout/cryoc.py demo.cryo --backend go --run
```

## 2. Concurrent multi-agent orchestrator with `llm_try` (`Cryo/examples/ai/multi_agent_orchestrator.cryo`)

Combines `schema`, `skill`, `tool fn`, `llm_try` (`LlmOk` / `LlmFailed` match), and concurrent `spawn`/`await` specialist agents. Works both **live** (pointing `CRYO_LLM_URL` to any HTTP endpoint) and **offline** (graceful `LlmFailed` fallback without crashing):

```bash
# Offline graceful fallback
python Burnout/cryoc.py Cryo/examples/ai/multi_agent_orchestrator.cryo --backend go --run

# Live against an HTTP LLM endpoint
CRYO_LLM_URL=http://localhost:11434/api/generate python Burnout/cryoc.py Cryo/examples/ai/multi_agent_orchestrator.cryo --backend go --run
```

## 3. Autonomous `.pyro` security inspector & tool agent (`Cryo/examples/ai/pyro_ai_inspector_agent.cryo`)

Uses `Cryo/lib/pyro_ai.cryo` on the **Pyro VM** so an AI agent written in Cryo can inspect any `.pyro` bytecode artifact, compute a risk policy (`ALLOW_DIRECT`, `REQUIRE_SANDBOX`, `QUARANTINE_SANDBOX_ONLY`), generate OpenAI/Anthropic tool JSON schemas, and safely call exported functions under forced sandbox:

```bash
python Burnout/cryoc.py Cryo/examples/ai/pyro_ai_inspector_agent.cryo --backend pyro -o build/ai_inspector.pyro
build/pyrovm.exe build/ai_inspector.pyro <plugin.pyro> [fn_name] [arg0] [arg1]
```

## 4. Autonomous AI code-generation sandbox loop (`Cryo/examples/ai/ai_code_sandbox_runner.cryo`)

Demonstrates a complete safety loop for LLM-generated code in pure Cryo: compiles candidate snippets natively with `cryoc_native` (zero Python), audits their `.pyro` capabilities via `pyro_audit(...)`, and executes them under forced sandbox (`pyro_run_capture(..., true)`), blocking unauthorized filesystem writes while returning verified stdout from safe code:

```bash
python Burnout/cryoc.py Cryo/examples/ai/ai_code_sandbox_runner.cryo --backend pyro -o build/ai_sandbox.pyro
build/pyrovm.exe build/ai_sandbox.pyro build/cryoc_native.exe build
```

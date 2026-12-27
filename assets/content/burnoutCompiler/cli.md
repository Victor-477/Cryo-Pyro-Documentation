---
title: "The CLI (cryoc)"
group: "The Burnout Compiler"
lead: "`burnout/cryoc.py` is the entry point — it compiles, runs, inspects and audits."
---
## Usage

```bash
python burnout/cryoc.py <file.cryo> [options]
```

## Options

| Option | Effect |
|---|---|
| `--backend {auto,go,c,asm,pyro,pyroa,node,python,st,scl,wasm,csharp,cpp,frontend}` | Choose the generator; `auto` picks the best for the program (default: `go`). `pyroa` compiles `.md`/`.cryo` into AI-native `.pyroa` instruction binaries; `frontend` assembles [html/javascript/CSS blocks](#/frontend) into a page |
| `--emit-pyroa` | Force emitting a companion `.pyroa` AI instruction binary alongside compiled output (automatic for `.cryo` files with AI directives, `tool fn`, `schema`, or `llm`/`agent` calls) |
| `--profile {balanced,speed,size,portable,strict}` | Deterministic compilation decision profile: `balanced` (default, Pyro VM first), `speed` (escalates nested-loop/compute workloads to native `go`), `size`/`portable` (compact `.pyro`, conservative inlining), `strict` (sandbox-enforced backends only) |
| `--plan` | Print the deterministic compilation plan (workload metrics, candidate feasibility/scores, adaptive pass schedule, dual `.pyroa` status, and recommendations) |
| `--emit {html,pyro}` | `frontend` backend only: one self-contained vanilla file, or an `.html` shell plus `app.wasm` |
| `--run` | Compile and then execute |
| `-o, --output <file>` | Output artifact path |
| `--abi {sysv,win64}` | asm backend ABI (default per platform) |
| `--unsafe` | Turns off safety instrumentation |
| `--audit` | Runs the static audit (report + backend suggestion) and **keeps compiling** |
| `--audit-only` | Runs the audit, prints the report and **exits without compiling** |
| `--strict` | Exit code `2` if there is any HIGH finding (CI gate). Implies the audit; combines with `--audit`/`--audit-only` |
| `--emit-only` | Only generates the source (`.pyro`/`.s`); does not invoke the toolchain |
| `--dis` | Disassembles the generated Pyro bytecode |
| `--no-opt` | Turns off both optimizers — the AST pass (all backends) and the pyro bytecode peephole |
| `--no-cache` | Do not read or write the [incremental cache](#/pyro-isa) |
| `--clear-cache` | Empty `.cryocache/` (works on its own, with no input file) |
| `--sandbox` | pyro/go backends: refuse network/machine operations by policy (also via `PYRO_SANDBOX=1` at runtime) |
| `--tokens` | Prints the lexer tokens |
| `--ast` | Prints the AST |
| `-v, --verbose` | Detailed output |
| `--no-banner` | Hides the banner |

> Sub-commands: `python burnout/cryoc.py fmt <files> [--write] [--check]` (see [Formatter](#/formatador)), `python burnout/cryoc.py test <files or dirs>` (see [Testing](#/testes)), `python burnout/cryoc.py pkg init|list|lock|check` (see [Packages](#/pacotes)) and `python burnout/cryoc.py --lsp` (see [Language Server](#/lsp)).

## Examples

```bash
# Pyro target (custom bytecode) — generates .pyro and runs on the VM
python burnout/cryoc.py cryo/examples/example_bytecode.cryo --backend pyro --run

# Go target (full language)
python burnout/cryoc.py cryo/examples/example_saas.cryo --backend go --run

# native C / x86-64 targets
python burnout/cryoc.py cryo/examples/example_v4.cryo  --backend c
python burnout/cryoc.py cryo/examples/example_asm.cryo --backend asm

# WebAssembly target (browser)
python burnout/cryoc.py client.cryo --backend wasm -o app.wasm

# inspection and security
python burnout/cryoc.py app.cryo --audit
python burnout/cryoc.py app.cryo --backend pyro --dis
```

## The `pyro` command

`cryoc` is the compiler front-end. `burnout/pyro.py` sits one level up and wraps the **whole toolchain** — front-end, bytecode, AOT and C compiler — behind a single command. It accepts either `.cryo` or `.pyro`:

```bash
python burnout/pyro.py build app.cryo -o app.exe
```

| Command | Does |
|---|---|
| `pyro build <in> [-o out]` | compiles to a standalone [native binary](#/nativo) |
| `pyro run <in>` | runs natively when a C toolchain exists, else falls back to the VM |
| `pyro vm <in>` | runs on the Pyro bytecode VM |
| `pyro c <in>` | emits the AOT C source |

## Inspection & multi-backend compilation

Burnout provides dedicated inspection and multi-target commands for humans, IDEs, and AI agents:

```bash
# Inspect tokens, AST, Pyro bytecode IR, or generated code for any backend
python burnout/cryoc.py inspect app.cryo --tokens [--json]
python burnout/cryoc.py inspect app.cryo --ast [--no-opt] [--json]
python burnout/cryoc.py inspect app.cryo --ir [--json]
python burnout/cryoc.py inspect build/app.pyro --json
python burnout/cryoc.py inspect app.cryo --code node [--no-lines] [--json]
python burnout/cryoc.py inspect app.cryo --compare pyro,go,node,python,st [--full] [--json]

# Print generated target code (or Pyro IR) directly during normal compilation
python burnout/cryoc.py app.cryo --backend node --emit-only --show-code

# Compile the same source to multiple backends in one invocation
python burnout/cryoc.py app.cryo --backends pyro,go,node,python,c -o build/multi

# Diagnostics, deterministic planner, scaffolding, docs, and code explanations
python burnout/cryoc.py plan app.cryo [--profile balanced|speed|size|portable|strict] [--sandbox] [--json]
python burnout/cryoc.py app.cryo --backend auto --profile speed --plan
python burnout/cryoc.py app.cryo --diagnostics=json
python burnout/cryoc.py explain CRY-E0202
python burnout/cryoc.py new myapp --template cli|lib|web|plugin-emp
python burnout/cryoc.py doc src/ -o docs/ --format both
python burnout/cryoc.py app.cryo --opt-report
```

## Where the artifacts go

Without `-o`, output goes to `build/` with the same base name as the source and the backend extension (`.go`, `.pyro`, `.c`, `.s`). The `.cryo` sources stay separate from generated artifacts.

## Standalone Native Burnout CLI (`burnout` / `cryoc_native` v1.2.0)

Built with `python Burnout/cryoc.py build-self --verify` (~12 MB stripped, zero external runtime required for Cryo):

```bash
# Cryo native execution, incremental SHA-256 cached builds & standalone executables
burnout run app.cryo [--sandbox] [args...] [--time] [--no-cache]
burnout build app.cryo [-o out.pyro] [--time] [--no-cache] [--emit-pyroa] [--plan] [--profile P]
burnout plan app.cryo [--profile balanced|speed|size|portable|strict] [--sandbox] [--json]
burnout build agent.md [-o agent.pyroa]       # compiles Markdown -> AI-native .pyroa
burnout bundle app.cryo [-o app.exe]

# AI-native .pyroa instructions (compiled Markdown or dual-output .cryo companions)
burnout pyroa build <file.md|.cryo> [-o out.pyroa]
burnout pyroa inspect <file.pyroa> [--json]
burnout pyroa decode <file.pyroa> [--compact]
burnout pyroa verify <file.pyroa>

# Intelligent diagnostics (caret ^, Levenshtein "did you mean", JSON), security gate & advisor
burnout check app.cryo [--json]        # syntax, types and names; each error in the file it is in
burnout analyze app.cryo [--json]      # PERF-001..003, QUAL-001..002, SEC-001..007
burnout security app.cryo [--strict] [--json]
burnout explain CRY-E0210              # offline explanation + wrong/fixed examples

# Universal multi-language driver (works even outside the Cryo ecosystem)
burnout run main.go | app.py | index.js | main.rs | main.c | main.cpp
burnout check script.js
burnout langs
burnout doctor

# Workflow, portable distribution & signed opt-in auto-update
burnout init my_app --template cli|lib|game
burnout portable ./burnout-portable --langs cryo,go,node,python
burnout watch src/main.cryo
burnout clean
burnout config show | auto-update on|off | langs +rust
burnout update --check | update [--accept]
```

> For live-measured feature certification across all backends, compilation throughput up to 600 functions, 500k TCO / 1M loop / multi-thread / GFX / microtransaction stress benchmarks, and known boundaries, see [Capabilities & Stress Report](#/capacidades-e-estresse).

---
title: "Capabilities & Stress Report"
group: "The Burnout Compiler"
lead: "Live-measured feature matrix, compilation throughput, runtime stress benchmarks, and known limits of Cryo / Burnout / Pyro (v1.2.0)."
---
Every number and checkmark on this page was **measured directly by running** `Burnout/tests/test_phase27_full_stress_certification.py` and the serial regression suites on **2026-12-22** (Windows 11, 12-core CPU, Python 3.12.3, Go 1.26.5, Node.js, .NET 10 SDK; **no C/C++ compiler installed** — C/AOT/C++ execution paths are explicitly noted as unexecuted here).

## 1. Compiler Architecture & Backends

Burnout supports **13 compilation targets** from one unified Cryo front-end, plus a **100% standalone native executable** (`build/burnout.exe`, ~7.44 MB, zero Python/Go/Node runtime dependency for Cryo, Stage-2 self-compiled) and a **deterministic compilation decision engine** (`cryoc plan` / `burnout plan`, profiles `balanced`, `speed`, `size`, `portable`, `strict`):

| Target | Artifact | Parity / Verification Status (Live 2026-12-22) | Primary Use Case |
|---|---|---|---|
| `pyro` (internal production engine) | `.pyro` bytecode (v3) | **Verified** — Go VM + C# VM (`0` errors); C VM/AOT updated, not compiled locally | Zero-toolchain execution, multi-threading, GFX, SaaS/crypto, sandboxed AI |
| `go` | `.go` → native binary | **Verified** — full language superset + live `llm`/`agent` | High-speed native executables (`--profile speed`), REST APIs, LLM loops |
| `node` | `.js` (BigInt 64-bit) | **Verified** — 64-bit `BigInt` overflow parity + lossless JSON | JavaScript/Node.js ecosystem & fast JIT execution |
| `python` | `.py` (3.10+, zero pip) | **Verified** — pure-stdlib runtime incl. FIPS 197 AES-256-GCM | Python interoperability & data/scripting workflows |
| `wasm` | `.wasm` binary | **Verified** (`test_wasm`) — direct binary emitter, no `wat2wasm` | Browser & edge numeric/compute modules |
| `st` / `scl` | `.st` / `.scl` | **Verified shape/refusals** (`test_st_backend`); *not compiled on physical PLC* | Industrial PLC (CODESYS ST / Siemens TIA Portal SCL) |
| `frontend` | `.html` (+ optional `.wasm`) | **Verified** (`test_frontend_routing`) | Full-stack web pages (`>html`, `>CSS`, `>javascript`) |
| `pyroa` | `.pyroa` (PYROA v1) | **Verified** (`test_phase24_pyroa` 35/35) — Python ↔ native `burnout.exe` | AI-native compressed binary instructions (`.md → .pyroa`, dual `.pyro+.pyroa`) |
| `c` / `cpp` / `csharp` / `asm` | `.c` / `.cpp` / `.cs` / `.s` | Code generation & refusals verified; C/C++/ASM *not compiled locally (no gcc/nasm)* | Embedded / native / .NET integration |

## 2. Verified Language Feature Matrix

All features below passed the live cross-backend **Feature Matrix Kitchen-Sink** (`test_phase27_full_stress_certification.py`) with **100% byte-identical output across `pyro == go == node == python`**:

- **Core Types & Safety:** 64-bit `int` with fail-fast overflow + `checked_add/sub/mul`, IEEE-754 `number`, Unicode code-point `string` (`len`/`substr`/`slice`/`find`/`pad_*` + `byte_len`), `bool`, fixed-scale `decimal` (`10^-4` over `int64`, zero float error), optionals (`T?`, `??`, `??=`, `?.`, `!`), bitwise operators (`& | ^ ~ << >>`), unified catchable runtime faults (`DivByZero`, `IndexError`, `Overflow`, `unwrap`, `assert`, `throw`).
- **Control Flow & Expressions:** `if`/`else`, `while`, `do/while`, `for`, exclusive/inclusive ranges (`0..n`, `0..=n`), `enumerate`, `pairs`, `switch`, `match` (statement & expression with value, OR `1|2`, range `3..=9`, guards & enum destructuring), `?` error propagation, lexical LIFO `defer`.
- **Data & Abstraction:** `struct` + L-07 field assignment (`s.f = v`, `s.f += v`, `a.b.c = v`, `arr[i].f = v`), struct & array destructuring, array & map spread (`...`), list & map comprehensions, algebraic `enum`, monomorphized generics (`fn f<T>`, `struct Pair<A,B>`), static-dispatch `trait`/`impl`, namespaced modules (`import ... as ns`, `pub`).
- **Functional & Recursion:** first-class functions & closures (with static capture-by-value vs capture-by-ref planner routing), postfix calls `f(a)(b)`, `map`/`filter`/`reduce`/`find`/`any`/`all`, pipe operator `|>`, default parameter values, **automatic Self-Tail-Call Optimization (TCO)** running 500,000+ depth in O(1) stack.
- **Cryptography, SaaS & Monetary Engine (Natives 69–72, 120–125):** `sha256`, `hmac_sha256`, `random_token`, `constant_time_eq`, `sha512`, `pbkdf2_sha256`, `aes_gcm_encrypt`, `aes_gcm_decrypt` (cross-engine interoperable Pyro ↔ Go ↔ Node ↔ Python), `base64url_encode`/`decode`; pure-Cryo `@std/saas.cryo` (PBKDF2 passwords, HS256 JWT, API keys, RBAC, signed anti-replay webhooks, token-bucket rate limiter, tenant-isolated AES-256-GCM PII vault) and `@std/ledger.cryo` (zero-float double-entry ledger, idempotency keys, escrow hold/capture/release, penny-accurate Hamilton `money_allocate`, SHA-256 hash-chained audit).
- **Concurrency, Multi-Threading & Real-Time Graphics (Natives 81–119):** cooperative `spawn`/`await`, true OS threads (`thread_spawn`/`thread_join`, `RWMutex` + worker pool), CSP channels, mutexes, lock-free atomics, `parallel_for_chunked`/`parallel_tiles`/`barrier`, zero-copy `fbuf_*`, native ARGB+Z-buffer `surf_*` rasterizer + 24-bit BMP export.
- **Security & Anti-Exploit Hardening:** static audit (`--audit`, `--strict`, taint analysis, `burnout security --strict` `SEC-001..007`), capability `permissions {}`, zero-trust `--sandbox`, CPU watchdog (`--max-steps`, `--timeout-ms`), anti-OOM ceilings (`surf_new` ≤16 MP, `fbuf_new` ≤16M, `repeat` ≤32 MB, `thread_spawn` ≤128, nested `.pyro` depth ≤8), and SHA-256-sealed `.pyroa` files.

## 3. Compiler & VM Stress Benchmark Results (Live Measured)

### Stress 1 — Large-Module Compilation Throughput & Incremental Cache

| Module Scale | `cryoc.py → .pyro` (cold) | Throughput | `.pyro` Size | `burnout.exe` Native (cold) | `burnout.exe` Cache HIT | Cache Speedup |
|---|---:|---:|---:|---:|---:|---:|
| **100 functions (622 LOC)** | 88.8 ms | ~7,007 LOC/s | 11,325 B | 258.3 ms | **17.9 ms** | **14.4×** |
| **300 functions (1,822 LOC)** | 262.3 ms | ~6,945 LOC/s | 32,624 B | 1,494.5 ms | **24.8 ms** | **60.3×** |
| **600 functions (3,622 LOC)** | 517.3 ms | ~7,001 LOC/s | 64,537 B | 5,432.8 ms | **24.7 ms** | **219.9×** |

*Observation:* `cryoc.py` scales strictly **linearly O(n)** at ~7,000 LOC/sec across 100 → 600 functions. Native `burnout.exe` cold compile is currently super-linear on single-file 600-function programs (interpreted bytecode self-host compiler), while its SHA-256 incremental cache resolves warm rebuilds in **18–25 ms** regardless of file size.

### Stress 2 & 3 — Deep Recursion (500k TCO) & 1M Tight Loop Across Backends

| Workload (Exact Verified Result) | `go` (native) | `node` (V8) | `pyro` (Go VM) | `python` (CPython) | Pyro vs Python |
|---|---:|---:|---:|---:|---:|
| **500,000-deep TCO recursion** (`125000250000`, O(1) stack) | 10.9 ms *(build 1.23 s)* | 50.4 ms *(1.1 ms)* | **64.4 ms** *(compile 1.3 ms)* | 388.9 ms *(1.1 ms)* | **6.0× faster** |
| **1,000,000-iter numeric loop** (`1518303573152`, int64) | 9.5 ms *(build 1.17 s)* | 85.5 ms *(1.0 ms)* | **146.7 ms** *(compile 1.1 ms)* | 886.6 ms *(1.0 ms)* | **6.0× faster** |

### Stress 4–8 — Memory, Multi-Threading, Graphics, Microtransactions, Optimizer & Security

| Stress Test | Workload | Measured Result (Pyro VM) |
|---|---|---|
| **Stress 4 — Containers & Bulk Crypto** | 100,000-element array push/sum + 20,000-key map insert/lookup + 256 KB `sha512` + 256 KB `aes_gcm_encrypt`/`decrypt` | **49.8 ms total** (exact sum `4999950000`, lossless 256 KB AEAD round-trip) |
| **Stress 5 — OS Multi-Threading & 2D/3D GFX** | 8 OS threads × 50,000 lock-free `atomic_add` (`400,000` ops, 0 races) + `1024×1024` ARGB+Z surface + 1,000 alpha shapes + Z-buffered 3D triangle | **77.0 ms total** (`mt=44 ms`, `gfx=16 ms` → >60 FPS software rasterization) |
| **Stress 6 — Microtransaction Ledger & JWT** | 5,000 SHA-256-chained double-entry microtransactions + full `ledger_audit` + 200 HS256 JWT sign/verify | **142 ms in-VM** (`183.9 ms` process total; ~35,000 audited tx/s) |
| **Stress 7 — Deep AST & Dead-Branch Optimizer** | 80-deep nested expression (Precedence-Climbing parser) + 120 dead `if (false)` branches | Folded in **26.4 ms**; bytecode **`4,994 B → 95 B` (−98.1%)** |
| **Stress 8 — Adversarial Ceilings** | Infinite loop under `--max-steps=50000`, 2.5-gigapixel `surf_new(50000, 50000)`, `--sandbox` `write_file()` escape | Killed in **21.8 ms**; OOM & sandbox blocked instantaneously with **0 leaks** |

## 4. Known Boundaries & Honest Caveats

- **C / C++ / AOT execution:** Not executed on this reference machine due to absent `gcc`/`clang`; `test_c_vm` and `test_aot` must be verified on a host with a C compiler using `--require test_c_vm test_aot`.
- **PLC ST / SCL output:** Verified for deterministic syntax shape and class-level refusals; not compiled on a physical Siemens/CODESYS PLC.
- **Self-hosted native compiler subset:** `burnout.exe` compiles the self-hosted Cryo subset natively without Python (including modern struct literals `T { ... }`, `T[]`, `T?`, `.md → .pyroa`, dual `.pyro + .pyroa`, `burnout plan`, `burnout security`); features relying on advanced parser desugaring (generics monomorphization, traits, comprehensions, `defer`, `|>`) use `cryoc.py`.
- **Parser nesting depth:** Upgraded in Phase 27 from 11 stacked recursive binary methods to iterative **Precedence-Climbing** (`Cryo/parser.py`), eliminating the old ~55-level `RecursionError` ceiling and cleanly handling 80+ nested expressions.

## 5. Live 25-Suite Certification Snapshot (`run_all.py --require`, 2026-12-22)

Executed serially with `--require` on all 25 suites (**25/25 passed, 0 failed, 0 skipped**, `279s` total):

| Suite | Result | Time |
|---|---:|---:|
| `test_phase27_full_stress_certification` | 28/28 | 17.4 s |
| `test_phase26_crypto_saas_and_apps` | 36/36 | 15.8 s |
| `test_phase25_optimizer_and_planner` | 29/29 | 2.8 s |
| `test_phase24_pyroa` | 35/35 | 1.7 s |
| `test_phase23_security_hardening` | ok (30) | 31.1 s |
| `test_phase22_burnout_universal` | ok (28) | 12.2 s |
| `test_phase21_multithread_and_gfx` | ok (24) | 13.1 s |
| `test_phase20_examples_and_features` | ok (30) | 20.0 s |
| `test_multithreading` | 18/18 | 16.0 s |
| `test_ai_pyro_and_polyglot` | 34/34 | 11.4 s |
| `test_tco_and_recursion` | 29/29 | 17.7 s |
| `test_advanced_syntax` | 23/23 | 14.7 s |
| `test_unicode_strings` | 9/9 | 2.1 s |
| `test_fault_parity` | 48/48 | 29.5 s |
| `test_sandbox_parity` | 24/24 | 17.5 s |
| `test_node_bigint` | 9/9 | 3.5 s |
| `test_crypto` | 17/17 | 11.4 s |
| `test_decimal` | 7/7 | 5.4 s |
| `test_datetime` | 4/4 | 3.0 s |
| `test_json_validation` | 4/4 | 2.9 s |
| `test_wasm` | 12/12 | 1.7 s |
| `test_st_backend` | 47/47 | 3.4 s |
| `test_grammar_ebnf` | 9/9 | 0.2 s |
| `test_bootstrap` (fixed-point self-host) | 6/6 | 24.1 s |
| `test_smoke` | 691/691 | 0.5 s |

---
title: "Builtins"
group: "Reference"
lead: "The language's built-in functions, grouped by area. Availability depends on the backend."
---
## Core (all applicable backends)

| Builtin | Description |
|---|---|
| `print(v)` | prints a value |
| `input(prompt)` | reads a line (`string`) |
| `len(x)` | length of string/array/map |
| `assert(cond)` / `assert(cond, msg)` | aborts if false |
| `to_string(v)` `to_int(v)` `to_number(v)` | conversions |

## Math (go / node / pyro / c)

| Builtin | Description |
|---|---|
| `sqrt` `pow` `abs` | root, power, absolute value |
| `min` `max` | minimum, maximum |
| `floor` `ceil` `round` | rounding |
| `clamp(x, lo, hi)` | constrain `x` to `[lo, hi]` (int if all int, else number) |
| `sign(x)` | `-1` / `0` / `1` |
| `gcd(a, b)` | greatest common divisor (int) |
| `hypot(a, b)` | `sqrt(a² + b²)` without overflow |

> `sqrt`/`pow`/`abs`/`min`/`max`/`floor`/`ceil`/`round` are available on go/node/pyro/c. The Phase 10.4 additions — `clamp`/`sign`/`gcd`/`hypot` — are on **go/node/pyro** today (the c/asm backends reject them with a clear message).

## Strings (go / node / pyro)

| Builtin | Description |
|---|---|
| `upper(s)` / `lower(s)` | uppercase / lowercase |
| `trim(s)` | strips surrounding whitespace |
| `contains(s, sub)` | `true` if it contains the substring |
| `starts_with(s, p)` / `ends_with(s, p)` | prefix / suffix test |
| `find(s, sub)` | index of the substring (or `-1`) |
| `replace(s, old, new)` | replaces all occurrences. With an **empty** `old` the replacement goes in at every position boundary, so `replace("abc", "", "-")` is `-a-b-c-` and `replace("", "", "-")` is `-` — the same on every engine |
| `substr(s, start, n)` | slice with safe bounds |
| `repeat(s, n)` | `s` concatenated `n` times (`n<0` → empty) |
| `pad_start(s, w, p)` / `pad_end(s, w, p)` | pad to width `w` with `p` (like JS) |
| `split(s, sep)` | splits into `string[]`; an empty `sep` splits into characters |
| `join(arr, sep)` | joins an array into a string |

> On the Pyro VM, all math, conversion and string builtins run via the ISA's [`NATIVE` instruction](#/pyro-isa).

### Lowered in the front end (every backend)

These add **no native**. Each is rewritten by the parser into an ordinary Cryo
helper, so every backend gets it at once — including `c`, `asm` and `wasm`,
which is not true of the natives above. A program that declares its own
function of the same name keeps it; the rewrite only fires for a name the
program has not defined.

| Builtin | Description |
|---|---|
| `lines(s)` | splits into lines on `\n`, tolerating CRLF. Text ending in a newline does **not** yield a trailing empty line, and `lines("")` is `[]` |
| `chars(s)` | the characters of `s` as `string[]` |
| `title_case(s)` | upper-cases the first letter of each whitespace-separated word and lower-cases the rest, like Python's `str.title()` — `"hELLO wORLD"` → `"Hello World"` |
| `trim_start(s)` / `trim_end(s)` | strips whitespace from one end, over exactly the character set `trim` uses |
| `is_digit(s)` / `is_alpha(s)` / `is_alnum(s)` / `is_space(s)` | true when **every** character qualifies, like Python's `str.isdigit()` — so `is_digit("123")` is true. **Empty is false** for all four: "every character qualifies" is vacuously true of `""`, and true is not the answer a validator wants. `is_space` uses exactly the characters `trim` strips, so the two cannot disagree |
| `is_blank(s)` | true when `s` is empty **or** nothing but whitespace. Note the deliberate asymmetry with the four above: they are false on `""`, this is true. They ask different questions — "does every character qualify" versus "is there nothing of substance here", where `""` is the purest yes. Built on `trim`, so it cannot disagree with `is_space` |
| `reverse_str(s)` | `s` back to front |
| `capitalize(s)` | upper-cases the first character and **lower-cases the rest**, like Python's `str.capitalize()` — `"mcDONALD"` → `"Mcdonald"`. Leaving the tail alone is a different function, not a better default: `title_case` already lower-cases the non-initial characters of each word |
| `equals_ignore_case(a, b)` | `lower(a) == lower(b)`. Defined over `lower` rather than a character walk, so whatever `lower` does to a character is what this agrees with |
| `replace_first(s, old, new)` / `replace_last(s, old, new)` | replaces one occurrence, the first or the last. An **empty `old` returns `s` unchanged** rather than splicing at every position, and so does a miss |
| `strip_prefix(s, p)` / `strip_suffix(s, p)` | removes `p` from that end if it is there. Returns `s` unchanged on a miss and on an empty `p` — same rule as `replace_first`. A caller who needs to know whether it matched has `starts_with` / `ends_with` |
| `count_of(s, sub)` | how many times `sub` occurs, **non-overlapping** — `count_of("aaaa", "aa")` is `2`, not `3` |
| `last_index_of(s, sub)` | index of the last occurrence, or `-1`. The mirror of `find` |
| `word_count(s)` | how many **runs** of non-whitespace there are, so repeated separators do not invent empty words the way `len(split(s, " "))` does. Same whitespace set as `trim` |
| `common_prefix(a, b)` | the longest shared leading text, character-wise. Not path-aware: that would have to pick a separator, which is a decision this does not need to make |
| `parse_int(s)` → `int?` / `parse_number(s)` → `number?` | the value, or **null** when `s` is not one. Use these on anything a person or a file supplied: `to_int`/`to_number` **abort the process** on bad input, and the abort is **not catchable** — `try { to_int(s) } catch (string e)` does not run. `parse_int(s) ?? 0` is the whole idiom. `parse_int` also returns null for a number too large for `int`, which `to_int` likewise aborts on. `parse_number` is narrower than `to_number` on purpose: a sign, digits and at most one dot — no `1e3`, `NaN` or `Inf` |
| `checked_add(a, b)` / `checked_sub(a, b)` / `checked_mul(a, b)` → `int?` | the result, or **null** if it would not fit in a signed 64-bit `int`. Plain `a + b` raises a catchable `[Cryo Security] Overflow: integer addition` fault on every 64-bit engine (Pyro VMs, go, node BigInt, python, c, cpp, csharp) — reach for `checked_*` wherever overflow is an expected outcome rather than an exception. Every bound inside them is arranged so the check itself cannot overflow |
| `byte_len(s)` | UTF-8 **byte** length of `s` (native ID `74`) — `byte_len("Ação Ônibus")` is **14**, `byte_len("Ação")` is **6**, `byte_len("😀a")` is **5**. Use for buffer sizing and wire formats |
| `char_len(s)` | Unicode character (code-point) count of `s` — equivalent to `len(s)` (`char_len("Ação Ônibus")` is **11**, `len("Ação Ônibus")` is **11**) |
| `char_at(s, i)` | the `i`-th Unicode character — equivalent to `s[i]`. Raises `[Cryo Security] IndexError: string index out of bounds` out of range |
| `char_slice(s, start, n)` | `n` Unicode characters from `start` (clamps at both ends; negative `n` returns `""`) |

> **Text: `len`, `substr`, `slice` (`s[a..b]`), `pad_start`, `pad_end`, `find` and `s[i]` count Unicode characters (code points) on every engine** (ISSUES/30 resolved). `len("Ação Ônibus")` is **11**, `len("Ação")` is **4**, `substr("Ação", 0, 2)` is `"Aç"`, `"Ação"[1]` is `"ç"`, `find("Ação:1", ":")` is **4**, and astral emoji count as 1 character everywhere (`len("😀a")` is **2**). Use **`byte_len(s)`** whenever you need UTF-8 byte length (`byte_len("Ação Ônibus")` = **14**, `byte_len("Ação")` = **6**). All engines use zero-allocation ASCII/BMP fast paths.
>
> **On input you did not write yourself, prefer `parse_int`/`parse_number` over `to_int`/`to_number`, and `checked_*` over bare arithmetic.** The difference is not style: the first of each pair returns a value you can test, and the second ends the process. A server that parses a form field with `to_int` can be stopped by one bad field.

> Why lowering rather than natives: a new native has to be added in six places
> that cannot disagree (the two VMs, the AOT runtime, both code generators'
> tables and both semantic analysers), and a half-applied id allocation does not
> fail loudly — it makes the backends silently disagree about what an id means.
> There is only one implementation of these, and every backend compiles it.

Escapes in a string literal are `\n`, `\t`, `\r`, `\\`, `\"`, `\'` and `\$`
(a literal `${`). An unrecognised escape yields the character itself.

## Containers (go / node / pyro backends)

| Builtin | Description |
|---|---|
| `has(m, k)` | key exists in the map |
| `keys(m)` | map keys (array) |
| `remove(m, k)` | removes a key from the map |
| `arr.push(v)` | appends to the array (mutating) |
| `sort(arr)` | **new** array sorted ascending (numbers numerically, else by text) |
| `reverse(arr)` | **new** reversed array |
| `slice(x, a, b)` | **new** subarray *or substring* `[a, b)`, bounds clamped. Works on arrays **and strings** — this is what `x[a..b]` compiles to |
| `concat(a, b)` | **new** array: elements of `a` then `b` |
| `index_of(arr, x)` | first index of `x` by value, or `-1` |
| `count(arr, x)` | how many elements equal `x` |
| `sum(arr)` | sum of a numeric array (int if all int, else number) |

> `sort`/`reverse`/`slice`/`concat` are **non-mutating** — they return a fresh array and leave the original untouched.

> You rarely call `slice` by name: [`x[a..b]` slice syntax](#/arrays) is the readable form, and it lowers to exactly this call.

> A **user-defined function shadows a builtin** of the same name — you can define your own `fn sum(...)` or `fn sort(...)` and calls resolve to it (`print`, `len`, `has`, `keys` stay reserved).

## JSON (go / node / pyro)

| Builtin | Description |
|---|---|
| `json_encode(v)` | serializes to JSON |
| `json_decode(s) as T` | deserializes (typed on go/node; dynamic on pyro) |

## Network & binary I/O (go / pyro)

| Builtin | Description |
|---|---|
| `http_get(url)` `http_post(url, body)` | HTTP client (body `""` on error) |
| `sleep(ms)` | pause |
| `write_bytes(path, int[])` | write an int array as raw bytes to a file → `bool` (sandbox-gated) |
| `read_file(path)` | read a whole file → `string` (`""` on error, sandbox-gated) |
| `args()` | the program's arguments → `string[]` |
| `http_serve(port, dir)` | serve `dir` over HTTP — **blocks** (sandbox-gated) |

`read_file`, `args` and `write_bytes` are what let a program on the VM act as a real command-line tool — together they are how the [self-hosted compiler](#/selfhost) reads a `.cryo` and writes a `.pyro`. `http_serve` sends `.wasm` as `application/wasm`, answers missing paths with 404 and rejects path traversal with 403; see the [full-stack demo](#/fullstack).

## LLM & agents (go backend)

| Builtin | Description |
|---|---|
| `schema_of(T)` | JSON Schema of a type |
| `llm(m, p)` / `llm(m, p) as T` | completion / structured output |
| `tools()` `tools_json()` `tool_get(n)` | tool introspection |
| `agent(m, p)` / `agent(m, p, [tools], steps)` | tool-calling loop |
| `skills()` `skill_get(n)` `skill_has(n)` `skills_json()` | skill introspection |

## Machine (go backend)

| Builtin | Description |
|---|---|
| `pyro_exec(cmd)` | runs a command |
| `pyro_env(n)` | environment variable |
| `pyro_args()` | CLI arguments |
| `pyro_time()` | timestamp |
| `pyro_read()` | reads a line |
| `pyro_write_file(path, s)` | writes a file (`bool`) |
| `pyro_open(path)` | opens in the OS default app (`bool`) |
| `pyro_exit(code)` | ends the process |


## Calendar Date & Time (Phase 16 / B1 — L-12)

Pure front-end desugarings (0 native IDs), explicit timezone offset in minutes (`tz_min`, e.g., `0` for UTC, `-180` for UTC-3):

| Builtin | Description |
|---|---|
| `date_from_ms(ms, tz_min)` | returns `[year, month, day, hour, minute, second, ms]` |
| `ms_from_date(y, m, d, H, M, S, tz_min)` | civil date/time + offset → Unix milliseconds |
| `format_datetime(ms, tz_min, fmt)` | formats `%Y`, `%m`, `%d`, `%H`, `%M`, `%S`, `%z` |
| `parse_datetime(iso)` | parses ISO-8601 (`YYYY-MM-DD[T HH:MM:SS[Z\|±HH:MM]]`) → `int?` |
| `day_of_week(ms, tz_min)` | `0`=Sunday .. `6`=Saturday |
| `days_between(ms1, ms2, tz_min)` | signed calendar-day difference |

## Cryptography & File Append (Phase 16 / B2–B3 — L-04, L-03)

| Builtin | Description |
|---|---|
| `sha256(s)` | SHA-256 hex digest (native 69; NIST FIPS 180-4) |
| `hmac_sha256(key, msg)` | HMAC-SHA256 hex digest (native 70; RFC 4231) |
| `random_token(n)` | `2*n` lowercase hex chars from OS CSPRNG (native 71) |
| `constant_time_eq(a, b)` | constant-time string equality (desugared, no early return) |
| `append_file(path, text)` | appends UTF-8 text to `path` (native 72; sandbox-gated, UTF-8 path on Windows) |

## Fixed-Scale `decimal` & Runtime Type Inspection (Phase 16 / B4–B5 — L-11, L-05)

`decimal` is a fixed-scale (`10^4`, 4 decimal places) integer representation over `int64` with fail-fast overflow.

| Builtin | Description |
|---|---|
| `dec(s)` / `dec_parse(s)` | parse decimal string (`dec` throws on invalid; `dec_parse` returns `decimal?`) |
| `dec_from_int(n)` | integer → `decimal` (`n * 10000`) |
| `dec_add(a, b)` / `dec_sub(a, b)` | exact addition / subtraction (fail-fast `int64` overflow) |
| `dec_mul(a, b)` / `dec_div(a, b)` | scaled multiply / divide (half-away-from-zero, identical for negatives) |
| `dec_round(d, places)` | round half-away-from-zero to `0..4` places |
| `dec_round_even(d, places)` | round half-to-even (banker's rounding) to `0..4` places |
| `dec_to_string(d, places)` | format with exact decimal places (`-0.05`, `0.30`, etc.) |
| `typeof(v)` | runtime type tag (`"null"`, `"bool"`, `"int"`, `"number"`, `"string"`, `"array"`, `"map"`, `"fn"`, native 73) |
| `json_decode(s) as T` | validates JSON against struct/array/map/scalar schema `T`, throwing catchable `[Cryo JSON] ...` on missing/wrong-type fields |

## Native Toolchain & Binary Introspection (Phase 17)

| Builtin | Description |
|---|---|
| `read_bytes(path)` | reads raw bytes from `path` as `int[]` (`0..255`; empty on error; sandbox-gated `fs.read`, native 75) |
| `self_exe()` | absolute path to the currently running executable (native 76) |
| `run_pyro(path, args)` | executes a `.pyro` bytecode file in-process inside the Pyro VM, passing `args` to `args()`; returns `0` on success or `1` on error (Pyro VM only, native 77; explicitly refused on compiled backends with `use --backend pyro`) |
| `pyro_run_capture(path, args, force_sandbox)` | runs a `.pyro` file in-process capturing `{ok, exit_code, stdout, error, duration_ms}`, optionally forcing sandbox mode (Pyro VM only, native 78) |
| `pyro_call(path, fn_name, fn_args, force_sandbox)` | directly invokes an exported function inside a `.pyro` binary and returns `{ok, exit_code, result, stdout, error, duration_ms}` (Pyro VM only, native 79) |
| `polyglot_exec(lang, code, input_json)` | sandbox-gated (`exec`) polyglot bridge for `"python"`, `"node"`, `"go"`, `"shell"`, returning `{ok, exit_code, stdout, stderr, duration_ms}` (native 80; supported on `pyro`, `go`, `node`, `python`) |

## AI `.pyro` Introspection & Security Library (`Cryo/lib/pyro_ai.cryo`)

Import via `import "lib/pyro_ai.cryo"` to let AI agents inspect, audit, expose as tools, and safely run `.pyro` binaries inside Cryo:

| Function | Description |
|---|---|
| `pyro_inspect(path)` | parses `.pyro` headers, flags, constants, functions, assets, permissions, natives used, capabilities, and disassembly |
| `pyro_audit(path)` | static bytecode security audit returning `{risk_level, safe_unsandboxed, sandboxed, signed, capabilities, natives_used, findings}` |
| `pyro_ai_manifest(path)` | compact JSON summary optimized for LLM prompts |
| `pyro_to_tools_json(path)` | OpenAI/Anthropic-compatible JSON tool definitions for all exported functions in `path` |
| `pyro_ai_safe_call(path, fn_name, args)` | audits and invokes `fn_name` under forced sandbox via `pyro_call` |

## Bit-Level & Logic Helpers (Phase 18 — 0 natives)

| Builtin | Description |
|---|---|
| `popcount(x)` | 64-bit Hamming weight (number of set bits) |
| `rotl32(x, n)` / `rotr32(x, n)` | 32-bit unsigned left / right bit rotation |
| `in_range(x, lo, hi)` | inclusive range check `x >= lo && x <= hi` |
| `lerp(a, b, t)` | linear interpolation `a + (b - a) * t` |
| `implies(a, b)` / `xor_bool(a, b)` | logical implication (`!a || b`) and boolean XOR (`a != b`) |

## Multi-Threading, Channels, Mutexes & Atomics (Phase 19 — Natives 81–96)

| Builtin | Description |
|---|---|
| `cpu_count()` | number of logical CPU cores (native 81; works on `pyro`, `go`, `node`, `python`, C VM) |
| `thread_spawn(fn)` / `thread_join(h)` | spawns a real OS-scheduled thread/goroutine and joins its result (natives 82–83; `pyro` Go/C# VM and `go`) |
| `thread_join_all(handles)` | joins an `int[]` of thread handles in order (desugared, 0 natives) |
| `chan_new(cap)` / `chan_send(ch, v)` / `chan_recv(ch)` / `chan_try_recv(ch)` / `chan_close(ch)` | thread-safe CSP channels (natives 84–88) |
| `mutex_new()` / `mutex_lock(m)` / `mutex_unlock(m)` / `with_lock(m, fn)` | mutual exclusion locks (natives 89–91; `with_lock` desugared) |
| `atomic_new(v)` / `atomic_load(a)` / `atomic_store(a, v)` / `atomic_add(a, d)` / `atomic_cas(a, o, n)` | lock-free 64-bit atomics (natives 92–96) |
| `Cryo/lib/threads.cryo` | `parallel_map`, `parallel_for`, `atomic_max`, `atomic_min` |

## Functional Collection & Reliability Helpers (Phase 20 — 0 natives)

All helpers below are lowered in `Cryo/parser.py` and run identically across backends without adding VM natives:

| Builtin | Description |
|---|---|
| `map_merge(a, b)` | returns a new map with all entries of `a` overridden by `b` (also backs `{...a, ...b}` map spread) |
| `take(arr, n)` / `drop(arr, n)` | returns the first `n` elements / all elements after the first `n` |
| `chunk(arr, size)` | splits `arr` into fixed-size sub-arrays (last chunk may be shorter) |
| `unique(arr)` | deduplicates `arr` preserving first-seen order |
| `flatten(arr)` | flattens one level of nested arrays |
| `zip_arr(a, b)` | pairs elements `[a[i], b[i]]` up to `min(len(a), len(b))` |
| `retry(attempts, fn)` | invokes `fn()` up to `attempts` times on thrown exceptions, re-throwing the last error if all attempts fail |

## Game Engine Math, Zero-Copy Typed Buffers & Native Accelerated Graphics (Phase 21 — Natives 97–119)

Designed for multi-threaded 2D/3D game engines running on Pyro VM (`pyro`, Go/C# VMs), `go`, `node`, and `python`. Colors use the same packed ARGB `0xAARRGGBB` format produced by `rgb(r,g,b)` and `rgba(r,g,b,a)`.

| Builtin | ID | Description |
|---|---|---|
| `sin(x)` / `cos(x)` / `tan(x)` / `atan2(y, x)` / `exp(x)` / `log(x)` | 97–102 | hardware floating-point trigonometry and exponential/logarithm |
| `monotonic_us()` | 103 | sub-millisecond monotonic clock (microseconds) for 60/120/240 FPS frame pacing |
| `fbuf_new(len)` / `fbuf_get(h, i)` / `fbuf_set(h, i, v)` / `fbuf_len(h)` / `fbuf_free(h)` | 104–108 | contiguous zero-copy shared `float64` buffers (race-free disjoint writes across OS threads for SoA ECS/physics/vertices) |
| `surf_new(w, h)` / `surf_clear(s, argb)` / `surf_free(s)` | 109–110, 119 | native contiguous `uint32` ARGB framebuffer + `float32` Z-buffer shared across OS threads for tile-parallel rendering |
| `surf_set(s, x, y, argb)` / `surf_get(s, x, y)` | 111–112 | clipped pixel read/write with source-over alpha blending when `a < 255` |
| `surf_rect` / `surf_line` / `surf_circle` | 113–115 | native clipped filled rect, Bresenham line, and scanline circle rasterizers (alpha-blended) |
| `surf_tri(s, coords, argb)` | 116 | native filled triangle rasterizer: 6 coords `[x0,y0,x1,y1,x2,y2]` (2D) or 9 coords `[x0,y0,z0,...]` (3D Z-buffered) |
| `surf_blit(dst, src, dx, dy)` | 117 | clipped alpha-blended sprite/surface blitting |
| `surf_save_bmp(s, path)` | 118 | fast binary 24-bit BMP export (sandbox-gated `fs.write`) |
| `Cryo/lib/threads.cryo` | — | adds `parallel_for_chunked`, `parallel_tiles`, `barrier_new`, `barrier_wait` |
| `Cryo/lib/gfx.cryo` | — | `Vec2`/`Vec3` 3D math, `project_3d`, `draw_mesh_tri_lit`, `color_lerp`, `color_shade`, `FixedClock`, `ecs_integrate_2d` |
| `Cryo/lib/pyro_ai.cryo` | — | `.pyro` inspection/audit/sandbox calls (`pyro_inspect`, `pyro_audit`, `pyro_to_tools_json`, `pyro_ai_safe_call`) and `.pyroa` PYROA v1 verification/decoding (`pyroa_verify`, `pyroa_inspect`, `pyroa_decode`) |

## Production Cryptography, SaaS & Monetary Ledger (Phase 26 — Natives 120–125)

Cross-engine byte-identical cryptographic primitives (Pyro Go VM, Pyro C# VM, `go`, `node`, `python`; explicit refusal on `c`):

| Builtin / Module | ID | Description |
|---|---|---|
| `sha512(s)` | 120 | NIST FIPS 180-4 SHA-512 hex digest (128 chars) |
| `pbkdf2_sha256(pw, salt, iterations, dk_len)` | 121 | RFC 2898 / NIST SP 800-132 PBKDF2-HMAC-SHA256 hex (anti-DoS cap: `1..1,000,000` iterations, `1..64` bytes) |
| `aes_gcm_encrypt(key_hex, plaintext, aad)` | 122 | NIST SP 800-38D AES-256-GCM AEAD with fresh 12-byte CSPRNG nonce (`v1:<nonce>:<ct>:<tag>`, 32 MB cap) |
| `aes_gcm_decrypt(key_hex, ciphertext, aad)` | 123 | Verifies AES-256-GCM key, 16-byte auth tag and AAD; throws catchable `[Cryo Crypto] aes_gcm_decrypt: authentication failed` on tamper |
| `base64url_encode(s)` / `base64url_decode(s)` | 124–125 | RFC 4648 §5 unpadded URL-safe Base64 (UTF-8 lossless; throws catchable error on malformed input) |
| `Cryo/lib/saas.cryo` | — | `password_hash`/`password_verify`, `jwt_sign`/`jwt_verify` (HS256), `apikey_generate`/`apikey_verify`, `rbac_allows`, `webhook_sign`/`webhook_verify` (replay guard), `ratelimit_new`/`ratelimit_allow`, tenant-isolated `vault_seal`/`vault_open`, `saas_plan_limit`/`saas_check_quota` |
| `Cryo/lib/ledger.cryo` | — | Zero-float double-entry monetary ledger (`ledger_new`, `ledger_create_account`, `ledger_balance`, `ledger_transfer` with idempotency keys & SHA-256 audit chain, `ledger_hold`/`ledger_capture`/`ledger_release`, `ledger_audit`), `money_split_fee` (bps), penny-accurate Hamilton `money_allocate`, `money_format`/`micro_format` |

---
title: "Concurrency"
group: "Concurrency & Network"
lead: "`spawn` fires off concurrent work and returns a `future<T>`; `await` collects the result. Go lowers them to goroutines; the Pyro VM runs them on its own scheduler."
---
> Concurrency runs on the **go** and **pyro** backends. `node` and `c` refuse it with a message rather than miscompiling.

## spawn / await

```cryo
fn task(int id) -> int ={
    sleep(30);
    return id * id;
}

future<int> a = spawn task(6);   // fire off
future<int> b = spawn task(7);
int ra = await a;                   // collect
int rb = await b;
print(ra + rb);                     // 36 + 49 = 85
```

## Fan-out: N tasks in parallel

The classic pattern of concurrent calls (e.g. several LLM calls at once):

```cryo
int[] ids = [1, 2, 3, 4, 5];
future<int>[] pending = [];
for (int id in ids) {
    pending.push(spawn task(id));   // fire all at once
}
int sum = 0;
for (future<int> f in pending) {
    sum += await f;                    // collect the results
}
```

## sleep

`sleep(ms)` pauses execution for the given number of milliseconds — useful to simulate I/O and for *backoff*.

## How it runs on each backend

| Backend | How |
| --- | --- |
| `go` | one goroutine per `spawn`; the future is a buffered channel. Real OS-level parallelism |
| `pyro` | one task per `spawn` on the VM's own **cooperative, single-threaded** scheduler |
| `node`, `c` | refused at compile time — `use --backend go or pyro` |

### What the Pyro scheduler does and does not give you

Tasks share the heap and the globals, exactly as goroutines do, but no two are
ever mid-instruction at the same moment. Two things follow:

- **The output is deterministic.** Tasks start in `spawn` order and switch only
  at defined points, so a program prints the same thing on every run.
- **There is no CPU parallelism.** Two tasks that only compute take as long as
  running them one after the other.

The win is on *waiting*, not on computing. `sleep` is a yield point: a task that
sleeps lets the others run, so a fan-out of five 200ms sleeps costs about 200ms
rather than a second.

```cryo
fn t(int n) -> int ={ sleep(200); return n * n; }

int[] ids = [1, 2, 3, 4, 5];
future<int>[] pending = [];
for (int id in ids) { pending.push(spawn t(id)); }
int sum = 0;
for (future<int> f in pending) { sum += await f; }
print(sum);          // 55, after ~200ms and not ~1000ms
```

### `spawn` binds tightly

`spawn` takes a *unary* expression, so `spawn base * 2` means `(spawn base) * 2`
on every backend. Parenthesise anything that is not a plain call:

```cryo
future<int> f = spawn (base * 2);   // what you meant
future<int> g = spawn work(base);   // the common form
```

Variables used inside a `spawn` are captured **by value** on the pyro backend.
A variable that is reassigned later in the enclosing function is refused rather
than captured, because pyro would see the old value and go the new one.

### Deadlock

A cycle of `await`s is reported and the tasks named, rather than hanging:

```
[Cryo Concurrency] deadlock: no task can make progress
  task 0 is awaiting task 3, which has not finished
  task 3 is awaiting task 4, which has not finished
```

### A future holds its value

Awaiting the same future more than once is fine, and gives the same value each
time on every backend that supports concurrency:

```cryo
future<int> f = spawn t();
print(await f);
print(await f);      // the same value again
```

A future is something you look at, not a queue you drain. (This did not always
hold: on the go backend a future used to *be* a channel, so a second `await`
blocked forever while pyro returned the value — fixed in roadmap 12.11.)

### Where the backends still disagree

**The order of interleaved output** between tasks is fixed on pyro and a race on
go. A program whose output depends on that ordering has no stable meaning on the
go backend, so do not rely on it — collect results through `await` instead of
through the order things happen to print.

---

## Real OS Multi-Threading, Channels, Mutexes & Atomics (Phase 19)

Beyond cooperative `spawn`/`await`, Cryo provides **true OS-scheduled multi-core parallelism** on `--backend pyro` (Go VM and C# VM) and `--backend go` (single-threaded `node`/`python` refuse multi-threading with `use --backend pyro or go`, while supporting `cpu_count()`).

### OS Threads (`thread_spawn`, `thread_join`, `thread_join_all`)

Each `thread_spawn(() => ...)` runs on a dedicated OS-scheduled worker thread/goroutine with deep-cloned captured values (data-race-free by construction) and propagates worker exceptions cleanly to `thread_join`:

```cryo
int cores = cpu_count();
int h1 = thread_spawn(() => { return fib(26); });
int h2 = thread_spawn(() => { return fib(26); });
any[] results = thread_join_all([h1, h2]);
```

### Thread-Safe Channels (CSP)

Pass messages safely across OS threads with bounded or unbuffered channels:

```cryo
int ch = chan_new(16);
int producer = thread_spawn(() => {
    chan_send(ch, 42);
    chan_close(ch);
    return 0;
});
any val = chan_recv(ch);           // 42 (returns null when closed & drained)
map<string, any> poll = chan_try_recv(ch);  // non-blocking {ok, value, closed}
thread_join(producer);
```

### Mutexes & `with_lock`

Combine `mutex_lock`/`mutex_unlock` with `defer` or `with_lock` for safe critical sections:

```cryo
int lk = mutex_new();
int tid = thread_spawn(() => {
    mutex_lock(lk);
    defer mutex_unlock(lk);
    return 1;
});
any r = with_lock(lk, () => { return 42; });
```

### Lock-Free 64-bit Atomics

```cryo
int c = atomic_new(0);
atomic_add(c, 1);                  // returns new value
atomic_cas(c, 1, 10);              // true if old == 1
atomic_store(c, 99);
int v = atomic_load(c);            // 99
```

### Structured Parallel Library (`Cryo/lib/threads.cryo`)

Import `Cryo/lib/threads.cryo` for bounded worker-pool patterns:
- `parallel_map(items, workers, fn)` — executes `fn(item)` across `workers` OS threads preserving input order.
- `parallel_for(n, workers, fn)` — distributes indices `0..n` across `workers` OS threads.
- `atomic_max(a, candidate)` / `atomic_min(a, candidate)` — lock-free CAS updates.

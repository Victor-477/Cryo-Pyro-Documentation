---
title: "Control flow"
group: "The Cryo Language"
lead: "`if`/`else`, `while`, `do/while`, the classic `for`, for-each, ranges, `switch` and `break`/`continue`."
---
## if / else

```cryo
if (n < 0) {
    print("negative");
} else if (n == 0) {
    print("zero");
} else {
    print("positive");
}
```

## while and do/while

```cryo
int i = 0;
while (i < 10) { i++; }

do {
    i--;
} while (i > 0);
```

## classic for

```cryo
int sum = 0;
for (int i = 0; i < 5; i++) {
    sum += i;
}
```

## for-each

Iterates over arrays, strings and `keys(map)`:

```cryo
int[] values = [10, 20, 30];
for (int v in values) {
    print(v);
}

map<string, int> estoque = {"apple": 10, "pear": 5};
for (string k, int v in estoque) {   // key and value together
    print("${k}: ${v}");
}

for (string c in "abc") { print(c); }   // iterate characters
```

## ranges

Loop over a range of integers without a manual counter — the `0..n` idiom from Python, Rust, Kotlin and Swift. `..` is **exclusive**, `..=` is **inclusive**:

```cryo
for (int i in 0..5)  { print(i); }   // 0 1 2 3 4
for (int i in 1..=5) { print(i); }   // 1 2 3 4 5

int n = 3;
for (int i in 0..n) { print(i); }    // bound can be any int expression
```

A range lowers to an ordinary counted loop at parse time (`i < b` / `i <= b`), so it costs nothing at runtime and works on **every backend** — including [wasm](#/wasm) and the [native route](#/nativo). The loop variable must be `int`; an empty range (`4..4`) simply does not iterate.

## Iterating maps, and your own types

**Two loop variables mean key and value.** A map is iterated directly:

```cryo
map<string,int> stock = {"bolts": 40, "nuts": 12};

for (string item, int qty in stock) {
    print("${item:<10}${qty:>4}");
}
```

`pairs(m)` means exactly the same thing and reads well when you want to be explicit. Keys need not be strings, `break`/`continue` behave as in any loop, and an empty map simply does not iterate.

One variable gives the **keys**: `for (string item in stock)` is `for (string item in keys(stock))`.

For an **array**, one variable gives the elements and `enumerate` adds the index:

```cryo
for (string step in queue) { print(step); }
for (int i, string step in enumerate(queue)) { print("${i}: ${step}"); }
```

> The two-variable form *means* a map. The parser has no type information at that point, so it cannot tell a map from an array — which is why an array needs `enumerate`. Passing an array to the two-variable form fails in `keys()`, which says so.

### Making your own type iterable

Implement a trait method named **`iter()`** returning a collection, and `for (x in obj)` works on your type — it becomes `for (x in obj.iter())`:

```cryo
trait Iterable {
    fn iter() -> int[];
}

struct Countdown { int n; }

impl Iterable for Countdown {
    fn iter() -> int[] ={
        int[] out = [];
        for (int i = this.n; i > 0; i = i - 1) { out.push(i); }
        return out;
    }
}

Countdown c = Countdown { n: 3 };
for (int x in c) { print("tick ${x}"); }   // 3, 2, 1
```

It applies wherever the receiver's declared type is known — a variable, a function parameter, or a struct literal written in place. The rewrite happens at compile time in the traits pass (the parser has no types), so it costs nothing at run time, and calling `.iter()` yourself is always equivalent.

The rewrite is intentionally conservative: only an identifier with a declared type or a struct literal is rewritten, so ordinary arrays and maps in the same program are untouched. If it ever guessed wrong the result would be a compile error — `iter()` called on an array — rather than a loop that quietly did something else.

See [`example_iteration.cryo`](https://github.com/victorscosta/Pyro_Cryo/blob/main/Cryo/examples/example_iteration.cryo).

## switch / case / default

A `case` without `break`/`return` falls through to the next one — handy for grouping:

```cryo
fn dayName(int d) -> string ={
    switch (d) {
        case 0:
        case 6:
            return "weekend";
        case 1: return "monday";
        default:
            return "weekday";
    }
}
```

## break / continue

```cryo
for (int i = 2; i < n; i++) {
    if (n % i != 0) { continue; }   // skip to the next iteration
    return i;                        // first divisor
}
```

`break` leaves the nearest loop **or `switch`**; `continue` always goes to the
nearest loop. A `match` is not a level of its own: a `break` inside an arm leaves
the loop around it. Leaving a `try` by any of them, or by `return`, runs its
`finally` first.

### Labels

A label names a loop, so that `break` and `continue` can reach past the inner
one:

```cryo
int[][] grid = [[1, 2], [3, 4]];
rows: for (int[] row in grid) {
    for (int v in row) {
        if (v == 2) { continue rows; }
        if (v == 4) { break rows; }
        print(v);
    }
}
```

## `if` as a value

Each branch is one expression, and the `else` is required:

```cryo
int stock = 4;
string level = if (stock == 0) { "none" } else if (stock < 5) { "low" } else { "ok" };
print(level);      // low
```

## Ternary operator

```cryo
bool large = sum > 100 ? true : false;
```

## `defer` (LIFO scope cleanup)

`defer` registers cleanup statements that run in **reverse (LIFO)** order whenever the enclosing block or function exits — including on early `return` and loop `break`/`continue`:

```cryo
fn process(int x) -> int ={
    defer print("cleanup-1");
    defer { print("cleanup-2"); }
    if (x < 0) { return -1; }   // prints cleanup-2, then cleanup-1, then returns -1
    return x * 2;
}
```

## Optional chaining (`?.`)

Safely traverse nullable structs, maps, and arrays without crashing on `null`; composes naturally with `??`:

```cryo
string city = user?.addr?.city ?? "N/A";
int first = xs?.[0] ?? -1;
```

## Value, OR, and Range `match`

In addition to tagged enums, `match` supports scalar literals, OR-patterns (`|`), exclusive/inclusive ranges (`..`/`..=`), and guarded bindings — in both statement and expression forms:

```cryo
string tier = match score {
    -1 => "sentinel",
    n if n < 0 => "neg:" + to_string(n),
    0 => "zero",
    1 | 2 | 3 => "tiny",
    4..10 => "mid",
    10..=20 => "high",
    _ => "huge"
};
```

The alternatives may be enum members too, with or without data. Without a `_`, every member needs an arm:

```cryo
enum Status { OPEN, PAID, CANCELLED }

fn active(Status s) -> bool ={
    match s {
        OPEN | PAID => { return true; }
        CANCELLED => { return false; }
    }
}
```

## Array destructuring

Unpack elements with optional `_` skips and trailing `...T[] rest` slices:

```cryo
[int first, _, int third, ...int[] rest] = [10, 20, 30, 40, 50];
```

## Struct destructuring

Extract typed fields from a struct (with optional `: alias` renaming) in one statement — works across `pyro`, `go`, `node`, and `python`:

```cryo
struct User { string name; int age; }
User u = User { name: "Ada", age: 36 };
{string name, int age: years} = u;
```

## Null-coalescing assignment (`??=`)

Assigns the right-hand side **only when the target is `null`** (lazy evaluation — the RHS is not evaluated if the target is already non-null). Works on local variables, struct fields, and map entries:

```cryo
string? host = null;
host ??= "127.0.0.1";
cfg.port ??= 8080;
headers["x-env"] ??= "prod";
```

## Array and map spread (`...`)

Compose new arrays and maps without mutating the originals:

```cryo
int[] merged = [0, ...batch_a, ...batch_b, 99];
map<string, any> cfg = {...defaults, ...overrides, "region": "LATAM"};
```

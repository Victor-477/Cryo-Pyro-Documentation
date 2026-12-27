---
title: "Types"
group: "The Cryo Language"
lead: "Cryo's primitive, composite and optional types."
---
## Primitives

| Type | Description | Example |
|---|---|---|
| `int` | Signed 64-bit integer | `42`, `0xFF`, `1_000` |
| `number` | Floating point (double) | `3.14`, `19.90` |
| `string` | Dynamic UTF-8 text | `"Ola"` |
| `bool` | Boolean | `true`, `false` |
| `void` | Absence of value (function return) | — |

## Numeric literals

The lexer accepts base prefixes, `_` thousands separators and a decimal exponent:

```cryo
int hex   = 0xFF;        // hexadecimal  -> 255
int bin   = 0b1010;      // binary       -> 10
int oct   = 0o17;        // octal        -> 15
int grand = 1_000_000;   // underscore as separator
number f  = 3.14;
number big   = 6.022e23;  // exponent       -> number
number small = 1.5e-3;    // signed exponent -> 0.0015
number kilo  = 1E3;       // `E` works too; an exponent always makes a number
```

An exponent is read only when a digit follows the `e` (after an optional `+` or
`-`), so `2e` is still the integer `2` followed by the identifier `e`.

## Composites

| Type | Description | Page |
|---|---|---|
| `T[]` | Array of `T` | [Arrays](#/arrays) |
| `map<K, V>` | Map from `K` to `V` | [Maps](#/mapas) |
| `struct` | Record of named fields | [Structs & Enums](#/structs-enums) |
| `enum` | Set of named constants | [Structs & Enums](#/structs-enums) |
| `T?` | Optional (may be `null`) | [Optionals](#/opcionais) |
| `future<T>` | Pending result of `spawn` | [Concurrency](#/concorrencia) |

## Type aliases

`type` gives a type another name. It is the same type, not a new one:

```cryo
type OrderId = int;
type Stock   = map<string, OrderId>;

OrderId id = 7;
Stock s = {"bolt": id};
print(s["bolt"]);
```

## What the compiler checks

Types are checked before any code is generated, on every backend. The check
covers initial values, assignments, arguments, returned values, elements of
arrays and maps, `push` and struct fields:

```text
[Type Error] cannot return string from a function that returns int
  --> orders.cryo:3:5
```

- An `int` is accepted where a `number` is declared, and becomes one. The other
  way needs `to_int`, `floor` or `round`.
- A `T?` is not accepted where a `T` is needed. Test it, give a default with
  `??`, or assert it with `!` — see [Optionals](#/opcionais).
- A function with a return type has to return, or `throw`, on every path. A `try`
  whose `catch` only goes on is a path without a `return`.
- Fields, types and parameters that do not exist are refused, with a suggestion
  when one is close.
- `any` turns the check off for that value. What comes from `json_decode`
  without `as T`, for example, is `any`.

Where the compiler does not know a type it says nothing: a program is never
refused on a guess.

The [self-hosted compiler](#/selfhost) checks the same rules, so `burnout check`
needs no Python for this.

| Code | Meaning |
|---|---|
| `CRY-E0210` | type mismatch |
| `CRY-E0211` | the value may be `null` |
| `CRY-E0212` | unknown type |
| `CRY-E0213` | a path without `return` |

`cryoc explain CRY-E0210` shows an example of each.

## Conversions

Builtins convert between primitive types:

```cryo
string s = to_string(42);      // "42"
int    i = to_int("7");        // 7
number n = to_number("3.14");  // 3.14
```

## Mixed int/number arithmetic

When mixing `int` and `number`, the integer is promoted to floating point before the operation — the result is `number`:

```cryo
int    qty   = 2;
number freight = 12.50 + qty * 6.00;   // qty becomes float -> 24.50
```

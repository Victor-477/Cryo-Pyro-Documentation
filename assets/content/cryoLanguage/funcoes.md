---
title: "Functions"
group: "The Cryo Language"
lead: "Typed functions, recursion and the return type with `->`."
---
## Declaration

The general form is `fn name(params) -> returnType ={ ... }`:

```cryo
fn circleArea(number radius) -> number ={
    return 3.14159 * radius * radius;
}

fn isEven(int n) -> bool ={
    return (n & 1) == 0;
}
```

- Each parameter is `type name`, comma-separated.
- The return type comes after `->`.
- The body opens with **`={`** (see [Basic syntax](#/sintaxe)).

## Recursion & Automatic Tail-Call Optimization (TCO)

Functions can call themselves, including over recursive structs and recursive tagged enums (ADTs):

```cryo
fn factorial(int n) -> int ={
    if (n <= 1) { return 1; }
    return n * factorial(n - 1);
}

// Tail-recursive: Cryo's AST optimizer automatically eliminates
// direct self-tail calls into an O(1)-stack loop across all backends!
fn sum_tail(int n, int acc) -> int ={
    if (n <= 0) { return acc; }
    return sum_tail(n - 1, acc + n);
}

fn gcd_tail(int a, int b) -> int ={
    return b == 0 ? a : gcd_tail(b, a % b);
}
```

Tail-call elimination runs in `Cryo/optimize.py` (`--opt-report` reports `[tail-call]`), allowing 200,000+ tail-recursive iterations without hitting the call-frame limit on Pyro VM, Go, Node, Python, C, C++, or C#.

## Default parameter values

Trailing parameters may declare default expressions, expanded at call sites across all backends:

```cryo
fn greet(string name, string prefix = "Olá", string sep = ", ") -> string ={
    return prefix + sep + name + "!";
}

print(greet("Cryo"));             // Olá, Cryo!
print(greet("Cryo", "Oi"));       // Oi, Cryo!
```

## Named arguments

An argument may name its parameter. Named arguments come after the positional
ones, in any order, and combine with defaults:

```cryo
fn order(int id, int qty = 1, string note = "") -> string ={
    return "${id}/${qty}/${note}";
}

print(order(7, note: "urgent"));      // 7/1/urgent
print(order(qty: 3, id: 8));          // 8/3/
```

An unknown name, a parameter given twice and a missing one are compile errors.
Builtins take their arguments by position only.

## Pipe operator (`|>`)

Chain transformations left-to-right; `x |> f` lowers to `f(x)` and `x |> f(a, b)` lowers to `f(x, a, b)`:

```cryo
int r = 10 |> add(5) |> dbl |> (int x) => x + 1;
string clean = "  cryo  " |> trim |> upper;
```

## `match` as expression

`match` can be used directly in `return match ...`, variable declarations (`T x = match ...`), and assignments (`x = match ...`), including with guards and recursive ADTs:

```cryo
enum Expr { Lit(int), Add(Expr, Expr), Mul(Expr, Expr) }

fn eval(Expr e) -> int ={
    return match e {
        Lit(n) => n,
        Add(l, r) => eval(l) + eval(r),
        Mul(l, r) => eval(l) * eval(r)
    };
}
```

An arm written as a block gives its last expression. An arm may also leave, with
`return`, `throw`, `break` or `continue`:

```cryo
fn tier(int score) -> string ={
    string label = match score {
        n if n < 0 => throw("negative score"),
        0 => "none",
        1..10 => { int left = 10 - score; "low, ${left} to go" }
        _ => "high"
    };
    return label;
}
```

These are the only places where a `match` gives a value: inside another
expression, `print(match x { … })`, it is refused. `var` and `let` cannot take
their type from one either, so write it.

When no arm matches, the variable is what `T x;` would be, and after `return` the
compiler asks for a `_`.

## Returning composites

Functions can return arrays, maps, structs and optionals:

```cryo
struct Product { string name; number price; }

fn search(string sku) -> Product ={
    if (sku == "SKU-1") { return new Product { name: "Headphones", price: 129.90 }; }
    return new Product { name: "Unknown", price: 0.0 };
}

// optional return: may return null
fn price(map<string, number> tab, string k) -> number? ={
    if (has(tab, k)) { return tab[k]; }
    return null;
}
```

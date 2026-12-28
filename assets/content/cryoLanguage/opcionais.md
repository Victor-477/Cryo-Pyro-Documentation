---
title: "Optionals & null-safety"
group: "The Cryo Language"
lead: "The `T?` type models absence of value safely: `??`, the `x!` unwrap and the `x == null` comparison."
---
> Optionals are available on **go**, **node**, **python**, **pyro**, **c**, **c++** and **c#** (`??`, `x!` and `== null`). On **c** a map
> cannot hold optional values (`map<string,int?>`), and the compiler says so.

## Declaring optionals

Append `?` to the type to allow `null`:

```cryo
number? found = null;
string? reading = obterLeitura();
```

## Providing a default with ??

```cryo
number final = found ?? 0.0;       // use 0.0 if found is null
string txt   = reading ?? "empty";
```

## Comparing with null

```cryo
if (found == null) {
    print("not found");
}
```

After the test, the compiler knows the value is there:

```cryo
fn double(int? x) -> int ={
    if (x == null) { return 0; }
    return x * 2;                 // x is an int from here on
}
```

It holds for a variable and for a field (`if (p.name != null) { … }`), in the rest
of a `&&` or `||`, and in a lambda or a comprehension inside the tested block. **go**,
**c** and **c++** keep an `int?` as a pointer; the compiler takes the value out of it where
the test allows.

If the variable is null again by then, printing it, joining it to a string or
comparing it sees the null. Only a use that needs the value stops the program.

Using a `T?` where a `T` is needed, without a test, is a compile error
(`CRY-E0211`).

## Comparing two optionals

`==` compares the values, and null is equal only to null:

```cryo
int? a = 3;
int? b = 3;
print(a == b);       // true
print(a == 4);       // false, and false when a is null
```

## Unwrap with !

`x!` extracts the value of an optional you know is not null:

```cryo
number value = found!;   // assumes found != null
```

> Prefer `??` or the `== null` check when in doubt — the unwrap assumes the value exists (it aborts on null in the Pyro VM).

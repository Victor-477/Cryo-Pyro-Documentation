---
title: "Optionals & null-safety"
group: "The Cryo Language"
lead: "The `T?` type models absence of value safely: `??`, the `x!` unwrap and the `x == null` comparison."
---
> Optionals are available on the **go**, **node** and **pyro** backends (`??`, `x!` and `== null`).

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

> The **go** backend does not use this yet: write `x! * 2` after the test there,
> or `go build` refuses the program. It is right on **node**, **python** and **pyro**.

Using a `T?` where a `T` is needed, without a test, is a compile error
(`CRY-E0211`).

## Unwrap with !

`x!` extracts the value of an optional you know is not null:

```cryo
number value = found!;   // assumes found != null
```

> Prefer `??` or the `== null` check when in doubt — the unwrap assumes the value exists (it aborts on null in the Pyro VM).

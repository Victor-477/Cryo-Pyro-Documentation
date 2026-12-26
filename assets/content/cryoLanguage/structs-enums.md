---
title: "Structs & Enums"
group: "The Cryo Language"
lead: "Records of named fields and sets of constants."
---
## Structs

A `struct` groups typed fields:

```cryo
struct Sensor {
    int    id;
    string name;
    number value;
    bool   active;
}
```

Build with `new` (or directly with `StructName { ... }`) and read or mutate fields with `.`:

```cryo
Sensor s1 = Sensor {
    id:    1,
    name:  "Temperature",
    value: 36.6,
    active: true
};
string name = s1.name;   // "Temperature"

// Field assignment (L-07), compound operators, and ++ / --
s1.value = 40.0;
s1.value += 1.5;
s1.id++;
print(s1.value);         // 41.5
```

Nested structs (`a.b.c = x`), struct arrays (`arr[i].value = x`), and `this.field = x` inside `impl` methods all mutate fields in place:

```cryo
impl Sensor {
    fn calibrate(number target) -> void ={
        this.value = target;
    }
}
```

### Fields left out, and field defaults

A field may declare a default. A field you leave out of the literal gets its
default, or else the **zero of its type** — `0`, `0.0`, `""`, `false`, `[]`,
`{}`, the first member of a plain enum, and `null` for everything else. The same
goes for a variable declared without a value.

```cryo
struct Order {
    int    id;
    string status = "OPEN";
    int[]  items;
    int?   approved_by;
}

Order o = Order { id: 7 };
print(o.status);                 // OPEN
print(len(o.items));             // 0
print(o.approved_by == null);    // true
```

### Copying with changes: `...base`

`...base` first in a literal copies every field you do not name. `base` is
evaluated once and is not modified:

```cryo
Order closed = Order { ...o, status: "CLOSED" };
print(o.status);        // OPEN
print(closed.id);       // 7
```

The copy is shallow: an array field is the same array in both.

### Reference semantics on function calls

Structs have **reference semantics** across every backend (`pyro`, `go`, `node`, `c`, `cpp`, `csharp`). Passing a struct to a function passes a handle to the same instance, so field mutations inside the callee are visible to the caller:

```cryo
fn resetSensor(Sensor s) -> void ={
    s.value = 0.0;
    s.active = false;
}

resetSensor(s1);
print(s1.value);         // 0
print(s1.active);        // false
```

> Structs can be **serialized to JSON** with `json_encode` and rebuilt with `json_decode ... as T`. See [Native JSON](#/json).

## Enums

An `enum` defines named constants. A member can be written three ways, and all
three mean the same value:

```cryo
enum Level { LOW, MEDIUM, HIGH }

Level a = Level_HIGH;    // qualified with an underscore
Level b = Level.HIGH;    // qualified with a dot
Level c = HIGH;          // bare, when nothing else declares that name
```

A variable of the same name shadows the member, and a struct field keeps its
own meaning — `p.RED` reads the field even if an enum also declares `RED`.

Members are referenced as `Enum_MEMBER`:

```cryo
enum Level { LOW, MEDIUM, HIGH }

fn descLevel(Level nv) -> string ={
    switch (nv) {
        case Level_HIGH:  return "HIGH";
        case Level_MEDIUM: return "MEDIUM";
        default:          return "LOW";
    }
}

string txt = descLevel(Level_HIGH);
```

### Two enums with the same member

When two enums share a member name, the bare name means the one that **fits the
place it is used in**: the declared type of the variable, parameter, return
value, or the other side of `==`, a `switch` or a `match`.

```cryo
enum Order  { OPEN, DONE }
enum Ticket { NEW, DONE, OPEN }

fn show(Ticket t) -> string ={
    switch (t) {
        case OPEN: return "open ticket";
        default:   return "other";
    }
}

Order  o = OPEN;      // Order_OPEN
Ticket t = OPEN;      // Ticket_OPEN
print(show(OPEN));    // open ticket
```

Where nothing says which one is meant (`var x = OPEN;`), it is the enum declared
last; write `Order.OPEN` to choose.

## Reflection

These are resolved by the compiler, so they cost nothing at run time and work on
every backend:

| Call | Result |
|---|---|
| `fields_of(Struct)` | `string[]` with the field names, in order |
| `members_of(Enum)` | an array with every member of a plain enum |
| `name_of(value)` | the member name of an enum value |
| `parse_enum(Enum, text)` | the member called `text`, or `null` |

```cryo
struct Item { int id; string name; }
enum Color { GREEN, BLUE }

print(join(fields_of(Item), ","));                  // id,name
for (Color c in members_of(Color)) { print(name_of(c)); }
print(parse_enum(Color, "PINK") == null);           // true
```

## Coverage by backend

Structs work on all backends (with restrictions on `asm`); enums are on go/c/node/pyro. See the [backend matrix](#/backends).

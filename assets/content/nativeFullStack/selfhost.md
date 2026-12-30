---
title: "Self-hosting"
group: "Native & Full-Stack"
lead: "The Cryo→Pyro compiler is **written in Cryo**. It runs on the Pyro VM, compiles its own source, and reaches a fixed point."
---
A language is self-hosting when its compiler is written in itself. Cryo's lives in `cryo/selfhost/`:

| File | Role |
|---|---|
| `lexer.cryo` | tokenizer — produces a token stream byte-identical to `cryo/lexer.py` |
| `parser.cryo` | recursive-descent parser — its AST is checked against the reference parser's, statement by statement |
| `lower.cryo` | turns the newer syntax into the older one, on the token stream: aliases, named arguments, defaults, labels, `if` as a value, `...base`, reflection. It knows the type of everything it reads, and has it checked |
| `modules.cryo` | puts the modules together: `m::name` and the names two modules share |
| `generics.cryo` | writes one copy of a generic function or struct for each list of types, and turns each `impl` method into a function |
| `check.cryo` | the type checker: what fits where, what a builtin gives, what a null check proves |
| `semantic.cryo` | the analyser: undeclared names, unknown functions, argument counts, `break` outside a loop |
| `scopes.cryo` | gives each variable a name of its own, and turns a lambda into a function with what it captures |
| `helpers.cryo` | the builtins written in Cryo (`parse_int`, `capitalize`, `filter`, …), generated from the reference's by `gen_helpers.py` |
| `codegen.cryo` | single-pass generator emitting a valid PYRO v3 binary |
| `pyroc.cryo` | full standalone native CLI (`run`, `build`, `bundle`, `check`, `dis`, `tokens`, `test`) |

## Standalone native toolchain — zero Python, Go, Node or C required

Bootstrap once into a single self-contained native executable (`build/cryoc_native.exe`):

```bash
python Burnout/cryoc.py build-self --verify
```

From then on, **`cryoc_native.exe`** runs on any machine with **no Python, Go, Node.js, or C compiler installed**:

```bash
build/cryoc_native.exe run app.cryo arg1 arg2     # resolve imports, compile & execute in-process
build/cryoc_native.exe build app.cryo -o app.pyro # compile to .pyro bytecode
build/cryoc_native.exe bundle app.cryo -o app.exe # emit standalone native executable (PYROBND1)
build/cryoc_native.exe check app.cryo             # syntax, types and names, without compiling
build/cryoc_native.exe dis app.pyro               # disassemble .pyro bytecode
build/cryoc_native.exe inspect app.pyro --json    # AI-ready structured .pyro inspection
build/cryoc_native.exe audit app.pyro             # static bytecode security capability audit
build/cryoc_native.exe call app.pyro add 19 23    # directly call an exported function in .pyro
build/cryoc_native.exe tokens app.cryo            # dump lexer tokens
build/cryoc_native.exe test suite.cryo            # discover & run `test fn` declarations
```

`cryoc_native.exe` resolves recursive `import "file.cryo"` directives in pure Cryo, executes compiled `.pyro` programs in-process via `run_pyro()` (native 77), and bundles standalone executables natively by reading its own VM image via `self_exe()` + `read_bytes()` (natives 75–76), stripping its `PYROBND1` trailer, and appending the new program's bytecode. It can even re-compile and re-bundle its own source (`cryoc_native.exe bundle Cryo/selfhost/pyroc.cryo -o cryoc_stage2.exe`) with `PATH=""`.

Legacy 2-arg invocation on a plain VM binary is still supported:

```bash
build/pyrovm build/pyroc.pyro app.cryo app.pyro
```

## The fixed point

Self-hosting is only meaningful if it is **stable**. The test is a fixed point: take the self-hosted codegen, and build it two ways —

1. **A** — compiled by the reference Python compiler;
2. **B** — compiled by the self-hosted compiler itself.

Then use each to compile the same program. If the two `.pyro` outputs are byte-identical (`sha256(P_A) == sha256(P_B)`), the compiler is a genuine fixed point rather than something that merely happens to run. `burnout/tests/test_bootstrap.py` asserts exactly this on a program exercising recursion, enums + `match`, ternaries, loops, `break`/`continue`, containers, interpolation and bitwise operators.

All **three** routes agree byte-for-byte: the Python front-end, the self-hosted compiler on the VM, and the self-hosted compiler as a native binary — including when compiling its own 23 KB `codegen.cryo`.

> Why it matters beyond the milestone: the self-hosted compiler is the most demanding Cryo program that exists, so it exercises the VM far harder than any test. Several latent runtime bugs were found precisely because its output stopped being byte-identical.

## How the parser is checked

The reference parser (`cryo/parser.py`) is the **oracle**. Both parsers read the
same source, each AST is serialized to the same S-expression, and the two
strings must be equal — statement by statement.

This matters more than it sounds. "It did not crash" is otherwise the only thing
a parser can be checked for, and a parser that quietly drops a clause still
produces output. Comparing against an oracle catches the failures that *look*
like success:

- **Stacked `case` labels are one case, not two.** `case 1: case 2: body` is a
  single case with two values in the reference. Emitting two cases parses the
  same source into a different tree and still runs.
- **`as` binds looser than `||`.** `a || b as int` casts the whole disjunction.
  A cast level placed anywhere else in the precedence chain still parses.

The self-hosted parser covers statements, the full precedence chain, postfix and
slices, string interpolation, `try`/`catch`/`finally`, `switch`, lambdas, map
literals, casts, imports, traits, `spawn`/`await`, and generics — type
parameters with bounds (`fn m<T: Ord>`) and explicit type arguments at a call
site (`id<int>(42)`). It also covers what [Phase 28](#/roadmap) added: `type`
aliases, `var`/`let`, named arguments and defaults, `if` as a value, loop labels,
text blocks, field defaults, `...base`, module names (`g::X`) and `impl`.

Two of those need a lookahead rather than a leading token, and both have tests
for exactly that reason: `(x) => …` is a lambda but `(a + b)` is grouping, and
`id<int>(…)` takes type arguments but `a < b` is a comparison. In each case only
the token after the matching bracket decides, and the wrong choice still
parses.

Three behaviours are **desugarings** rather than shapes, and are reproduced
rather than parsed literally, because the reference lowers them too: a range
for-loop becomes a C-style `for`, an interpolated string becomes a
concatenation, and a lambda's `=> expr` becomes a body of `return expr`.

## One lowering, then one pass

The generator reads the tokens once and writes bytecode as it goes, so it has
nowhere to look up a type or a declaration that comes later. `lower.cryo` runs
before it and rewrites the program into forms it already knows:

```cryo
type Id = int;
struct Item { Id id; number price = 1; }
fn total(Item it, int qty = 1) -> number ={ return it.price * qty; }

outer: for (Item it in items) {
    print(total(qty: 2, it: Item { ...it, price: 3 }));
    while (true) { break outer; }
}
```

After it there is no alias, no name on an argument, no default left out and no
label; `Item { ...it, price: 3 }` is a call to a function that copies the fields.
`burnout/tests/test_selfhost_syntax.py` compiles the same programs with both
compilers and compares what they print.

### Generics, traits and methods

Before anything reads a type, `generics.cryo` writes them out:

```cryo
trait Show { fn show() -> string; }
struct Box<T> { T value; }
struct User { string name; }
impl Show for User { fn show() -> string ={ return this.name; } }

fn first<T: Show>(Box<T> b) -> string ={ return b.value.show(); }

print(first<User>(Box<User> { value: User { name: "Ana" } }));
```

| Written | Compiled |
|---|---|
| `Box<User>` | the struct `Box__User` |
| `first<User>(…)` | the function `first__User`, a copy with `User` for `T` |
| the method `show` of `User` | the function `User__show`, whose first parameter is `this` |
| `x.show()` | the `show` of the type `x` has, never the first one with that name |
| `Show.show(x)` | the same as `x.show()` |

Each copy is checked with its own types, so an error in `first<User>` is found
where a build needs it. A message writes the names as `Box::User` and `User::show`.

## The type checker

The program is checked while it is lowered, with the rules of
[Types](#/tipos) and the words of the reference compiler:

```text
error[CRY-E0210]: cannot pass string as argument 1 of 'double', which is int
  --> orders.cryo:6:9
   6 |   print(double(name));
     |         ^^^^^^
  help: convert it with to_int(…)
```

It follows what a null check proves, in the branch and in the statements after
an early `return`, `throw`, `break` or `continue`; it knows the type of a lambda's
parameters, of what `map`, `filter` and `reduce` give back, of a pipe, of a
destructured field and of the names in a `match` arm. An error in an imported
module is shown in that module's file.

`check` reads a program with generics twice: as it is written, so that a generic
function nobody calls is checked too, and then with each copy and each method in
place, as `build` does.

One test holds it to the reference. `burnout/tests/test_selfhost_types.py` gives
more than a hundred programs to both, and the first error has to be
the same, on the same line. It also compares the signature of every builtin the reference writes in
Cryo, so a new one cannot be forgotten here.

## What it does not compile yet

It **refuses** each of these by name, and the reference compiler takes them:

- a lambda that uses a variable assigned again after its declaration;
- `?.`, `x?`, format specs, `spawn`/`await`, `defer`;
- `skill`, `permissions` and foreign blocks.

It compiles a function that ends by calling itself as a plain call. The reference
turns it into a loop, so a recursion thousands of calls deep overflows the stack
only here.

`check` finds a bracket without its pair and an argument without its comma. Other
text that the reference refuses as a syntax error, such as `;;`, may pass it.

## Errors, not just successes

A self-hosted compiler is only finished when it agrees with the reference on
what is an **error**. Until roadmap 13.2 this one had no analyser at all, so it
emitted bytecode for anything it could parse:

```cryo
print(x);        // x is undeclared
```

The reference rejects that. The self-hosted compiler used to compile it, run it,
and print `0` — and for an unknown function it emitted a call to function index
65535, which killed the VM outright. A compiler that turns a typo into a silent
`0` is worse than one that cannot compile the file, because nothing tells you to
look.

The checks are deliberately the *reference's*, with the same words. A valid
program that the native compiler refuses with a made-up error is worse than one it
says it cannot compile yet, so where it does not know a type it says nothing.
There are two places where it sees more, and both are real mistakes: a parameter's
default is checked where it is declared, not only where a call leaves it out, and
the two names of `for (k, v in pairs(m))` have their types.

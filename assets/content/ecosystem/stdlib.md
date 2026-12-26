---
title: "Standard library (@std)"
group: "Ecosystem"
lead: "Modules that ship with the compiler: tests, text, CSV, paths, validation, configuration, tables, command lines, logging and collections. Import one by name; there is nothing to install."
---
## Importing a module

```cryo
import "@std/text.cryo"

print(text_slug("Ação & Reação"));        // acao-reacao
```

`@std` needs no `cryo.toml`. Names are prefixed (`text_`, `csv_`, `is_`, `arr_`…)
so that a plain import stays out of your code's way; `import "@std/text.cryo" as t;` works
too, and then the call is `t::text_slug(…)`.

An unknown module is refused with the list of the ones that exist, a path that
leaves the library (`@std/../x.cryo`) is refused, and a dependency cannot be
called `std`: the name always means the library that came with the compiler.

| Module | For |
| --- | --- |
| `testing.cryo` | assertions that say what differed |
| `text.cryo` | slugs, case styles, wrapping, templates, "did you mean" |
| `csv.cryo` | reading and writing CSV |
| `path.cryo` | joining and normalising paths |
| `validate.cryo` | CPF, CNPJ, CEP, e-mail, URL, IPv4, UUID, dates, cards |
| `config.cryo` | `.env` and `.ini` files, typed reads |
| `table.cryo` | aligned text and Markdown tables |
| `cli.cryo` | command-line options, with `--help` |
| `log.cryo` | levelled logs, as text or JSON |
| `collections.cryo` | map, filter, sort, group… over any type |

`math`, `threads`, `gfx`, `store`, `saas`, `ledger` and `pyro_ai` were already in
the directory and are imported the same way.

## Which backends

The library is plain Cryo. Its test suites run on `pyro`, `go`, `node` and
`python`. On the others, what decides is the features a module uses:

| Module | `pyro` `go` `node` `python` | `cpp` | `csharp` | `c` |
| --- | --- | --- | --- | --- |
| `text`, `path`, `validate` | yes | yes | yes | yes |
| `csv`, `config`, `table`, `cli` | yes | yes | yes | no |
| `collections` | yes | yes | no | no |
| `testing`, `log` | yes | no | no | no |

Where it says no, compilation stops: the backend lacks function values, the
`any` type, `json_encode` or `now_ms`.

The [playground](#/playground) and `cryoc_native` run the self-hosted compiler,
which does not have string helpers such as `chars` and `last_index_of` yet.
Modules that use them (`text`, `csv`, `path`, `validate`, `config`, `table`,
`cli`) need the reference compiler, `cryoc.py`.

## collections

The type arguments are written out: `arr_map<From,To>`.

```cryo
import "@std/collections.cryo"

struct Sale { string city; number amount; }

Sale[] sales = [
    Sale { city: "Recife", amount: 30.0 },
    Sale { city: "Natal", amount: 12.5 },
    Sale { city: "Recife", amount: 7.5 }
];

string[] cities = arr_map<Sale,string>(sales, (Sale s) => s.city);
Sale[] big = arr_filter<Sale>(sales, (Sale s) => s.amount > 10.0);
Sale[] sorted = arr_sort_by<Sale>(sales, (Sale a, Sale b) => a.amount < b.amount);
map<string,Sale[]> by_city = arr_group_by<Sale>(sales, (Sale s) => s.city);

print(join(cities, ","));                                              // Recife,Natal,Recife
print(len(big));                                                       // 2
print(sorted[0].city);                                                 // Recife
print(arr_sum_by<Sale>(by_city["Recife"], (Sale s) => s.amount));      // 37.5
```

| Function | Returns |
| --- | --- |
| `arr_map<T,U>(xs, f)` · `arr_filter<T>(xs, keep)` · `arr_reduce<T,A>(xs, start, f)` | the usual three |
| `arr_find<T>(xs, test)` | index of the first match, or `-1` |
| `arr_any<T>(xs, test)` · `arr_all<T>(xs, test)` | `bool` |
| `arr_sort_by<T>(xs, less)` | a new array; elements that tie keep their order |
| `arr_group_by<T>(xs, key)` · `arr_count_by<T>(xs, key)` · `arr_index_by<T>(xs, key)` | a map by text key |
| `arr_sum_by<T>(xs, value)` | `number` |
| `arr_union<T>(a, b)` · `arr_intersect<T>(a, b)` · `arr_difference<T>(a, b)` | a new array |

## csv and table

```cryo
import "@std/csv.cryo"
import "@std/table.cryo"

map<string,string>[] rows = csv_records("name;qty\nCoffee;2\n\"Bread; sliced\";10\n", ";");
print(rows[1]["name"]);                   // Bread; sliced

print(table_text(["item", "qty"], [["Coffee", "2"], ["Bread", "10"]]));
// item    qty
// ------  ---
// Coffee    2
// Bread    10
```

`csv_parse(text, sep)` gives the raw cells, `csv_records` one map per line keyed
by the header, and `csv_format` / `csv_from_records` go the other way, quoting
what needs it. Before exporting text that **other people typed** to a file meant
for a spreadsheet, pass each cell through `csv_safe_cell`: a cell starting with
`=` is a formula there. `table_markdown` takes the same arguments as
`table_text`.

## text

| Function | Example |
| --- | --- |
| `text_slug(s)` | `"Olá, Mundo!"` → `ola-mundo` |
| `text_snake` · `text_kebab` · `text_pascal` · `text_camel` | `"user name"` → `user_name`, `user-name`, `UserName`, `userName` |
| `text_unaccent(s)` · `text_words(s)` | `"ação"` → `acao` |
| `text_truncate(s, max, tail)` · `text_wrap(s, width)` · `text_indent(s, prefix)` | layout |
| `text_render(template, vars)` | fills in `{{name}}` |
| `text_render_html(template, vars)` · `text_escape_html(s)` | the same, with the values escaped |
| `text_distance(a, b)` · `text_closest(word, options)` | edit distance, for "did you mean" |

Use `text_render_html` whenever the result is a page: `text_render` inserts the
values as they are.

## validate

```cryo
import "@std/validate.cryo"

print(is_cpf("529.982.247-25"));          // true
print(is_cnpj("12.ABC.345/01DE-35"));     // true  (the alphanumeric format)
print(format_cep("01310100"));            // 01310-100
print(is_iso_date("2023-02-29"));         // false
```

Also `is_cep`, `format_cpf`, `format_cnpj`, `is_email`, `is_url`, `is_ipv4`,
`is_uuid` and `is_card_number`. They check form and check digits. They cannot
tell you that a document, a mailbox or a card exists.

## cli

```cryo
import "@std/cli.cryo"

CliSpec spec = cli_new("greet", "Says hello");
cli_flag(spec, "loud", "l", "in capitals");
cli_option(spec, "times", "n", "1", "how many times");
cli_positional(spec, "name", "who to greet", true);

CliArgs a = cli_parse(spec, ["--times=2", "-l", "Ana"]);     // args() in a real program
if (a.help) { print(cli_help(spec)); }
else if (a.error != "") { print(a.error); }
else {
    string who = a.values["name"];
    if (a.flags["loud"]) { who = upper(who); }
    print(repeat("hello ${who} ", to_int(a.values["times"])));   // hello ANA hello ANA
}
```

Options and named positionals arrive in `a.values`, extra positionals in
`a.rest`. `cli_parse` never ends the program: a mistake arrives in `a.error`, and a
mistyped option gets a suggestion.

## config

```cryo
import "@std/config.cryo"

map<string,string> cfg = dotenv_parse("PORT=8080\nDEBUG=yes\nHOSTS=a, b\n");
print(config_int(cfg, "PORT", 80));                  // 8080
print(config_bool(cfg, "DEBUG", false));             // true
print(join(config_list(cfg, "HOSTS"), "|"));         // a|b
```

`ini_parse` reads sections, as `section.key`. A missing key gives the fallback; `config_require` throws instead. A
value that is present but malformed, such as `PORT=abc`, throws too: a typing
mistake should not silently become the default.

## log

```cryo
import "@std/log.cryo"

log_set_level("info");
log_info("order placed", {"id": "42"});
log_debug("not shown", {});
log_set_json(true);                       // one JSON object per line from here on
```

## path

```cryo
import "@std/path.cryo"

print(path_join("data/in", "../out.csv"));           // data/out.csv
print(path_stem("reports/2026.tar.gz"));             // 2026.tar
print(path_is_inside("uploads", "../etc/passwd"));   // false
```

Also `path_normalize`, `path_join_all`, `path_base`, `path_dir`, `path_ext` and
`path_is_abs`. They work on the text of a path and never touch the disk, so
`path_is_inside` does not see symbolic links.

## testing

```cryo
import "@std/testing.cryo"

test fn totals() ={
    assert_eq(2 + 2, 4, "sum");
    assert_close(0.1 + 0.2, 0.3, 0.000001, "float");
    assert_throws(() => { int[] a = [1]; print(a[4]); }, "out of bounds", "bad index");
}
```

A failure prints both values. Also `assert_ne`, `assert_true`, `assert_false` and
`assert_contains`. See [Testing](#/testes).

## A complete example

[`example_std.cryo`](https://github.com/Victor-477/Cryo/blob/main/examples/example_std.cryo)
reads a CSV, drops the lines with an invalid CNPJ, groups by customer and prints
a table.

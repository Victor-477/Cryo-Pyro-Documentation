# Gramática Formal da Linguagem Cryo (EBNF)

Especificação formal (Extended Backus–Naur Form) da sintaxe da linguagem **Cryo v1.1.0**, espelhando diretamente `Cryo/lexer.py` e `Cryo/parser.py`. Todos os blocos `cryo` desta página são validados automaticamente contra o parser de referência (`Burnout/tests/test_grammar_ebnf.py`).

---

## 1. Estrutura Léxica

```ebnf
identifier   = ( letter | "_" ) { letter | digit | "_" } ;
int_lit      = decimal_digits
             | "0x" hex_digits
             | "0b" bin_digits
             | "0o" oct_digits ;
float_lit    = decimal_digits "." decimal_digits [ ("e" | "E") ["+" | "-"] decimal_digits ] ;
string_lit   = '"' { string_char | escape_seq | "${" interpolation "}" } '"'
             | '"""' newline { string_char | newline | escape_seq | "${" interpolation "}" } '"""' ;
escape_seq   = "\\" ( "n" | "r" | "t" | "\\" | '"' | "$" | "0" ) ;
bool_lit     = "true" | "false" ;
null_lit     = "null" ;
line_comment = "//" { any_char_except_newline } ;
block_comment= "/*" { any_char } "*/" ;
```

```cryo
int dec_n = 42;
int hex_n = 0xFF;
int bin_n = 0b1010;
number pi = 3.14159;
bool flag = true;
string msg = "valor: ${dec_n:>4d}";
```

---

## 2. Sistema de Tipos

```ebnf
type         = base_type { "[]" } [ "?" ] ;
base_type    = "int" | "number" | "decimal" | "string" | "bool" | "void" | "any"
             | "map" "<" type "," type ">"
             | "future" "<" type ">"
             | "fn" "(" [ type { "," type } ] ")" [ "->" type ]
             | "(" type ")"
             | identifier [ "::" identifier ] [ "<" type { "," type } ">" ] ;
```

```cryo
int a = 1;
number b = 2.5;
decimal preco = dec("19.99");
string? opt = null;
int[] nums = [1, 2, 3];
map<string, int> mapa = {"a": 1};
fn(int) -> int dobro = (int x) => x * 2;
```

---

## 3. Declarações de Topo

```ebnf
program      = { top_stmt } EOF ;
top_stmt     = [ "pub" ] ( fn_decl | tool_decl | test_decl | struct_decl
                         | enum_decl | trait_decl | const_decl | type_decl )
             | impl_decl | skill_decl | permissions_decl
             | import_stmt | library_stmt | stmt ;

type_params  = "<" type_param { "," type_param } ">" ;
type_param   = identifier [ ":" identifier ] ;

fn_decl      = "fn" identifier [ type_params ] "(" [ param_list ] ")"
               [ "->" type ] ( "={" { stmt } "}" | "{" { stmt } "}" ) ;
tool_decl    = "tool" fn_decl ;
test_decl    = "test" "fn" identifier "(" ")" ( "={" { stmt } "}" | "{" { stmt } "}" ) ;
param_list   = param { "," param } ;
param        = type identifier [ "=" expr ] ;
type_decl    = "type" identifier "=" type ";" ;

struct_decl  = ( "struct" | "schema" ) identifier [ type_params ]
               "{" { type identifier [ "=" expr ] ";" } "}" ;

enum_decl    = "enum" identifier "{" enum_member { "," enum_member } [ "," ] "}" ;
enum_member  = identifier [ "(" type { "," type } ")" ] ;

trait_decl   = "trait" identifier "{" { "fn" identifier "(" [ param_list ] ")" [ "->" type ] ";" } "}" ;
impl_decl    = "impl" ( qualified "for" identifier | identifier ) "{" { fn_decl } "}" ;

qualified    = [ identifier "::" ] identifier ;

const_decl   = "const" type identifier "=" expr [ ";" ] ;
import_stmt  = "import" string_lit [ "as" identifier ] [ ";" ]
             | "import" ">" identifier "<" [ ";" ] ;
library_stmt = "library" ">" identifier identifier "<" [ ";" ] ;
```

```cryo
pub const int MAX_ITENS = 100;

pub trait Exibivel {
    fn resumo() -> string;
}

pub struct Produto {
    int id;
    decimal preco;
}

impl Exibivel for Produto {
    fn resumo() -> string ={
        return to_string(this.id) + ":" + dec_to_string(this.preco, 2);
    }
}

pub enum Resultado {
    Ok(int),
    Err(string)
}

pub fn identidade<T>(T x) -> T ={
    return x;
}

test fn exemplo_gramatica() ={
    assert(identidade<int>(7) == 7, "ok");
}
```

---

## 4. Comandos e Controle de Fluxo

```ebnf
stmt         = var_decl | assignment | field_assign | index_assign
             | compound_assign | increment | if_stmt | while_stmt
             | do_while_stmt | for_stmt | switch_stmt | match_stmt
             | try_stmt | return_stmt | assert_stmt | safety_block
             | "break" [ identifier ] ";" | "continue" [ identifier ] ";"
             | identifier ":" ( while_stmt | do_while_stmt | for_stmt )
             | foreign_block | expr ";" ;

var_decl     = type identifier [ "=" expr ] ";"
             | ( "var" | "let" ) identifier "=" expr ";" ;
assignment   = identifier "=" expr ";" ;
field_assign = postfix "." identifier ( "=" | "+=" | "-=" | "*=" | "/=" | "%=" ) expr ";"
             | postfix "." identifier ( "++" | "--" ) ";" ;
index_assign = postfix "[" expr "]" "=" expr ";" ;
compound_assign = identifier ( "+=" | "-=" | "*=" | "/=" | "%=" ) expr ";" ;
increment    = identifier ( "++" | "--" ) ";" ;

if_stmt      = "if" "(" expr ")" block [ "else" ( if_stmt | block ) ] ;
while_stmt   = "while" "(" expr ")" block ;
do_while_stmt= "do" block "while" "(" expr ")" ";" ;
for_stmt     = "for" "(" for_init ";" [ expr ] ";" [ for_upd ] ")" block
             | "for" "(" type identifier "in" expr [ ( ".." | "..=" ) expr ] ")" block
             | "for" "(" identifier "," identifier "in" expr ")" block ;

switch_stmt  = "switch" "(" expr ")" "{" { "case" expr ":" { stmt } }
               [ "default" ":" { stmt } ] "}" ;
match_stmt   = "match" expr "{" { match_arm } "}" ;
match_arm    = ( "_" | qualified [ "(" [ identifier { "," identifier } ] ")" ] )
               [ "if" expr ] "=>" block ;

try_stmt     = "try" block [ "catch" "(" [ type ] identifier ")" block ]
               [ "finally" block ] ;
assert_stmt  = "assert" "(" expr [ "," expr ] ")" ";" ;
safety_block = ( "safe" | "unsafe" ) block ;
block        = "{" { stmt } "}" ;
```

```cryo
struct Sensor { int id; number valor; }

fn fluxo(int n) -> int ={
    Sensor s = Sensor { id: 1, valor: 36.5 };
    s.valor += 3.5;
    int soma = 0;
    for (int i in 0..n) {
        if (i == 2) { continue; }
        soma += i;
    }
    int k = 0;
    while (k < 2) {
        k++;
    }
    switch (k) {
        case 2: soma += 10;
        default: soma += 0;
    }
    try {
        assert(soma >= 0, "positivo");
    } catch (string e) {
        print(e);
    } finally {
        soma += 1;
    }
    return soma;
}
```

---

## 5. Expressões e Precedência

Da menor para a maior precedência:

```ebnf
expr         = if_expr | ternary ;
if_expr      = "if" "(" expr ")" "{" expr "}" "else" ( if_expr | "{" expr "}" ) ;
arg_list     = arg { "," arg } ;
arg          = [ identifier ":" ] expr ;
ternary      = logical_or [ "?" expr ":" ternary ] ;
logical_or   = logical_and { "||" logical_and } ;
logical_and  = coalesce { "&&" coalesce } ;
coalesce     = bit_or { "??" bit_or } ;
bit_or       = bit_xor { "|" bit_xor } ;
bit_xor      = bit_and { "^" bit_and } ;
bit_and      = equality { "&" equality } ;
equality     = comparison { ( "==" | "!=" ) comparison } ;
comparison   = shift { ( "<" | "<=" | ">" | ">=" ) shift } ;
shift        = additive { ( "<<" | ">>" ) additive } ;
additive     = multiplicative { ( "+" | "-" ) multiplicative } ;
multiplicative = cast { ( "*" | "/" | "%" ) cast } ;
cast         = unary [ "as" type ] ;
unary        = ( "!" | "~" | "-" ) unary | "spawn" expr | "await" unary | postfix ;
postfix      = primary { "(" [ arg_list ] ")"
                       | "[" expr [ ( ".." | "..=" ) [ expr ] ] "]"
                       | "." identifier [ "(" [ arg_list ] ")" ]
                       | "!" | "?" } ;
primary      = literal | identifier | "(" expr ")" | lambda
             | array_lit | list_comp | map_lit | map_comp | struct_init ;
lambda       = "(" [ param_list ] ")" [ "->" type ] "=>" ( block | expr ) ;
list_comp    = "[" expr "for" identifier "in" expr [ "if" expr ] "]" ;
map_comp     = "{" expr ":" expr "for" identifier "in" expr [ "if" expr ] "}" ;
struct_init  = [ "new" ] identifier [ "<" type { "," type } ">" ]
               "{" [ "..." expr [ "," ] ] [ identifier ":" expr { "," identifier ":" expr } [ "," ] ] "}" ;
```

```cryo
int[] base = [1, 2, 3, 4, 5];
int[] pares = [x * 2 for x in base if x % 2 == 0];
int[] fatia = base[1..4];
int? talvez = null;
int v = talvez ?? 10;
int r = (v > 5) ? v * 2 : 0;
string faixa = if (r > 10) { "alta" } else { "baixa" };

type Codigo = int;
struct Item { Codigo id; int qtd = 1; }
fn novo(Codigo id, int qtd = 1) -> Item ={ return Item { id: id, qtd: qtd }; }
Item a = novo(7, qtd: 3);
Item b = Item { ...a, id: 8 };
var total = a.qtd + b.qtd;

linhas: for (var i = 0; i < 3; i++) {
    for (int x in base) {
        if (x == 2) { continue linhas; }
        if (x == 4) { break linhas; }
    }
}

string texto = """
    total: ${total}
    """;
```

---

## 6. Blocos Estrangeiros e Concorrência

```ebnf
foreign_block = ">" identifier "(" foreign_body ")" [ "<" [ struct_params ] ">" ] ;
struct_params = identifier "=" identifier { "," identifier "=" identifier } ;
```

```cryo
import >Python<
fn bloco_py() ={
    >Python( print("ok") )
}
```

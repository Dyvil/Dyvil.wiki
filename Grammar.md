This page is meant to describe the grammar of a Dyvil file. The following syntax is used for this:

# Grammar Format

- Rules: Rules are written in the form `name : value` and can be referenced by name.
- Literals: Literal Tokens are denoted with `''` or `""`. Example: `myRule : myRule '.' myRule
- Optionals: Optional Tokens or Expressions are denoted with a postfix `?`. Example: `myRule : '1'? myRule`
- Lists: Repeated token sequences that are valid once or more are denoted with `{}`. Example: `number : '0x'? { digit }`
- Variations: Variations are either denoted with `|` or by defining the same rule multiple times.

# The Grammar

## Tokens

### Character Classes
```
alpha : 'a'..'z' | 'A'..'Z'
binary : '0' | '1'
decimal : '0'..'9'
octal : '0'..'7'
hexadecimal : '0'..'9' | 'a'..'f' | 'A'..'F'

symbol : '=' | '>' | '<' | '+' | '-' | '*' | '/' | '!' | '@' | '#' | '%' | '^' | '&' | '~' | '?' | '|' | '\' | ':'
```

### Tokens

```shell
identifier : '_'? identifier1 { '_' identifier1 }?
identifier1 : alpha { alpha | decimal }?
identifier1 : symbol { symbol }?

null : 'null'
nil : 'nil'
boolean : 'true' | 'false'
number : int | long | float | double

int : intDec | intHex | intBin | intOct
binaryNum : binary { binary }?
octalNum : octal { octal }?
decimalNum : decimal { decimal }?
hexNum : hexadecimal { hexadecimal }?
long : int 'l' | int 'L'

floatingNum : decimalNum | decimalNum '.' decimalNum
float : floatingNum | floatingNum 'f' | floatingNum 'F'
double : floatingNum 'd' | floatingNum 'D'

charString : "'" stringBody "'"
string : '"' stringBody '"'
stringBody : # TODO
```

## Dyvil Files

```shell
unit : package? {headerDeclaration}? {classDeclaration}?
header : package? {headerDeclaration}?

package : 'package' isList
```

## Headers

```shell
headerDeclaration : include | import | using | operatorDeclaration | typealias

include : 'include' isList
import : 'import' importPart
using : 'using' importPart
importPart : {identifier '.'}? importEnd
importEnd : identifier # Named Import
importEnd : '{' '}' | '{' {importPart ','}? importPart '}' # Multi-Import
importEnd : '_' # Package Import

operatorDeclaration : 'prefix' 'operator' identifier
operatorDeclaration : 'postfix' 'operator' identifier
operatorDeclaration : 'infix' 'operator' identifier '{' int ',' infixAssoc '}'
infixAssoc : 'none' | 'left' | 'right'
```

## Classes

```shell
# TODO
```
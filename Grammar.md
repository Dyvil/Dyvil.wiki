This page is meant to describe the grammar of a Dyvil file. The following syntax is used for this:

# Grammar Format

- Rules: Rules are written in the form `name : value` and can be referenced by name.
- Literals: Literal Tokens are denoted with `''` or `""`. Example: `myRule : myRule '.' myRule
- Optionals: Optional Tokens or Expressions are denoted with a postfix `?`. Example: `myRule : '1'? myRule`
- Lists: Repeated token sequences that are valid once or more are denoted with `{}`. Example: `number : '0x'? { digit }`
- Variations: Variations are either denoted with `|` or by defining the same rule multiple times.

# The Grammar

Please note that this is not an exact representation of the Dyvil grammar. It does not account for Semicolon Inference or operator precedence, as these are context-dependant and cannot easily be represented in a formal grammar. Furthermore, it might be possible that the actual Dyvil parser as used by the [[Dyvil Compiler]] accepts a wider grammar, and would not raise an error in cases in which a parser built from this grammar would.

## Tokens

### Character Classes
```sh
any : '\0' .. '\uFFFF'

binary : '0' | '1'
decimal : '0'..'9'
octal : '0'..'7'
hexadecimal : '0'..'9' | 'a'..'f' | 'A'..'F'

alpha : 'a'..'z' | 'A'..'Z'
symbol : '=' | '>' | '<' | '+' | '-' | '*' | '/' | '!' | '@' | '#' | '%' | '^' | '&' | '~' | '?' | '|' | '\' | ':'
```

### Tokens

```sh
identifier : '_'? identifier1 { '_' identifier1 }?
identifier : '`' any '`'
identifier1 : alpha { alpha | decimal }?
identifier1 : symbol { symbol }?

wildcard : '_'
ellipsis : '...'
null : 'null'
nil : 'nil'
boolean : 'true' | 'false'
number : int | long | float | double

int : '-'? ( binaryNum | octalNum | decimalNum | hexNum )
binaryNum : binary { binary }?
octalNum : octal { octal }?
decimalNum : decimal { decimal }?
hexNum : hexadecimal { hexadecimal }?
long : int 'l' | int 'L'

floatingNum : decimalNum | decimalNum '.' decimalNum
float : '-'? ( floatingNum | floatingNum 'f' | floatingNum 'F' )
double : '-'? ( floatingNum 'd' | floatingNum 'D' )

string : string1 | string2
string1 : "'" stringBody? "'"
string2 : '"' stringBody? '"'
stringBody : { any }
```

## Dyvil Files

```sh
unit : package? { headerDeclaration }? { classDeclaration }?
header : package? { headerDeclaration }?

package : 'package' identifier { '.' identifier }?
```

## Headers

```sh
headerDeclaration : include | import | using | operatorDeclaration | typeAlias

include : 'include' identifier { '.' identifier }?
import : 'import' importPart
using : 'using' importPart
importPart : {identifier '.'}? importEnd
importEnd : identifier ( '=>' identifier )?                  # Named Import
importEnd : '{' '}' | '{' importPart { ',' importPart }? '}' # Multi-Import
importEnd : '_'                                              # Package Import

operatorDeclaration : 'prefix' 'operator' identifier
operatorDeclaration : 'postfix' 'operator' identifier
operatorDeclaration : 'infix' 'operator' identifier '{' int ( ',' infixAssociativity )? '}'
infixAssociativity : 'none' | 'left' | 'right'

typeAlias : 'type' identifier '=' type
```

## Classes

```sh
modifier : classModifier | methodModifier | fieldModifier
accessModifier : 'public' | 'package' | 'protected' | 'private' | 'deprecated' | 'sealed'
classModifier : accessModifier | 'final' | 'static' | 'abstract' | 'case' | 'functional'
methodModifier : accessModifier | 'final' | 'static' | 'abstract' | 'prefix' | 'postfix' | 'infix' | 'inline' | 'synchronized' | 'override'
fieldModifier : accessModifier | 'final' | 'const' | 'lazy'
parameterModifier : 'lazy' | 'final' | 'var'
variableModifier : 'lazy' | 'final'
classKind : 'class' | 'enum' | 'object' | 'interface' | 'annotation'

classDeclaration : { classModifier | annotation }? classKind identifier typeVariables? parameters? extendsClause? implementsClause? classBody?

extendsClause : 'extends' type
implementsClause :  'implements' type { ',' type }?

annotation : '@' identifier annotationArguments?
annotationArguments : arrayExpression | arguments

typeVariables : '[' ']' | '[' typeVariable { ',' typeVariable }? ']'
typeVariable : identifier upperBounds?

parameters : '(' ')' | '(' parameter { ',' parameter }? ')'
parameter : { parameterModifier | annotation }? type identifier ellipsis? { '=' expression }

classBody : '{' { member }? '}'
member : field | property | method | constructor

field : { fieldModifier | annotation }? type identifier ( '=' expression )?

property : { fieldModifier | annotation }? type identifier '{' ( getterClause setterClause? | setterClause getterClause? ) '}'
getterClause : 'get' ':' expression
setterClause : 'set' ':' expression

method : { methodModifier | annotation }? type identifier typeVariables? parameters throwsClause? methodExpression?
throwsClause : 'throws' type { ',' type }?
methodExpression : '=' expression | statementList

constructor : { methodModifier | annotation }? 'new' parameters throwsClause? methodExpression?

```

## Types

```sh
type : 'var' | namedType | genericType | null | arrayType | lambdaType | voidType | tupleType | wildcardType
namedType : identifier
genericType : identifier '[' type { ',' type }? ']'
arrayType : '[' type? ']'
lambdaType : type? '=>' type | '(' type { ',' type }? ')' '=>' type
voidType : '(' ')'
tupleType : '(' type { ',' type }? ')'
wildcardType : '_' | '_' upperBounds | '_' lowerBound

upperBounds : { '<:' type }
lowerBound : '>:' type
```

## Expressions

```sh
expression : literal | voidValue | thisExpression | superExpression
expression : statement | access | assignment | constructor | castExpression | instanceOfExpression
expression : classExpression | typeExpression
expression : statementList | arrayExpression | tupleExpression
expression : lambdaExpression | matchExpression | caseExpression
```

### Simple Expressions

```sh
literal : number | string | boolean | null | nil
voidValue : '(' ')'
```

### List Expressions

```sh
statementList : '{' label? ( expression | variable ) '}'
label : identifier ':'
variable : { variableModifier | annotation }? type identifier '=' expression
arrayExpression : '[' ']' | '[' expression { ',' expression }? ']'
tupleExpression : '(' expression { ',' expression }? ')'
```

### Compound Expressions

```sh
constructor : 'new' type arguments?

access : (expression '.'?)? ( fieldAccess | methodCall | applyCall | subscriptCall )
fieldAccess : identifier
methodCall : identifier ( arguments? | expression )
applyCall : arguments
subscriptCall : expression subscriptArguments

arguments : emptyArguments | argumentList | namedArguments
emptyArguments : '(' ')'
argumentList : '(' expression { ',' expression } ')'
namedArguments : '(' label expression { ',' label expression } ')'

subscriptArguments : '[' ']' | subscriptArgumentList | namedSubscriptArguments
subscriptArgumentList : '[' expression { ',' expression } ']'
namedSubscriptArguments : '[' label expression { ',' label expression } ']'

assignment : access '=' expression

thisExpression : 'this' ( '[' type ']' )?
superExpression : 'super' ( '[' type ']' )?

classExpression : 'class' type
typeExpression : 'type' type

castExpression : expression 'as' type
instanceOfExpression : expression 'is' type

matchExpression : expression '.'? 'match' matchBody
matchBody : caseExpression | '{' { caseExpression }? '}'
caseExpression : 'case' pattern ( 'if' expression )? ( ':' | '=>' ) expression

lambdaExpression : lambdaParameters? '=>' expression
lambdaParameters : parameters | identifier | '(' identifier { ',' identifier }? ')'
```

### Statements

```sh
statement : ifStatement | whileStatement | doStatement | forStatement | syncStatement | tryStatement | bytecode
statement : throwStatement | branchStatement

ifStatement : 'if' '(' expression ')' expression ( 'else' expression )?
whileStatement : 'while' '(' expression ')' expression
doStatement : 'do' expression 'while' expression
forStatement : 'for' '(' variable? ';' expression? ';' expression? ')' expression
syncStatement : 'synchronized' '(' expression ')' expression
tryStatement : 'try' expression { catchStatement } finallyStatement?
catchStatement : 'catch' '(' variable ')' expression
finallyStatement : 'finally' expression
throwStatement : 'throw' expression

branchStatement : 'break' identifier?
branchStatement : 'continue' identifier?
branchStatement : 'goto' identifier

bytecode : '@' '{' { label? instruction }? '}'
```

### Bytecode Instructions

```sh
instruction : simpleInstruction | varInstruction | intInstruction | multiArrayInstruction | fieldInstruction | methodInstruction | jumpInstruction
simpleInstruction : identifier
varInstruction : identifier int int
intInstruction : identifier int
multiArrayInstruction : identifier string int
fieldInstruction : identifier internalType identifier internalType
methodInstruction : identifier internalType identifier '(' ( internalType { ',' internalType } )? ')' internalType
jumpInstruction : identifier identifier

internalType : identifier { '/' identifier }?
```

### Patterns

```sh
pattern : literal | '_' bindingPattern | tuplePattern | classPattern | typeCheckPattern
bindingPattern : 'var' identifier
typeCheckPattern : pattern 'as' type
tuplePattern : '(' pattern { ',' pattern }? ')'
classPattern : identifier classPatternArguments?
classPatternArguments : '(' ')' | '(' pattern { ',' pattern }? ')'
```

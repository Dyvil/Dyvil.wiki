This page is meant to describe the grammar of a Dyvil file. The following syntax is used for this:

# Grammar Format

- Rules: Rules are written in the form `name : value` and can be referenced by name.
- Literals: Literal Tokens are denoted with `''` or `""`.
  Example: `myRule : myRule '.' myRule`
- Optionals: Optional Tokens or Expressions are denoted with a postfix `?` or surrounded by square brackets `[ ]`.
  Example: `myRule : '1'? myRule`
- Lists: Repeated token sequences that are valid once or more are denoted with `{}`.
  Example: `octalNum : '0x'? octal { octal }`
- Variations: Variations are either denoted with `|` or by defining the same rule multiple times.
- Exclusions: If a rule or literal should not be matched, it can be excluded with `^`.
  Example: `charLiteral : "'" { any ^ "'" }? "'"`

# The Grammar

Please note that this is not an exact representation of the Dyvil grammar. It does not account for Semicolon Inference or operator precedence, as these are context-dependant and cannot easily be represented in a formal grammar. Furthermore, it might be possible that the actual Dyvil parser as used by the [[Dyvil Compiler]] accepts a wider grammar, and would not raise an error in cases in which a parser built from this grammar would, or this grammar describes features that are not currently implemented in the Dyvil Compiler.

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

nl : "newline character"
semi : ';' | nl { nl }?
comma : ',' | nl { nl }?
```

### Tokens

```sh
comment : lineComment | multiLineComment | docComment
lineComment : '//' { any ^ nl } nl
multiLineComment : '/*' { any ^ '*/' } '*/'
docComment : '/**' { any ^ '*/' } '*/'

identifier : '_'? identifier1 { '_' identifier1 }?
identifier : '`' any '`'
identifier1 : alpha { alpha | decimal }?  # Alphanumeric Identifier
identifier1 : symbol { symbol }?          # Symbol Identifier
identifier1 : '.' '.' { symbol }?         # Dot Identifier

wildcard : '_'
ellipsis : '...'
null : 'null'
nil : 'nil'
boolean : 'true' | 'false'
number : int | long | float | double

int : '-'? ( binaryNum | octalNum | decimalNum | hexNum )
binaryNum : '0b' binary { binary }?
octalNum : '0o' octal { octal }?
decimalNum : decimal { decimal }?
hexNum : '0x' hexadecimal { hexadecimal }?
long : int 'l' | int 'L'

floatingNum : decimalNum | decimalNum '.' decimalNum
float : '-'? ( floatingNum | floatingNum 'f' | floatingNum 'F' )
double : '-'? ( floatingNum 'd' | floatingNum 'D' )

charLiteral : "'" { any ^ "'" }? "'"
stringLiteral : '"' { any ^ '"' }? '"'
stringStart : '@' '"' { any ^ "\(" }       # Enables String Interpolation Mode
stringPart : ')' { any ^ '"' ^ "\(" } "\(" # If String Interpolation Mode is on
stringEnd : ')' { any ^ '"' } '"'          # If String Interpolation Mode is on
```

## Dyvil Files

```sh
unit : package? { headerPart }? headerDeclaration? { classDeclaration }?
header : package? { headerPart }? headerDeclaration?

package : 'package' identifier { '.' identifier }? semi
```

## Headers

```sh
headerDeclaration : { accessModifier | annotation }? 'header' identifier
headerPart : ( include | import | using | operatorDeclaration | typeAlias ) semi

include : 'include' identifier { '.' identifier }?
import : 'import' importPart
using : 'using' importPart
importPart : { identifier '.' }? importEnd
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
accessModifier : 'public' | 'package' | 'protected' | 'private' | 'deprecated' | 'internal'
classModifier : accessModifier | 'final' | 'static' | 'abstract' | 'case' | 'functional' | 'sealed'
methodModifier : accessModifier | 'final' | 'static' | 'abstract' | 'prefix' | 'postfix' | 'infix' | 'inline' | 'synchronized' | 'override'
fieldModifier : accessModifier | 'final' | 'const' | 'lazy'
parameterModifier : 'lazy' | 'final' | 'var'
variableModifier : 'lazy' | 'final'
classKind : 'class' | 'enum' | 'object' | 'interface' | '@' 'interface' | 'extension'

classDeclaration : { classModifier | annotation }? classKind identifier
    typeVariables? parameters? extendsClause? implementsClause? ( classBody | semi )

extendsClause : 'extends' type
implementsClause :  'implements' type { comma type }?

annotation : '@' identifier annotationArguments?
annotationArguments : arrayExpression | arguments

typeVariables : '[' ']' | '[' typeVariable { comma typeVariable }? ']'
typeVariable : variance? identifier upperBounds?
variance : '+' | '-'

parameters : '(' ')' | '(' parameter { comma parameter }? ')'
parameter : { parameterModifier | annotation }? type identifier ellipsis? { '=' expression }

classBody : '{' { member semi }? '}'
member : field | property | method | constructor

field : { fieldModifier | annotation }? type identifier ( '=' expression )?

property : { fieldModifier | annotation }? type identifier '{' ( getterClause setterClause? | setterClause getterClause? ) '}'
getterClause : { fieldModifier }? 'get' ':' expression
setterClause : { fieldModifier }? 'set' ':' expression

method : { methodModifier | annotation }? type identifier typeVariables? parameters throwsClause? methodExpression?
throwsClause : 'throws' type { comma type }?
methodExpression : '=' expression | statementList

constructor : { methodModifier | annotation }? 'new' parameters throwsClause? methodExpression?

```

## Types

```sh
type : namedType | genericType | null | arrayType | lambdaType | voidType | tupleType | wildcardType
namedType : identifier
genericType : identifier '[' type { comma type }? ']'
arrayType : '[' type? ']' # The type is optional because [] evaluates to [any]
lambdaType : '(' ')' '=>' type | '=>' type
lambdaType : type '=>' type | '(' type { comma type }? ')' '=>' type
voidType : '(' ')'
tupleType : '(' type { comma type }? ')'
wildcardType : '_' | '_' upperBound | '_' lowerBound

upperBounds : { '<:' type }
upperBound : '<:' type
lowerBound : '>:' type
```

## Expressions

```sh
expression : literal | stringInterpolation | voidValue | thisExpression | superExpression
expression : statement | access | assignment | constructor | castExpression | instanceOfExpression
expression : classExpression | typeExpression
expression : arrayExpression | tupleExpression
expression : lambdaExpression | matchExpression | caseExpression
```

### Simple Expressions

```sh
literal : number | stringLiteral | charLiteral | boolean | null | nil
voidValue : '(' ')'

stringInterpolation : stringStart expression { stringPart expression }? stringEnd
```

### Compound Expressions

```sh

arrayExpression : '[' ']' | '[' expression { comma expression }? ']'
tupleExpression : '(' expression { comma expression }? ')'

constructor : 'new' type arguments? classBody?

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
lambdaParameters : parameters | identifier | '(' identifier { comma identifier }? ')'
```

### Statements

```sh
statement : statementList | ifStatement | whileStatement | doStatement | forStatement | syncStatement | tryStatement | bytecode
statement : throwStatement | branchStatement

statementList : '{' '}' | '{' statementListElement { semi statementListPart } '}'
statementListPart : label? ( expression | variable )
label : identifier ':'
variable : ( variableModifier | annotation )? type identifier '=' expression

ifStatement : 'if' '(' expression ')' expression ( semi? 'else' expression )?
whileStatement : 'while' '(' expression ')' expression
doStatement : 'do' expression semi? 'while' expression
forStatement : 'for' '(' variable? semi expression? semi expression? ')' expression
syncStatement : 'synchronized' '(' expression ')' expression
tryStatement : 'try' expression { catchStatement } finallyStatement?
catchStatement : 'catch' '(' variable ')' expression
finallyStatement : 'finally' expression
throwStatement : 'throw' expression

branchStatement : 'break' identifier?
branchStatement : 'continue' identifier?
branchStatement : 'goto' identifier

bytecode : '@' '{' '}' | '@' '{' bytecodePart { semi bytecodePart }? '}'
bytecodePart : label? instruction
```

### Bytecode Instructions

```sh
instruction : simpleInstruction | varInstruction | intInstruction | multiArrayInstruction | fieldInstruction | methodInstruction | jumpInstruction
simpleInstruction : identifier
varInstruction : identifier int int
intInstruction : identifier int
multiArrayInstruction : identifier string int
fieldInstruction : identifier internalType '.' identifier ':' internalType
methodInstruction : identifier internalType '.' identifier '(' ( internalType { ',' internalType } )? ')' ':' internalType
jumpInstruction : identifier identifier

internalType : identifier { '/' identifier }?
```

### Patterns

```sh
pattern : literal | '_' | bindingPattern | tuplePattern | classPattern | typeCheckPattern
bindingPattern : 'var' identifier
typeCheckPattern : pattern 'as' type
tuplePattern : '(' pattern { comma pattern }? ')'
classPattern : identifier classPatternArguments?
classPatternArguments : '(' ')' | '(' pattern { comma pattern }? ')'
```

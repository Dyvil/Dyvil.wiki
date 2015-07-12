**Predef** is a special class inside the `dyvil.lang` package whose member are automatically imported in all Dyvil files through the [[Lang Header]].

## Methods

The `Predef` class contains the following methods:

#### Equality / Identity Operators
- `infix any.==(any)boolean`
- `infix Object.===(Object)boolean`
- `infix any.!=(any)boolean`
- `infix Object.!==(Object)boolean`

#### Hashing
- `postfix any.##()int`

#### Printing
- `println()void`
- `println(boolean)void`
- `println(byte)void`
- `println(short)void`
- `println(char)void`
- `println(int)void`
- `println(long)void`
- `println(float)void`
- `println(double)void`
- `println(Object)void`

- `println(boolean...)void`
- `println(byte...)void`
- `println(short...)void`
- `println(char...)void`
- `println(int...)void`
- `println(long...)void`
- `println(float...)void`
- `println(double...)void`
- `println(Object...)void`
- `println(Iterable)void`

#### Tuples
- `infix ->[A, B](A, B)(A, B)`
- `infix <-[A, B](A, B)(B, A)`
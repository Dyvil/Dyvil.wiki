**Headers** are either the first few lines of a Dyvil program or the body of a header file. They consist of a package declaration, `import` and `using` declarations, [[Operator|Operators]] definitions and type aliases. The most common header file is the [[Lang Header]].

## The `package` Declaration

The Package Declaration ensures that the location of a source file in the file tree is correct. For example, a Dyvil file with the package declaration

```java
package com.mycompany.test
```

has to be in the directory structure

```
- <root>
  - com
    - mycompany
      - test
        - Test.dyvil
```

`<root>` is the directory that is declared as the `source` directory in the [[Compiler Config File|Setup#Config File]].

## Import Declarations

An import declaration can be used as follows

```scala
import dyvil.collection.mutable.ArrayList
```

This makes the type `ArrayList` in the `dyvil.collection.mutable` package available in the current scope. Furthermore, it is also possible to import multiple types at once, as shown below:

```scala
import dyvil.collection.immutable.{ ArraySet, EmptyList }
```

This allows you to import both the `ArraySet` and `EmptyList` types without having to re-type the package. Alternatively, it is also possible to import *all* types in a given package, using the `_` keyword:

```scala
import dyvil.collection.range._ // imports all types in the 'dyvil.collection.range' package
```

## Using Declarations

Using declarations work almost exactly like import declarations, but with one major difference: They import members such as [[Methods]] or [[Fields]], while `import` operates on [[Classes]] and [[Packages]].

As an example, a Using Declaration allows you to import all methods of the utility class `dyvil.string.StringUtils` into the current scope:

```scala
using dyvil.string.StringUtils._
```

This makes it possible to use `infix` methods from the class without having to manually type out the class name:

```java
// old way:
import dyvil.string.StringUtils
String s = StringUtils.toIdentifier("Hello World")

// new way:
using dyvil.string.StringUtils._
String s = "Hello World".toIdentifier
```

Using Declarations are the Dyvil Equivalent of `import static` in Java, but also allow multi-imports using `{ }`, as shown above.

## Include Declarations

In class files, it is possible to `include` all import and using declarations, type aliases and operators from a particular Header File. For example, the include declaration

```java
include dyvil.collection.Operators
```

Will ensure that all operators defined in the `dyvil.collection.Operators` header are available in the current class scope. This also works for imported members and types within the included header. An example for this would be

```java
include dyvil.array.Arrays
```

which adds all array utility classes in the `dyvil.array` package to the current scope.

## Operator Definitions

Headers (Header Files and class file headers) are the only place where it is allowed to define [[Custom Operators|Operators#Custom Operators]].

## Type Aliases

Type Aliases allow you to define named aliases for complex types using a simple syntax:

```scala
type Ints = List[int]
```

## Header Declarations

Headers and Class Files can be optionally attributes with a Header Declaration. This allows you to use Class Files in `include` declarations and makes it possible to give a header custom access modifiers and annotations:

```scala
public @Annotated header Foo
```

## Header Files

Unlike ordinary [[classes|Classes]], **Header Files** are a special file type that allows the collection of `import` and `using` declarations, operators and type aliases. They are created with the `.dyh` or `.dyvilh` file extension and only allow the definition of the above header elements, but not classes. They are parsed and evaluated in a compilation run prior to ordinary classes in order to make operator definitions work correctly. Furthermore, Header Files differ from other classes in that they are not compiled to `.class` files, but to an object code representation with the `.dyo` file extension.
This file type stored all import and using declarations, operator definitions and type aliases in a 100% reifiable format, so that the entire source code of the Header File (excluding [[comments|Syntax#Comments]]) can be rebuilt from the object code.
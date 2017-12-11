The following tutorial will guide you through the creation of a simple `Hello World!` program in Dyvil. It only includes the source code and it's explanation, information about how to setup a workspace and how to compile the program can be found in [[Setup]].

## Source Code

```java
package dyvil.example

public class HelloWorld
{
    public static void main([String] args) = println "Hello World!"
}
```

## Explanation

### The [[Header|Headers]]

The header of this program only consists of the package declaration, which ensures that the file is in the correct place. The package declaration `dyvil.example` requires the class file to be in a folder structure like this

```
- dyvil
  - example
    - HelloWorld.dyv
```

The HelloWorld class does not need any import declarations due to it's simplicity. However, in most classes `import` and `using` will be used quite commonly, and information about them can be found on [[Import and Using|Headers#Imports and Using]].

## The [[Class Declaration|Classes#Declaration]]

Class Declarations in Dyvil work mostly the same as in Java. The `HelloWorld` class implicitly inherits all behaviour from `java.lang.Object`, the base class of all reference [[types|Types]] in Dyvil and Java. The `public` keyword in front of the class declaration also works exactly the same as in Java, which means that every class from every package can access the `HelloWorld` class freely.

## The `main` [[Method|Methods]]

The `main` Method is the entry point of all Java and Dyvil applications. However, to avoid having to manually pass the main type to a `java` command such as

    java HelloWorld.class

and since the compiler allows automatic JAR generation, the main type has to be specified in the compiler configuration file. This also allows the compiler to run tests correctly. How to define the main type in a config file can be found in [[Setup]].

### Signature

The `main` method is a `public` (i.e. publicly accessible by all classes) and `static` method. That means that it does not have a receiver, and can be called with an optional type receiver, as shown in the below example.

```java
main([ "foo", "bar" ]) // if the method is in scope, a type qualifier is not required
HelloWorld.main([ "a", "b" ]) // otherwise, the type in which the method is defined has to be used as the receiver.
```

The return type of the `main` method is `void`, which means that it does not have any result.

The `main` method only takes one parameter of type `[String]`, which is the Dyvil syntax for `String[]` in Java, or an array of Strings. The name of the parameter `args` can be an arbitrary name without having an effect on the semantics of the method, however, it is referenced by that name from within the body of the method.

### Implementation

The implementation of the `main` is as simply as it gets: `println "Hello World!"`. Other than in Java, it is possible to declare the body of a method by putting `=` behind it's signature. This allows short methods such as getters to be written in a concise way.

```java
public String getName() = this.name
```

Furthermore, for simple method calls with one argument, the parenthesis can be omitted from the call. That means that `println "Hello World!"` is syntactic sugar for `println("Hello World!")`, as is `a b c` for `a.b(c)`.

In this instance, `println` refers to the method `dyvil.lang.Predef#println(String)void`, which itself forwards the argument to `System.out.println(String)`. All methods in [[Predef]] are implicitly available in the current scope as through the [[Lang Header]] as if they were imported using

```java
using dyvil.lang.Predef._
```

Another important difference between Dyvil and Java is [[Semicolon Inference|Syntax#Semicolon Inference]]. For example, it is not necessary to put a semicolon behind the package declaration or the body of the main method.
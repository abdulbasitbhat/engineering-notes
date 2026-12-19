# The C# Handbook

Dec 19, 2026 · @Abdul Basit Bhat

## Introduction

This handbook is a complete reference to the C# language and the everyday parts of .NET. Each chapter explains a concept in plain terms, shows the syntax in a working code example, and adds notes on when and why to use it. Read it front to back to learn the language, or jump to a chapter when you need to look something up.

The examples target modern C# (versions 12 to 14) on .NET 8 or later. Every example can be pasted into a console project created with `dotnet new console` and run with `dotnet run`.

## Contents

1. Program basics
2. Types and variables
3. Operators
4. Strings
5. Control flow
6. Methods
7. Arrays and collections
8. Classes
9. Inheritance and interfaces
10. Structs, records, enums and tuples
11. Exceptions and disposal
12. Generics
13. Delegates, lambdas and events
14. LINQ
15. Async and concurrency
16. Files, streams, JSON and HTTP
17. Everyday library
18. Advanced language features
19. Tooling and good practice

## 1. Program basics

C# is a statically typed, compiled, object-oriented language. Your source code is compiled into Intermediate Language (IL), and the .NET runtime turns that IL into machine code as the program runs. Because types are checked at compile time, many mistakes are caught before the program ever starts.

### 1.1 The structure of a program

Every piece of C# code lives inside a type, usually a class. Types are grouped into namespaces, which work like folders and prevent name clashes between libraries. The runtime starts the program by calling a static method named `Main`, the entry point.

```csharp
using System;                        // import a namespace

namespace MyApp;                     // file-scoped namespace

class Program
{
    static void Main(string[] args)  // entry point
    {
        Console.WriteLine("Hello, World!");
    }
}
```

`static` means the method belongs to the class itself, so the runtime can call it without creating an object. `args` holds any command-line arguments.

### 1.2 Top-level statements

Since C# 9 you can skip the class and `Main` method and write statements directly. The compiler wraps them in a generated `Main` for you, so the program below is identical to the one above.

```csharp
Console.WriteLine("Hello, World!");
Console.WriteLine($"Arguments: {args.Length}");  // args is still available
```

The generated signature depends on what you use. If you `await` anything, `Main` becomes `async Task`; if you `return` an integer, it returns `int`. Only one file in a project may contain top-level statements, and they must come before any type declarations in that file.

| Your code uses | Generated signature |
| --- | --- |
| Neither `await` nor `return` | `static void Main(string[] args)` |
| `return 0;` | `static int Main(string[] args)` |
| `await` | `static async Task Main(string[] args)` |
| Both | `static async Task<int> Main(string[] args)` |

### 1.3 using directives

A `using` directive lets you refer to types by their short name. Without `using System;` you would have to write `System.Console` every time.

```csharp
using System.Text;                  // types in a namespace
using static System.Math;           // static members: Sqrt(16) instead of Math.Sqrt(16)
using Json = System.Text.Json;      // alias
global using System.Linq;           // applies to every file in the project
```

Modern project templates enable implicit usings, which automatically import the most common namespaces: `System`, `System.IO`, `System.Linq`, `System.Collections.Generic`, `System.Net.Http`, `System.Threading` and `System.Threading.Tasks`. The setting lives in the `.csproj` file as `<ImplicitUsings>enable</ImplicitUsings>`.

### 1.4 Console input and output

The `Console` class reads from and writes to the terminal. `ReadLine` returns `string?` because it can return `null` when input ends.

```csharp
Console.WriteLine("Prints a line");
Console.Write("No newline: ");
string? name = Console.ReadLine();
Console.WriteLine($"Hello, {name}");

ConsoleKeyInfo key = Console.ReadKey();      // single key press
Console.ForegroundColor = ConsoleColor.Green;
Console.ResetColor();
Console.Error.WriteLine("Goes to stderr");
```

### 1.5 Comments

Comments are ignored by the compiler. XML documentation comments (`///`) are read by editors and shown as tooltips.

```csharp
// Single-line comment

/* Multi-line
   comment */

/// <summary>Adds two numbers.</summary>
/// <param name="a">The first number.</param>
/// <returns>The sum.</returns>
int Add(int a, int b) => a + b;
```

### 1.6 Preprocessor directives

Directives starting with `#` are processed before compilation. They are mostly used to include code only in certain builds or to control warnings.

```csharp
#if DEBUG
    Console.WriteLine("Only in debug builds");
#endif

#nullable enable
#pragma warning disable CS0168
#region Helpers   // collapsible region in the editor
#endregion
```

## 2. Types and variables

A variable is a named storage location, and every variable in C# has a type that is fixed when the code is compiled. The type decides what values the variable can hold and what operations are allowed on it. This chapter covers the built-in types, how to declare variables, how to convert between types, and the difference between value types and reference types.

### 2.1 Built-in types

C# keywords such as `int` and `string` are aliases for .NET types such as `System.Int32` and `System.String`. Choose `int` for whole numbers, `double` for measurements and science, and `decimal` for money, because `decimal` stores base-10 values exactly while `double` approximates them in binary.

| Keyword | Size | Range or meaning | Literal |
| --- | --- | --- | --- |
| `bool` | 1 byte | `true` or `false` | `true` |
| `byte` / `sbyte` | 1 byte | 0 to 255 / -128 to 127 | `255` |
| `short` / `ushort` | 2 bytes | ±32,767 / 0 to 65,535 | `1000` |
| `int` / `uint` | 4 bytes | ±2.1 billion / 0 to 4.2 billion | `42`, `42u` |
| `long` / `ulong` | 8 bytes | ±9.2 × 10^18 | `42L`, `42UL` |
| `float` | 4 bytes | About 7 significant digits | `1.5f` |
| `double` | 8 bytes | About 15 significant digits | `1.5`, `1e6` |
| `decimal` | 16 bytes | 28 digits, exact base-10 | `1.5m` |
| `char` | 2 bytes | One UTF-16 character | `'A'` |
| `string` | Varies | Immutable sequence of characters | `"Hello"` |
| `object` | Varies | Base type of every type |  |

Integer literals can be written in hex (`0xFF`) or binary (`0b1010`), and underscores improve readability (`1_000_000`). Each numeric type exposes limits such as `int.MaxValue` and special values such as `double.NaN`.

```csharp
Console.WriteLine(0.1 + 0.2);    // 0.30000000000000004 (double approximates)
Console.WriteLine(0.1m + 0.2m);  // 0.3 (decimal is exact)
```

### 2.2 Declaring variables

Declare a variable by writing its type and name, optionally followed by an initial value. The `var` keyword asks the compiler to infer the type from the value; the variable is still statically typed and cannot change type later.

```csharp
int count = 10;
int x, y = 5;                 // declare several
var price = 19.99m;           // inferred as decimal
const double TaxRate = 0.18;  // compile-time constant, can never change
```

Local variables must be assigned before they are read. Fields declared in a class are automatically initialised to their default value: `0` for numbers, `false` for `bool` and `null` for reference types. You can also write `default` to get that value explicitly.

### 2.3 Converting between types

A conversion that cannot lose data, such as `int` to `long`, happens implicitly. One that might lose data requires an explicit cast, and casting a floating-point number to an integer truncates rather than rounds. Text is converted to numbers by parsing.

```csharp
int i = 100;
long l = i;                          // implicit: always safe

double d = 3.99;
int n = (int)d;                      // explicit cast: 3
int r = (int)Math.Round(d);          // 4

int a = int.Parse("42");             // throws FormatException on bad input
if (int.TryParse("abc", out int b))  // returns false instead of throwing
    Console.WriteLine(b);

string s = 42.ToString();
string hex = 255.ToString("X");      // "FF"
```

Use `TryParse` whenever the text comes from a user or a file. Wrap arithmetic in `checked(...)` if you want an `OverflowException` rather than silent wrap-around when a value exceeds its type’s range.

### 2.4 Value types and reference types

This distinction affects how every variable behaves. A value type variable holds its data directly, so assigning it to another variable copies the data. A reference type variable holds a reference to an object stored on the heap, so assigning it copies the reference and both variables then point to the same object.

|  | Value types | Reference types |
| --- | --- | --- |
| Examples | Numeric types, `bool`, `char`, `struct`, `enum` | `class`, `string`, arrays, `record`, delegates |
| Assignment copies | The data | The reference |
| Can be `null` | Only when declared nullable (`int?`) | Yes |

```csharp
int a = 10;
int b = a;
b = 99;
Console.WriteLine(a);        // 10: b was an independent copy

int[] arr1 = { 1, 2, 3 };
int[] arr2 = arr1;
arr2[0] = 99;
Console.WriteLine(arr1[0]);  // 99: both variables refer to the same array
```

`string` is a reference type but is immutable: once created it can never change. Methods such as `ToUpper` return a new string, which is why strings behave like values in practice.

Converting a value type to `object` wraps it in a heap object, which is called boxing. Converting it back is unboxing. Boxing allocates memory, so avoid it in performance-critical code.

### 2.5 Null and nullable types

`null` means a reference points to no object. Accessing a member through a null reference throws a `NullReferenceException`, the most common runtime error in C#. With nullable reference types enabled (the default in new projects), the compiler warns you when a value might be null.

```csharp
string  name = "Asha";   // should never be null
string? nick = null;     // may be null
int?    age  = null;     // nullable value type (Nullable<int>)
```

C# provides operators that handle null concisely:

```csharp
int? len = nick?.Length;          // ?.  gives null instead of throwing
string display = nick ?? "none";  // ??  uses the right side when the left is null
nick ??= "default";               // ??= assigns only when currently null
int l = nick!.Length;             // !   tells the compiler "not null" (no runtime check)

if (nick is not null) { }         // pattern-based null check
ArgumentNullException.ThrowIfNull(nick);
```

### 2.6 Scope

A variable exists only inside the block (`{ }`) where it is declared, including any nested blocks. A nested block cannot declare a variable with the same name as one in an enclosing block.

```csharp
if (true)
{
    int inside = 1;
}
// Console.WriteLine(inside);  // error: inside is out of scope
```

## 3. Operators

Operators combine values into expressions. Most behave as you would expect from mathematics, but a few have rules specific to C#, such as integer division and short-circuit evaluation, that are worth learning early.

### 3.1 Arithmetic operators

The arithmetic operators are `+`, `-`, `*`, `/` and `%` (remainder). When both operands are integers, `/` performs integer division and discards the remainder. Make at least one operand a floating-point value to get a fractional result.

```csharp
Console.WriteLine(7 / 2);     // 3
Console.WriteLine(7 / 2.0);   // 3.5
Console.WriteLine(7 % 2);     // 1  (useful for even/odd: n % 2 == 0)
```

The increment and decrement operators add or subtract one. In postfix form (`x++`) the expression gives the old value and then changes the variable; in prefix form (`++x`) it changes the variable first.

```csharp
int a = 5;
int b = a++;   // b = 5, a = 6
int c = ++a;   // a = 7, c = 7
```

### 3.2 Assignment operators

Compound assignment combines an operation with assignment: `x += 3` means `x = x + 3`. The same form exists for `-=`, `*=`, `/=`, `%=`, the bitwise operators, and `??=` for null.

### 3.3 Comparison and logical operators

Comparison operators (`==`, `!=`, `<`, `>`, `<=`, `>=`) produce a `bool`. Logical operators combine booleans: `&&` (and), `||` (or) and `!` (not).

`&&` and `||` short-circuit: the right side is evaluated only when needed. This lets you guard a check that would otherwise fail.

```csharp
if (name != null && name.Length > 0)   // Length is never read when name is null
    Console.WriteLine(name);
```

The conditional (ternary) operator chooses between two values: `condition ? whenTrue : whenFalse`.

```csharp
string label = age >= 18 ? "Adult" : "Minor";
```

### 3.4 Bitwise operators

Bitwise operators work on the individual bits of integers. They are used for flags, masks and low-level work.

```csharp
int flags = 0b0101;
int and  = flags & 0b0100;   // AND:  0b0100
int or   = flags | 0b0010;   // OR:   0b0111
int xor  = flags ^ 0b0001;   // XOR:  0b0100
int not  = ~flags;           // NOT:  inverts all bits
int left = 1 << 3;           // shift left: 8
int right = 16 >> 2;         // shift right: 4
```

### 3.5 Type operators

These operators inspect or convert types at runtime.

```csharp
object o = "hello";
bool isStr = o is string;          // type test
if (o is string s) { }             // test and assign in one step
string? t = o as string;           // cast, or null on failure
string u = (string)o;              // cast, or InvalidCastException
Type type = typeof(int);           // compile-time type object
Type runtime = o.GetType();        // runtime type of an object
string name = nameof(isStr);       // "isStr": safe against renames
```

### 3.6 Index and range operators

`^` counts from the end of a sequence and `..` takes a slice. The end of a range is exclusive.

```csharp
int[] n = { 10, 20, 30, 40, 50 };
int last  = n[^1];      // 50
int[] mid = n[1..4];    // { 20, 30, 40 }
int[] head = n[..2];    // { 10, 20 }
int[] tail = n[^2..];   // { 40, 50 }
```

### 3.7 Operator precedence

When an expression contains several operators, precedence decides the order. Multiplication binds tighter than addition, comparisons come after arithmetic, and assignment comes last. Parentheses override precedence and also make intent clearer.

| Precedence (high to low) | Operators |
| --- | --- |
| Primary | `x.y` `f(x)` `a[i]` `x++` `x--` `new` `typeof` `?.` |
| Unary | `+x` `-x` `!x` `~x` `++x` `--x` `(T)x` `await` |
| Range | `..` |
| Multiplicative | `*` `/` `%` |
| Additive | `+` `-` |
| Shift | `<<` `>>` `>>>` |
| Relational and type | `<` `>` `<=` `>=` `is` `as` |
| Equality | `==` `!=` |
| Bitwise | `&`, then `^`, then `\|` |
| Logical | `&&`, then `\|\|` |
| Null-coalescing | `??` |
| Conditional | `?:` |
| Assignment and lambda | `=` `+=` `??=` `=>` |

```csharp
int r = 2 + 3 * 4;     // 14
int s = (2 + 3) * 4;   // 20
```

### 3.8 Overflow

By default, integer arithmetic that exceeds the type’s range silently wraps around. A `checked` block or expression throws an `OverflowException` instead, which is safer for calculations that must be correct.

```csharp
int max = int.MaxValue;
int wrapped = unchecked(max + 1);   // int.MinValue
int safe = checked(max + 1);        // throws OverflowException
```

## 4. Strings

A `string` is an immutable sequence of UTF-16 characters. Immutable means a string never changes after it is created: every method that seems to modify a string actually returns a new one. This makes strings safe to share, but it also means building a large string piece by piece should use `StringBuilder`.

### 4.1 String literals

C# has several literal forms. Regular literals use backslash escapes; verbatim literals (`@`) treat backslashes literally, which suits file paths; raw literals (three or more quotes) allow quotes and newlines without escaping, which suits JSON and SQL.

```csharp
string regular  = "Line one\nLine two";
string path     = @"C:\Users\Asha\file.txt";
string greeting = $"Hello, {name}!";          // interpolated
string raw = """
    { "name": "Asha", "path": "C:\temp" }
    """;
string rawInterp = $$"""{ "id": {{id}} }""";   // {{ }} marks the holes
```

Common escape sequences are `\n` (newline), `\t` (tab), `\\` (backslash), `\"` (quote) and `\uXXXX` (Unicode character).

### 4.2 Interpolation and formatting

An interpolated string (`$"..."`) evaluates expressions inside braces. After a colon you can add a format specifier, and after a comma an alignment width.

```csharp
decimal price = 1234.5m;
$"{price:F2}"        // 1234.50     fixed decimals
$"{price:N0}"        // 1,235       thousands separators
$"{price:C}"         // currency in the current culture
$"{0.125:P1}"        // 12.5 %
$"{42:D5}"           // 00042       zero-padded
$"{255:X}"           // FF          hexadecimal
$"{name,10}"         // right-aligned in 10 characters
$"{name,-10}"        // left-aligned
$"{DateTime.Now:yyyy-MM-dd}"
```

### 4.3 Common string methods

The table lists the methods you will use most. All of them return new values; none change the original string.

| Method | Example | Result |
| --- | --- | --- |
| `Length` | `"hello".Length` | `5` |
| Indexer | `"hello"[0]`, `"hello"[^1]` | `'h'`, `'o'` |
| `ToUpper` / `ToLower` | `"Hi".ToUpper()` | `"HI"` |
| `Trim` / `TrimStart` / `TrimEnd` | `"  hi  ".Trim()` | `"hi"` |
| `Contains` / `StartsWith` / `EndsWith` | `"hello".Contains("ell")` | `true` |
| `IndexOf` / `LastIndexOf` | `"hello".IndexOf('l')` | `2` (or `-1`) |
| `Substring` | `"hello".Substring(1, 3)` | `"ell"` |
| `Replace` | `"a-b".Replace("-", "+")` | `"a+b"` |
| `Insert` / `Remove` | `"hllo".Insert(1, "e")` | `"hello"` |
| `Split` | `"a,b,c".Split(',')` | `["a", "b", "c"]` |
| `PadLeft` / `PadRight` | `"7".PadLeft(3, '0')` | `"007"` |
| `string.Join` | `string.Join(", ", items)` | `"a, b, c"` |
| `string.IsNullOrWhiteSpace` | `string.IsNullOrWhiteSpace(" ")` | `true` |

`Split` accepts options to drop empty entries and trim whitespace:

```csharp
string[] parts = "a, ,b".Split(',', StringSplitOptions.RemoveEmptyEntries | StringSplitOptions.TrimEntries);
// ["a", "b"]
```

### 4.4 Comparing strings

`==` compares string contents. For case-insensitive or culture-aware comparison, pass a `StringComparison` value explicitly; `Ordinal` comparisons are fastest and best for identifiers, file names and keys.

```csharp
bool same = a == b;
bool ignoreCase = string.Equals(a, b, StringComparison.OrdinalIgnoreCase);
int order = string.Compare(a, b, StringComparison.Ordinal);   // <0, 0 or >0
```

### 4.5 Working with characters

A `char` is a single UTF-16 code unit. The `char` type has helpers for classifying characters, and characters can be converted to and from their numeric codes.

```csharp
char c = 'a';
char.IsLetter(c);  char.IsDigit(c);  char.IsWhiteSpace(c);  char.IsUpper(c);
char upper = char.ToUpper(c);   // 'A'
int code = 'A';                 // 65
char next = (char)66;           // 'B'
int digit = '7' - '0';          // 7
```

### 4.6 StringBuilder

Because every string operation allocates a new string, concatenating in a loop creates a lot of garbage. `StringBuilder` keeps an internal buffer that grows as needed, and produces the final string once.

```csharp
using System.Text;

var sb = new StringBuilder();
for (int i = 0; i < 5; i++)
    sb.Append(i).Append(',');
sb.Length--;                     // remove the trailing comma
sb.AppendLine();
string result = sb.ToString();   // "0,1,2,3,4\n"
```

Use `+` or interpolation for a handful of pieces, and `StringBuilder` when the number of pieces is large or unknown.

## 5. Control flow

Control flow statements decide which code runs and how many times. C# has the familiar `if`, `switch` and loop statements, plus a powerful pattern-matching system that lets you test the shape of data concisely.

### 5.1 if and else

`if` runs a block when its condition is true. Conditions are checked from top to bottom and only the first matching branch runs. The condition must be a `bool`; unlike C, an integer is not accepted.

```csharp
if (marks >= 90)
    grade = "A";
else if (marks >= 75)
    grade = "B";
else
    grade = "C";
```

Braces are optional for a single statement, but using them always avoids bugs when lines are added later.

### 5.2 The switch statement

`switch` compares one value against several cases. Each section must end with `break`, `return`, `throw` or `goto`, so control never falls through accidentally. Several labels can share one section, and a `when` clause adds an extra condition.

```csharp
switch (command)
{
    case "start":
    case "run":
        Start();
        break;
    case "stop":
        Stop();
        break;
    case var c when c.StartsWith("#"):
        Comment(c);
        break;
    default:
        Console.WriteLine("Unknown command");
        break;
}
```

### 5.3 The switch expression

A switch expression produces a value, making it ideal for mapping inputs to results. Each arm is `pattern => result`, and `_` is the catch-all. The compiler warns you if the arms do not cover every possible input.

```csharp
string grade = marks switch
{
    >= 90 => "A",
    >= 75 => "B",
    >= 50 => "C",
    _     => "Fail"
};
```

### 5.4 Pattern matching

Patterns test whether a value has a certain shape and can extract parts of it at the same time. They work in `switch` statements, switch expressions, and with the `is` operator.

```csharp
if (x is 5) { }                          // constant pattern
if (x is > 0 and < 10) { }               // relational and logical patterns
if (obj is not null) { }                 // negation
if (obj is string s) { }                 // type pattern: tests and assigns
if (person is { Age: >= 18 }) { }        // property pattern
if (person is { Address.City: "Pune" }) { } // nested property
if (point is (0, 0)) { }                 // positional pattern
if (numbers is [1, 2, ..]) { }           // list pattern: starts with 1, 2
if (numbers is [var first, .., var last]) { }
```

A practical example combining several patterns:

```csharp
string Describe(object o) => o switch
{
    null                 => "nothing",
    int n when n < 0     => "negative number",
    int n                => $"number {n}",
    string { Length: 0 } => "empty text",
    string s             => $"text '{s}'",
    int[] { Length: > 0 } arr => $"array of {arr.Length}",
    _                    => "something else"
};
```

### 5.5 Loops

C# has four loops. Choose the one that matches how you know when to stop.

| Loop | Use when |
| --- | --- |
| `for` | You know the number of iterations or need an index |
| `while` | You repeat until a condition changes; may run zero times |
| `do` / `while` | The body must run at least once |
| `foreach` | You visit every item in a collection |

```csharp
for (int i = 0; i < 5; i++)
    Console.WriteLine(i);              // 0 1 2 3 4

int n = 10;
while (n > 0)
    n -= 3;

int age;
do
{
    Console.Write("Age: ");
} while (!int.TryParse(Console.ReadLine(), out age));

foreach (string fruit in fruits)
    Console.WriteLine(fruit);
```

You must not add or remove items from a collection while iterating it with `foreach`; doing so throws an `InvalidOperationException`. Iterate over a copy, or use a `for` loop running backwards.

### 5.6 break, continue and return

`break` exits the innermost loop or switch immediately. `continue` skips the rest of the current iteration and moves to the next. `return` leaves the whole method.

```csharp
for (int i = 1; i <= 10; i++)
{
    if (i % 2 == 0) continue;   // skip even numbers
    if (i > 7) break;           // stop after 7
    Console.WriteLine(i);       // 1 3 5 7
}
```

## 6. Methods

A method is a named block of code that performs a task. Methods let you break a program into small, reusable, testable pieces. Every method belongs to a type, and its signature consists of its name and parameter list.

### 6.1 Declaring a method

A method declaration lists optional modifiers, the return type (`void` if nothing is returned), the name, and the parameters. A method whose body is a single expression can use the `=>` form.

```csharp
public static int Add(int a, int b)
{
    return a + b;
}

public int Square(int x) => x * x;          // expression-bodied
private void Log(string msg) => Console.WriteLine(msg);
```

Static methods belong to the type and are called on it (`Math.Max(1, 2)`). Instance methods belong to an object and are called on it (`list.Add(3)`).

### 6.2 Parameters and arguments

Parameters can have default values, which makes them optional. Callers can pass arguments by name, in any order, and `params` accepts a variable number of arguments.

```csharp
void Greet(string name, string greeting = "Hello")
    => Console.WriteLine($"{greeting}, {name}");

Greet("Asha");                        // Hello, Asha
Greet("Asha", "Hi");                  // Hi, Asha
Greet(greeting: "Hey", name: "Ravi"); // named arguments

int Sum(params int[] numbers) => numbers.Sum();
Sum(1, 2, 3);                         // 6
```

### 6.3 Passing by value and by reference

By default, arguments are passed by value: the method receives a copy. For a reference type that copy is a reference, so the method can change the object’s contents but not which object the caller’s variable points to.

The `ref`, `out` and `in` modifiers pass the variable itself instead of a copy.

| Modifier | Caller must initialise | Method must assign | Method can modify |
| --- | --- | --- | --- |
| none | Yes | No | Only its copy |
| `ref` | Yes | No | Yes |
| `out` | No | Yes | Yes |
| `in` | Yes | No | No (read-only) |

```csharp
void Double(ref int x) => x *= 2;
int n = 5;
Double(ref n);              // n is now 10

bool TryDivide(int a, int b, out int result)
{
    if (b == 0) { result = 0; return false; }
    result = a / b;
    return true;
}
if (TryDivide(10, 2, out int q)) Console.WriteLine(q);   // 5
```

`out` is the basis of the `TryXxx` pattern used throughout .NET. `in` is useful for passing large structs efficiently without copying.

### 6.4 Returning multiple values

A method can return a tuple, and the caller can deconstruct it into separate variables.

```csharp
(int Min, int Max) Range(int[] values) => (values.Min(), values.Max());

var (lo, hi) = Range([3, 9, 1]);
Console.WriteLine($"{lo}..{hi}");   // 1..9
```

### 6.5 Overloading

Several methods can share a name if their parameter lists differ in number, type or order. The compiler picks the best match from the arguments. A difference in return type alone is not enough.

```csharp
double Area(double radius) => Math.PI * radius * radius;
double Area(double width, double height) => width * height;
```

### 6.6 Local functions

A local function is declared inside another method and is visible only there. Mark it `static` if it does not need variables from the enclosing method; this prevents accidental captures.

```csharp
int SumOfSquares(int[] values)
{
    int total = 0;
    foreach (var v in values) total += Square(v);
    return total;

    static int Square(int x) => x * x;
}
```

### 6.7 Recursion

A recursive method calls itself. Every recursive method needs a base case that stops the recursion; without one the program ends with a `StackOverflowException`.

```csharp
int Factorial(int n) => n <= 1 ? 1 : n * Factorial(n - 1);
```

### 6.8 Extension methods

Extension methods add methods to an existing type without modifying it. They are static methods in a static class, with `this` before the first parameter. LINQ is built entirely from extension methods.

```csharp
public static class StringExtensions
{
    public static int WordCount(this string text) =>
        text.Split(' ', StringSplitOptions.RemoveEmptyEntries).Length;
}

int words = "the quick brown fox".WordCount();   // 4
```

## 7. Arrays and collections

Programs constantly work with groups of values. An array is a fixed-size block of elements; the collection classes in `System.Collections.Generic` grow and shrink as needed and are optimised for different access patterns. Choosing the right collection is one of the most important performance decisions in everyday code.

### 7.1 Arrays

An array holds a fixed number of elements of one type, indexed from zero. Its size is set when it is created and cannot change.

```csharp
int[] empty = new int[3];        // { 0, 0, 0 }
int[] nums  = { 5, 3, 8 };
int[] more  = [1, 2, 3];         // collection expression
int[] all   = [..nums, ..more];  // spread elements into a new array

Console.WriteLine(nums.Length);  // 3
Console.WriteLine(nums[^1]);     // 8
```

The static `Array` class provides helpers:

```csharp
Array.Sort(nums);                   // { 3, 5, 8 }
Array.Reverse(nums);
int i = Array.IndexOf(nums, 5);     // -1 if not found
Array.Fill(nums, 0);
Array.Resize(ref nums, 10);         // creates a new, larger array
bool any = Array.Exists(nums, n => n > 4);
```

C# supports two kinds of multi-dimensional arrays. A rectangular array has one block of memory with fixed rows and columns; a jagged array is an array of arrays whose rows can differ in length.

```csharp
int[,] grid = new int[3, 4];        // rectangular
grid[0, 1] = 7;
int rows = grid.GetLength(0);       // 3

int[][] jagged = new int[2][];      // jagged
jagged[0] = [1, 2, 3];
jagged[1] = [4];
```

### 7.2 List\<T>

`List<T>` is the general-purpose growable list and the collection you will use most. It keeps elements in order and gives fast access by index.

```csharp
var names = new List<string> { "Asha", "Ravi" };
names.Add("Meera");
names.Insert(0, "Zoe");
names.Remove("Ravi");               // by value
names.RemoveAt(0);                  // by index
names.RemoveAll(n => n.StartsWith("M"));

int count = names.Count;
bool has = names.Contains("Asha");
string? found = names.Find(n => n.Length > 3);
names.Sort();
names.ForEach(Console.WriteLine);
```

### 7.3 Dictionary\<TKey, TValue>

A dictionary maps unique keys to values and finds a value by its key almost instantly, regardless of size. Reading a key that does not exist throws `KeyNotFoundException`, so use `TryGetValue` when a key might be missing.

```csharp
var ages = new Dictionary<string, int>
{
    ["Asha"] = 25,
    ["Ravi"] = 30
};

ages["Meera"] = 28;                 // add or overwrite
ages.Add("Zoe", 22);                // throws if the key exists
ages.TryAdd("Zoe", 99);             // returns false instead

if (ages.TryGetValue("Asha", out int age))
    Console.WriteLine(age);

int z = ages.GetValueOrDefault("Nobody", 0);
ages.Remove("Ravi");

foreach (var (name, a) in ages)
    Console.WriteLine($"{name}: {a}");
```

Pass a comparer to make string keys case-insensitive: `new Dictionary<string, int>(StringComparer.OrdinalIgnoreCase)`.

### 7.4 Other collections

`HashSet<T>` stores unique values and answers “is this in the set?” very quickly. `Queue<T>` is first-in-first-out, `Stack<T>` is last-in-first-out, and `PriorityQueue<TElement, TPriority>` always dequeues the item with the lowest priority value.

```csharp
var tags = new HashSet<string> { "c#", "dotnet" };
bool added = tags.Add("c#");        // false: already present
tags.UnionWith(otherTags);

var queue = new Queue<string>();
queue.Enqueue("first");
string next = queue.Dequeue();

var stack = new Stack<int>();
stack.Push(1);
int top = stack.Pop();

var jobs = new PriorityQueue<string, int>();
jobs.Enqueue("low", 5);
jobs.Enqueue("urgent", 1);
string job = jobs.Dequeue();        // "urgent"
```

Sorted variants (`SortedDictionary`, `SortedSet`, `SortedList`) keep their contents ordered by key. Thread-safe versions live in `System.Collections.Concurrent`, and immutable versions in `System.Collections.Immutable`.

### 7.5 Choosing a collection

| You need | Use |
| --- | --- |
| A fixed number of items with fast indexing | `T[]` |
| An ordered list that grows | `List<T>` |
| Lookup of values by key | `Dictionary<TKey, TValue>` |
| Unique items and fast membership tests | `HashSet<T>` |
| First-in-first-out processing | `Queue<T>` |
| Last-in-first-out processing | `Stack<T>` |
| Processing by priority | `PriorityQueue<TElement, TPriority>` |
| Keys kept in sorted order | `SortedDictionary<TKey, TValue>` |
| Safe access from many threads | `ConcurrentDictionary`, `ConcurrentQueue` |
| Data that must never change | `ImmutableList<T>`, `FrozenDictionary<TKey, TValue>` |

### 7.6 Collection interfaces

Collections implement a hierarchy of interfaces. `IEnumerable<T>` only allows iteration; `ICollection<T>` adds `Count`, `Add` and `Remove`; `IList<T>` adds indexing. Read-only counterparts (`IReadOnlyList<T>`, `IReadOnlyDictionary<TKey, TValue>`) expose data without allowing changes.

Accept the most general interface a method needs, such as `IEnumerable<T>` if it only loops, and return read-only interfaces from public APIs so callers cannot modify your internal state.

### 7.7 Iterators and yield

A method that returns `IEnumerable<T>` can use `yield return` to produce values one at a time. The method runs lazily: each value is computed only when the caller asks for the next one, which makes infinite or very large sequences practical.

```csharp
IEnumerable<int> Evens(int max)
{
    for (int i = 0; i <= max; i += 2)
        yield return i;
}

foreach (int e in Evens(10))
    Console.Write($"{e} ");   // 0 2 4 6 8 10
```

## 8. Classes

A class is a blueprint that combines data (fields and properties) with behaviour (methods). An object is an instance of a class, created with `new`. Classes are reference types, so variables hold references to objects on the heap. Designing good classes means hiding internal state and exposing a small, clear set of operations, a principle called encapsulation.

### 8.1 Anatomy of a class

The example below shows the common members a class can contain.

```csharp
public class BankAccount
{
    // Field: private internal state
    private decimal _balance;

    // Constant: fixed at compile time, implicitly static
    public const decimal MinimumDeposit = 1m;

    // Static property: shared by all instances
    public static int AccountsOpened { get; private set; }

    // Auto-properties
    public string Owner { get; }                 // read-only after construction
    public string Nickname { get; set; } = "";   // read-write with default

    // Computed property
    public decimal Balance => _balance;

    // Constructor
    public BankAccount(string owner)
    {
        Owner = owner;
        AccountsOpened++;
    }

    // Method
    public void Deposit(decimal amount)
    {
        if (amount < MinimumDeposit)
            throw new ArgumentOutOfRangeException(nameof(amount));
        _balance += amount;
    }

    public override string ToString() => $"{Owner}: {Balance:C}";
}
```

Create and use an object like this:

```csharp
var account = new BankAccount("Asha");
account.Deposit(100);
Console.WriteLine(account);       // Asha: ₹100.00
```

### 8.2 Access modifiers

Access modifiers control which code can see a type or member. Make members as private as possible and widen access only when needed.

| Modifier | Accessible from |
| --- | --- |
| `public` | Any code |
| `private` | The same class only (default for members) |
| `protected` | The same class and derived classes |
| `internal` | The same assembly (default for top-level types) |
| `protected internal` | The same assembly, or derived classes anywhere |
| `private protected` | Derived classes in the same assembly |
| `file` | The same source file (types only) |

### 8.3 Fields and properties

A field is a variable that belongs to an object. A property looks like a field to callers but runs `get` and `set` accessors, so you can validate values, compute results or change the implementation later without breaking callers. Public data should almost always be exposed through properties.

```csharp
public class Person
{
    private int _age;

    public int Age                              // full property with validation
    {
        get => _age;
        set => _age = value >= 0 ? value : throw new ArgumentException("Age cannot be negative");
    }

    public string Name { get; set; } = "";      // auto-property
    public string Id { get; init; } = "";       // settable only during creation
    public required string Email { get; set; }  // caller must set it
    public DateTime Created { get; private set; } = DateTime.UtcNow;
}
```

A `readonly` field can be assigned only in its declaration or in a constructor, which makes it useful for dependencies and values that must not change.

### 8.4 Constructors and object initializers

A constructor runs when an object is created and puts it into a valid state. A class can have several constructors, and one can call another with `this(...)`. A static constructor runs once, before the type is first used.

```csharp
public class Point
{
    public int X { get; }
    public int Y { get; }

    public Point(int x, int y) { X = x; Y = y; }
    public Point() : this(0, 0) { }        // constructor chaining
}
```

Object initializers set properties after the constructor runs, and target-typed `new` lets you omit the type when it is already known.

```csharp
var p = new Person { Name = "Asha", Age = 25, Email = "a@x.com" };
Person q = new() { Name = "Ravi", Email = "r@x.com" };
```

### 8.5 Primary constructors

A primary constructor declares parameters directly on the class. The parameters are in scope throughout the class body, which removes boilerplate for simple classes and dependency injection.

```csharp
public class Greeter(string greeting)
{
    public string Greet(string name) => $"{greeting}, {name}!";
}

var g = new Greeter("Hello");
Console.WriteLine(g.Greet("Asha"));   // Hello, Asha!
```

### 8.6 Static members and static classes

Static members belong to the type rather than to any object, so there is one copy shared by everything. A static class can contain only static members and cannot be instantiated; it is the natural home for helper functions.

```csharp
public static class Temperature
{
    public static double ToFahrenheit(double c) => c * 9 / 5 + 32;
}

double f = Temperature.ToFahrenheit(25);   // 77
```

### 8.7 Other class modifiers

- `sealed` prevents other classes from inheriting from this one.
- `abstract` marks a class that cannot be instantiated and exists only as a base (see Chapter 9).
- `partial` lets a class be split across several files, which is common with generated code.
- A nested class is declared inside another class and can access its private members.

### 8.8 Overriding object members

Every class inherits `ToString`, `Equals` and `GetHashCode` from `object`. Override `ToString` to give a useful text representation. If you override `Equals`, you must also override `GetHashCode` so that equal objects produce equal hash codes; otherwise dictionaries and sets behave incorrectly.

```csharp
public override bool Equals(object? obj) =>
    obj is Point other && X == other.X && Y == other.Y;

public override int GetHashCode() => HashCode.Combine(X, Y);
```

If you need value equality, a record (Chapter 10) generates all of this for you.

## 9. Inheritance and interfaces

Inheritance lets a class reuse and extend another class’s behaviour. Interfaces define contracts that unrelated classes can promise to fulfil. Together they enable polymorphism: writing code against a general type and letting each concrete type supply its own behaviour at runtime.

### 9.1 Inheritance

A derived class inherits all non-private members of its base class and can add new ones. C# allows only one base class, but any number of interfaces. Every type ultimately derives from `object`.

```csharp
public class Animal
{
    public string Name { get; }
    public Animal(string name) => Name = name;

    public virtual string Speak() => "...";
}

public class Dog : Animal
{
    public Dog(string name) : base(name) { }      // call the base constructor

    public override string Speak() => "Woof";
}
```

The derived constructor must call a base constructor with `: base(...)` when the base class has no parameterless constructor.

### 9.2 virtual, override, abstract and sealed

A member marked `virtual` may be replaced in a derived class with `override`. An `abstract` member has no body and must be overridden; a class containing one must itself be `abstract`. `sealed` stops further inheritance or overriding. Inside an override, `base.Member()` calls the original implementation.

| Keyword | Meaning |
| --- | --- |
| `virtual` | Derived classes may override this member |
| `override` | Replaces an inherited virtual or abstract member |
| `abstract` | Member has no body and must be overridden; class cannot be instantiated |
| `sealed` | Class cannot be inherited, or an override cannot be overridden again |
| `base` | Refers to the base class’s members or constructor |
| `new` | Hides an inherited member instead of overriding it (rarely wanted) |

### 9.3 Abstract classes

An abstract class captures what related types have in common. It can contain shared code and state, but leaves some members for each derived class to define.

```csharp
public abstract class Shape
{
    public abstract double Area();
    public string Describe() => $"{GetType().Name} with area {Area():F2}";
}

public class Circle(double radius) : Shape
{
    public override double Area() => Math.PI * radius * radius;
}

public class Rectangle(double w, double h) : Shape
{
    public override double Area() => w * h;
}
```

### 9.4 Polymorphism

Because a `Circle` is a `Shape`, it can be stored in a `Shape` variable. Calling a virtual method on that variable runs the override for the object’s actual type. This lets you write general code that works for types that do not exist yet.

```csharp
Shape[] shapes = [new Circle(1), new Rectangle(2, 3)];
foreach (Shape s in shapes)
    Console.WriteLine(s.Describe());
// Circle with area 3.14
// Rectangle with area 6.00
```

### 9.5 Interfaces

An interface declares members that implementing types must provide. A class can implement many interfaces, which lets unrelated types share a capability. Interfaces can also contain default implementations and static members.

```csharp
public interface IPayable
{
    decimal Amount { get; }
    void Pay();
    string Summary() => $"Pay {Amount:C}";     // default implementation
}

public class Invoice(decimal amount) : IPayable
{
    public decimal Amount => amount;
    public void Pay() => Console.WriteLine($"Paid {Amount:C}");
}

IPayable bill = new Invoice(500);
bill.Pay();
```

When two interfaces declare the same member, implement it explicitly by prefixing the interface name. An explicit member can only be called through a variable of that interface type.

```csharp
public class Report : IPrintable, IExportable
{
    void IPrintable.Output() => Console.WriteLine("Printing");
    void IExportable.Output() => Console.WriteLine("Exporting");
}
```

### 9.6 Abstract class or interface?

Use an abstract class when types are closely related and share code or state (an “is-a” relationship). Use an interface when unrelated types share a capability (a “can-do” relationship), or when a type needs to fit into several roles.

|  | Abstract class | Interface |
| --- | --- | --- |
| A type can inherit | One | Many |
| Instance fields and state | Yes | No |
| Constructors | Yes | No |
| Typical relationship | is-a | can-do |

### 9.7 Casting between types

Converting a derived type to a base type (upcasting) is always safe and implicit. Converting back (downcasting) can fail, so check first with a type pattern.

```csharp
Animal a = new Dog("Rex");            // upcast: implicit
if (a is Dog dog)                     // safe downcast
    Console.WriteLine(dog.Speak());

Dog? maybe = a as Dog;                // null if not a Dog
Dog sure = (Dog)a;                    // throws InvalidCastException if not a Dog
```

### 9.8 Important built-in interfaces

| Interface | Implement it to |
| --- | --- |
| `IEnumerable<T>` | Make a type usable in `foreach` and LINQ |
| `IComparable<T>` | Give a type a natural sort order |
| `IComparer<T>` | Provide an alternative sort order |
| `IEquatable<T>` | Provide fast, typed equality |
| `IEqualityComparer<T>` | Customise equality for dictionaries and sets |
| `IDisposable` / `IAsyncDisposable` | Release unmanaged resources (Chapter 11) |
| `IFormattable` | Support custom format strings |

## 10. Structs, records, enums and tuples

Classes are not the only way to define types. Structs are lightweight value types, records are types designed for holding data with value equality, enums name a fixed set of constants, and tuples group values without declaring a type at all.

### 10.1 Structs

A struct is a value type: assigning it copies all its data, and it usually lives inline rather than on the heap. Structs suit small, simple values such as points, colours or money amounts. They cannot inherit from other structs or classes, but they can implement interfaces.

```csharp
public readonly struct Point(double x, double y)
{
    public double X { get; } = x;
    public double Y { get; } = y;
    public double DistanceTo(Point p) => Math.Sqrt(Math.Pow(X - p.X, 2) + Math.Pow(Y - p.Y, 2));
}

var a = new Point(0, 0);
var b = a;          // b is an independent copy
```

Prefer `readonly struct` so the value cannot change after creation; mutable structs cause confusing bugs because copies are made silently. Keep structs small, roughly 16 bytes or less. A `ref struct` can live only on the stack and is used for high-performance types such as `Span<T>`.

### 10.2 Records

A record is a type built for data. The compiler generates value-based equality, a readable `ToString`, deconstruction, and support for `with` expressions. A positional record declares its properties in one line.

```csharp
public record Person(string Name, int Age);

var p1 = new Person("Asha", 25);
var p2 = new Person("Asha", 25);

Console.WriteLine(p1 == p2);     // True: compares values, not references
Console.WriteLine(p1);           // Person { Name = Asha, Age = 25 }

var older = p1 with { Age = 26 };  // copy with one property changed
var (name, age) = p1;              // deconstruct
```

Positional record properties are `init`-only, so records are immutable by default. Records can inherit from other records, and `record struct` gives the same features to a value type.

```csharp
public record Employee(string Name, int Age, string Department) : Person(Name, Age);
public readonly record struct Rgb(byte R, byte G, byte B);
```

### 10.3 Choosing class, struct or record

|  | `class` | `struct` | `record` |
| --- | --- | --- | --- |
| Kind | Reference | Value | Reference (`record struct` is a value) |
| `==` compares | References | Not defined unless you overload it | Property values |
| Inheritance | Yes | No | From other records only |
| Best for | Objects with identity and behaviour | Small, immutable values | Immutable data, DTOs, messages |

### 10.4 Enums

An enum defines a set of named integer constants, making code more readable than magic numbers. By default the values start at 0 and increase by one.

```csharp
public enum OrderStatus { Pending, Shipped, Delivered, Cancelled }

OrderStatus s = OrderStatus.Shipped;
int code = (int)s;                                   // 1
string text = s.ToString();                          // "Shipped"
OrderStatus parsed = Enum.Parse<OrderStatus>("Delivered");
bool ok = Enum.TryParse("Lost", out OrderStatus result);   // false

foreach (OrderStatus v in Enum.GetValues<OrderStatus>())
    Console.WriteLine(v);
```

An enum marked with `[Flags]` represents a combination of options. Give each member a power-of-two value so they can be combined with `|` and tested with `HasFlag` or `&`.

```csharp
[Flags]
public enum Permission { None = 0, Read = 1, Write = 2, Execute = 4 }

var p = Permission.Read | Permission.Write;
bool canWrite = p.HasFlag(Permission.Write);   // true
p &= ~Permission.Write;                        // remove Write
Console.WriteLine(p);                          // Read
```

### 10.5 Tuples

A tuple groups several values into one without declaring a type. Elements can be named, and tuples can be deconstructed into separate variables. They are ideal for returning multiple values from a method or for short-lived groupings.

```csharp
var person = (Name: "Asha", Age: 25);
Console.WriteLine(person.Name);

var (name, age) = person;      // deconstruct
var (_, onlyAge) = person;     // discard what you do not need

int a = 1, b = 2;
(a, b) = (b, a);               // swap
```

For data that is passed around widely or has behaviour, prefer a record so the type has a name.

### 10.6 Deconstruction for your own types

Add a `Deconstruct` method to any type to support deconstruction syntax.

```csharp
public class Size(int width, int height)
{
    public void Deconstruct(out int w, out int h) { w = width; h = height; }
}

var (w, h) = new Size(1920, 1080);
```

## 11. Exceptions and disposal

An exception signals that something went wrong and the current code cannot continue normally. When one is thrown, the runtime unwinds the call stack looking for a matching `catch` block; if none is found, the program terminates. This chapter covers handling and throwing exceptions, and releasing resources reliably with `IDisposable` and `using`.

### 11.1 try, catch and finally

Put code that might fail in a `try` block and handle specific failures in `catch` blocks, ordered from most specific to most general. A `finally` block always runs, whether or not an exception occurred, and is used for cleanup. A `when` filter catches an exception only if a condition is true.

```csharp
try
{
    string text = File.ReadAllText(path);
    int value = int.Parse(text);
    Console.WriteLine(100 / value);
}
catch (FileNotFoundException)
{
    Console.WriteLine("File not found.");
}
catch (FormatException ex)
{
    Console.WriteLine($"Bad number: {ex.Message}");
}
catch (Exception ex) when (ex is DivideByZeroException)
{
    Console.WriteLine("Value was zero.");
}
finally
{
    Console.WriteLine("Done.");
}
```

To log an exception and let it continue upward, use `throw;` on its own. This preserves the original stack trace; `throw ex;` resets it and makes debugging harder. To add context, wrap the original as the inner exception.

```csharp
catch (SqlException ex)
{
    logger.LogError(ex, "Query failed");
    throw;                                                   // rethrow unchanged
    // or: throw new DataAccessException("Could not load orders", ex);
}
```

### 11.2 Throwing exceptions

Throw an exception when a method cannot do what its name promises, most often because an argument is invalid. .NET provides guard helpers that make these checks one line long, and a `throw` can be used inside an expression.

```csharp
public void SetAge(int age)
{
    ArgumentOutOfRangeException.ThrowIfNegative(age);
    _age = age;
}

public Order(string id)
{
    ArgumentException.ThrowIfNullOrEmpty(id);
    Id = id;
}

string name = input ?? throw new ArgumentNullException(nameof(input));
```

### 11.3 Custom exceptions

Create a custom exception when callers need to catch a specific failure from your code. Derive from `Exception` (or a more specific type), end the name with `Exception`, and add properties for any useful details.

```csharp
public class InsufficientFundsException(decimal needed)
    : Exception($"Insufficient funds: {needed:C} more required.")
{
    public decimal Needed { get; } = needed;
}
```

### 11.4 What an exception contains

Every exception has a `Message` describing the problem, a `StackTrace` showing where it happened, and an optional `InnerException` holding the original cause. `ToString()` returns all of this together and is what you should log.

### 11.5 Common exception types

| Exception | Typical cause |
| --- | --- |
| `NullReferenceException` | Using a member of a `null` reference |
| `ArgumentException`, `ArgumentNullException`, `ArgumentOutOfRangeException` | A method received an invalid argument |
| `InvalidOperationException` | The object is in the wrong state, such as calling `First()` on an empty list |
| `IndexOutOfRangeException` | An array index outside its bounds |
| `KeyNotFoundException` | Reading a missing dictionary key |
| `FormatException` | Parsing text that is not in the expected format |
| `InvalidCastException` | A cast between incompatible types |
| `OverflowException` | Checked arithmetic exceeded a type’s range |
| `DivideByZeroException` | Integer division by zero |
| `NotImplementedException`, `NotSupportedException` | Code not written yet, or an operation not supported |
| `IOException`, `FileNotFoundException`, `UnauthorizedAccessException` | File system problems |
| `HttpRequestException` | A failed HTTP call |
| `OperationCanceledException`, `TaskCanceledException` | An operation was cancelled |
| `TimeoutException` | An operation took too long |

### 11.6 IDisposable and the using statement

The garbage collector frees memory, but it does not promptly close files, network connections or database handles. Types that hold such resources implement `IDisposable`, and you must call `Dispose` when finished. The `using` statement does this automatically, even if an exception is thrown.

```csharp
// using declaration: disposed at the end of the enclosing scope
using var reader = new StreamReader("data.txt");
string firstLine = reader.ReadLine() ?? "";

// using block: disposed at the end of the block
using (var writer = new StreamWriter("out.txt"))
{
    writer.WriteLine("Hello");
}

// asynchronous disposal
await using var connection = await OpenConnectionAsync();
```

To make your own type disposable, implement `IDisposable` and release resources in `Dispose`. Make `Dispose` safe to call more than once.

```csharp
public sealed class LogFile : IDisposable
{
    private readonly StreamWriter _writer = new("app.log", append: true);
    private bool _disposed;

    public void Write(string line) => _writer.WriteLine(line);

    public void Dispose()
    {
        if (_disposed) return;
        _writer.Dispose();
        _disposed = true;
    }
}
```

### 11.7 Guidelines

- Catch only exceptions you can handle meaningfully; let the rest propagate.
- Never leave a `catch` block empty, because it hides bugs.
- Do not use exceptions for normal control flow; use `TryParse`, `TryGetValue` and similar methods instead.
- Validate arguments at the start of public methods.
- Always release resources with `using` or `finally`.

## 12. Generics

Generics let you write a class, interface or method once and use it with any type, without losing type safety or paying for conversions. `List<int>` and `List<string>` are the same generic class, `List<T>`, with the type parameter `T` filled in differently. The compiler checks every use, so you cannot accidentally put a string into a `List<int>`.

### 12.1 Generic classes and methods

Declare type parameters in angle brackets after the name. By convention, a single parameter is called `T`, and multiple parameters use descriptive names starting with `T`. The compiler usually infers type arguments for generic methods from the arguments you pass.

```csharp
public class Box<T>(T value)
{
    public T Value { get; } = value;
}

public class Pair<TFirst, TSecond>(TFirst first, TSecond second)
{
    public TFirst First { get; } = first;
    public TSecond Second { get; } = second;
}

public static void Swap<T>(ref T a, ref T b) => (a, b) = (b, a);

var box = new Box<int>(42);
int x = 1, y = 2;
Swap(ref x, ref y);          // T inferred as int
```

### 12.2 Constraints

Without constraints, the compiler only lets you treat `T` as an `object`. A `where` clause restricts which types can be used, and in return lets you call members those types are guaranteed to have.

```csharp
public static T Max<T>(T a, T b) where T : IComparable<T>
    => a.CompareTo(b) >= 0 ? a : b;

Max(3, 7);           // 7
Max("apple", "pear"); // "pear"
```

| Constraint | The type argument must |
| --- | --- |
| `where T : class` | Be a reference type |
| `where T : struct` | Be a non-nullable value type |
| `where T : notnull` | Be a non-nullable type |
| `where T : unmanaged` | Be a value type containing no references |
| `where T : new()` | Have a public parameterless constructor |
| `where T : SomeBase` | Be `SomeBase` or derive from it |
| `where T : ISomething` | Implement the interface |
| `where T : INumber<T>` | Be a numeric type (generic math) |

### 12.3 Generic math

Interfaces such as `INumber<T>` let you write one algorithm that works for every numeric type, using operators directly on `T`.

```csharp
using System.Numerics;

public static T Sum<T>(IEnumerable<T> values) where T : INumber<T>
{
    T total = T.Zero;
    foreach (T v in values) total += v;
    return total;
}

Sum([1, 2, 3]);           // 6
Sum([1.5, 2.5]);          // 4.0
```

### 12.4 Generic interfaces and variance

Generic interfaces work the same way as generic classes. Variance controls whether a generic type can be converted when its type argument is more or less derived. `out T` (covariance) means `T` is only returned, so an `IEnumerable<string>` can be used where an `IEnumerable<object>` is expected. `in T` (contravariance) means `T` is only accepted as input.

```csharp
public interface IRepository<T> where T : class
{
    T? GetById(int id);
    IReadOnlyList<T> GetAll();
    void Add(T item);
}

IEnumerable<object> items = new List<string> { "a", "b" };   // covariance
```

### 12.5 default and typeof

`default(T)`, or simply `default` where the type is known, gives `null` for reference types and zero for value types. `typeof(T)` returns the runtime `Type` of the type argument.

```csharp
T? FirstOrNothing<T>(IList<T> list) => list.Count > 0 ? list[0] : default;
Console.WriteLine(typeof(List<int>).Name);   // List`1
```

## 13. Delegates, lambdas and events

In C#, behaviour can be treated as data: you can store a method in a variable, pass it to another method, and call it later. Delegates are the types that make this possible, lambdas are the concise syntax for writing small functions, and events build on delegates to let objects notify each other.

### 13.1 Delegates

A delegate is a type-safe reference to a method with a particular signature. Any method with a matching parameter list and return type can be assigned to it.

```csharp
public delegate int MathOperation(int a, int b);

int Add(int a, int b) => a + b;
int Multiply(int a, int b) => a * b;

MathOperation op = Add;
Console.WriteLine(op(3, 4));   // 7
op = Multiply;
Console.WriteLine(op(3, 4));   // 12
```

### 13.2 Func, Action and Predicate

You rarely need to declare delegate types, because .NET provides generic ones for almost every signature. `Action` represents a method that returns nothing, `Func` one that returns a value (the last type argument is the return type), and `Predicate<T>` a test that returns `bool`.

| Delegate | Represents | Example |
| --- | --- | --- |
| `Action` | No parameters, no result | `Action hello = () => Console.WriteLine("Hi");` |
| `Action<T1, ...>` | Parameters, no result | `Action<string> print = Console.WriteLine;` |
| `Func<TResult>` | No parameters, returns a value | `Func<int> answer = () => 42;` |
| `Func<T1, ..., TResult>` | Parameters, returns a value | `Func<int, int, int> add = (a, b) => a + b;` |
| `Predicate<T>` | A test returning `bool` | `Predicate<int> isEven = n => n % 2 == 0;` |

Passing behaviour as an argument is what makes methods like `List<T>.FindAll` and all of LINQ so flexible:

```csharp
List<int> numbers = [1, 2, 3, 4, 5, 6];
List<int> evens = numbers.FindAll(n => n % 2 == 0);   // { 2, 4, 6 }

int Apply(int value, Func<int, int> transform) => transform(value);
Apply(5, x => x * x);   // 25
```

### 13.3 Lambda expressions

A lambda is an anonymous function written as `parameters => body`. The body can be a single expression or a block of statements. Parameter types are usually inferred from the delegate type the lambda is assigned to.

```csharp
Func<int, int> square = x => x * x;
Func<int, int, int> add = (a, b) => a + b;
Action greet = () => Console.WriteLine("Hello");

Func<int, string> classify = n =>
{
    if (n < 0) return "negative";
    return n == 0 ? "zero" : "positive";
};

var parse = (string s) => int.Parse(s);           // natural type: Func<string, int>
Func<int, Task<string>> load = async id => await LoadAsync(id);
```

### 13.4 Closures

A lambda can use variables from the method around it. It captures the variable itself, not a copy of its value, so later changes to the variable are visible inside the lambda. Mark a lambda `static` to forbid captures when you want to avoid this.

```csharp
int counter = 0;
Action increment = () => counter++;
increment();
increment();
Console.WriteLine(counter);   // 2
```

### 13.5 Events

An event lets an object (the publisher) notify other objects (subscribers) that something happened. Subscribers attach handlers with `+=` and detach them with `-=`. Only the class that declares the event can raise it. The standard pattern uses `EventHandler` or `EventHandler<T>`, whose handlers receive the sender and the event data.

```csharp
public class Downloader
{
    public event EventHandler<int>? ProgressChanged;
    public event EventHandler? Completed;

    public async Task RunAsync()
    {
        for (int pct = 0; pct <= 100; pct += 25)
        {
            await Task.Delay(100);
            ProgressChanged?.Invoke(this, pct);     // raise the event
        }
        Completed?.Invoke(this, EventArgs.Empty);
    }
}

var d = new Downloader();
d.ProgressChanged += (sender, pct) => Console.WriteLine($"{pct}%");
d.Completed += (sender, e) => Console.WriteLine("Finished");
await d.RunAsync();
```

Always unsubscribe handlers from long-lived publishers when the subscriber is no longer needed. Otherwise the publisher keeps a reference to the subscriber and it can never be garbage collected.

### 13.6 Expression trees

When a lambda is assigned to `Expression<TDelegate>` instead of a delegate type, the compiler builds a data structure describing the code rather than compiled code. Libraries such as Entity Framework read these trees and translate them into SQL.

```csharp
using System.Linq.Expressions;

Expression<Func<int, bool>> isAdult = age => age >= 18;
Console.WriteLine(isAdult);               // age => (age >= 18)
Func<int, bool> compiled = isAdult.Compile();
```

## 14. LINQ

Language Integrated Query (LINQ) is a set of methods for filtering, transforming, sorting, grouping and aggregating data. It works on any `IEnumerable<T>` (arrays, lists, dictionaries, files read line by line) and, through `IQueryable<T>`, on databases. LINQ replaces most hand-written loops with short, readable pipelines.

### 14.1 Method syntax and query syntax

LINQ can be written as a chain of extension methods, or in a SQL-like query syntax that the compiler translates into the same method calls. Method syntax is more common and supports every operator.

```csharp
var people = new List<Person> { new("Asha", 25), new("Ravi", 17), new("Meera", 32) };

// Method syntax
List<string> adults = people
    .Where(p => p.Age >= 18)
    .OrderBy(p => p.Name)
    .Select(p => p.Name)
    .ToList();

// Query syntax (equivalent)
var adults2 = from p in people
              where p.Age >= 18
              orderby p.Name
              select p.Name;
```

### 14.2 Deferred execution

Most LINQ operators do not run when you call them. They build a query that runs only when you enumerate the result, for example with `foreach`, or when you call a method that needs the results, such as `ToList`, `Count` or `First`. This means a query sees the data as it is at the time of enumeration, and enumerating it twice runs it twice. Call `ToList()` once when you need to reuse the results.

```csharp
var query = numbers.Where(n => n > 2);   // nothing has run yet
numbers.Add(10);
foreach (var n in query) { }             // runs now, and includes 10
```

### 14.3 The operators

| Category | Operators | Purpose |
| --- | --- | --- |
| Filtering | `Where`, `OfType<T>`, `Distinct`, `DistinctBy` | Keep only matching items |
| Projection | `Select`, `SelectMany`, `Cast<T>` | Transform each item; flatten nested sequences |
| Sorting | `OrderBy`, `OrderByDescending`, `ThenBy`, `ThenByDescending`, `Order`, `Reverse` | Change order |
| Element | `First`, `FirstOrDefault`, `Single`, `SingleOrDefault`, `Last`, `LastOrDefault`, `ElementAt` | Pick one item |
| Quantifiers | `Any`, `All`, `Contains`, `SequenceEqual` | Answer yes/no questions |
| Aggregation | `Count`, `Sum`, `Average`, `Min`, `Max`, `MinBy`, `MaxBy`, `Aggregate` | Reduce to one value |
| Partitioning | `Skip`, `Take`, `SkipWhile`, `TakeWhile`, `TakeLast`, `Chunk` | Take part of a sequence |
| Sets | `Union`, `Intersect`, `Except` and their `...By` versions | Combine sequences |
| Grouping and joining | `GroupBy`, `ToLookup`, `CountBy`, `Join`, `GroupJoin`, `Zip` | Group items or match two sequences |
| Generation | `Enumerable.Range`, `Enumerable.Repeat`, `Enumerable.Empty`, `Append`, `Prepend`, `Concat` | Create or extend sequences |
| Conversion | `ToList`, `ToArray`, `ToDictionary`, `ToHashSet` | Run the query and store results |

### 14.4 Common patterns

Grouping collects items that share a key. Each group has a `Key` and is itself a sequence of its items.

```csharp
var byDepartment = employees
    .GroupBy(e => e.Department)
    .Select(g => new
    {
        Department = g.Key,
        Count = g.Count(),
        AverageSalary = g.Average(e => e.Salary)
    });
```

A join matches items from two sequences by a key, like a SQL inner join.

```csharp
var orderSummaries = orders.Join(
    customers,
    order => order.CustomerId,
    customer => customer.Id,
    (order, customer) => new { customer.Name, order.Total });
```

Other everyday examples:

```csharp
var allStudents = classes.SelectMany(c => c.Students);    // flatten
var byId = people.ToDictionary(p => p.Id);                // index by key
var topThree = scores.OrderByDescending(s => s).Take(3);
bool anyMinors = people.Any(p => p.Age < 18);
var oldest = people.MaxBy(p => p.Age);
var pages = items.Chunk(20);                              // batches of 20
int total = Enumerable.Range(1, 100).Sum();               // 5050
```

### 14.5 Methods that throw

Some element and aggregation operators throw an `InvalidOperationException` when the sequence is empty or has no match. Use the `OrDefault` variants when an empty result is possible.

| Throws if nothing matches | Safe alternative |
| --- | --- |
| `First()` | `FirstOrDefault()` |
| `Last()` | `LastOrDefault()` |
| `Single()` (also throws if more than one matches) | `SingleOrDefault()` |
| `Max()`, `Min()`, `Average()` on an empty sequence | `DefaultIfEmpty().Max()` |

### 14.6 IEnumerable versus IQueryable

LINQ on an `IEnumerable<T>` runs in memory using delegates. LINQ on an `IQueryable<T>`, such as an Entity Framework `DbSet`, is translated into another language (usually SQL) and runs in the database. With `IQueryable`, put filters before `ToList()` so the database does the work instead of loading every row into memory.

## 15. Async and concurrency

Much of a program’s time is spent waiting: for a web request, a database query, or a file read. Asynchronous code lets a thread do other work during that wait instead of sitting blocked, which keeps user interfaces responsive and lets servers handle many more requests. Concurrency and parallelism, covered at the end of the chapter, are about doing several things at once.

### 15.1 async and await

A `Task` represents an operation that will complete in the future. Marking a method `async` lets you use `await` inside it: `await` pauses the method until the task finishes, frees the thread in the meantime, and then resumes the method with the result. The code reads like ordinary sequential code.

```csharp
public async Task<string> GetPageAsync(string url, CancellationToken ct = default)
{
    using var http = new HttpClient();
    string html = await http.GetStringAsync(url, ct);   // thread is free while waiting
    return html;
}

string page = await GetPageAsync("https://example.com");
```

| Return type | Use when |
| --- | --- |
| `Task` | The method produces no result |
| `Task<T>` | The method produces a result of type `T` |
| `ValueTask` / `ValueTask<T>` | The method often completes without waiting (a performance optimisation) |
| `IAsyncEnumerable<T>` | The method produces a stream of results over time |
| `void` | Only for event handlers |

### 15.2 Running tasks together

Starting several tasks before awaiting any of them lets them run concurrently. `Task.WhenAll` waits for all of them; `Task.WhenAny` returns as soon as the first one finishes.

```csharp
Task<string> a = GetPageAsync(url1);
Task<string> b = GetPageAsync(url2);
string[] pages = await Task.WhenAll(a, b);       // both downloads run at once

Task finished = await Task.WhenAny(a, b);        // whichever completes first

await Task.Delay(TimeSpan.FromSeconds(1));       // non-blocking pause
int result = await Task.Run(() => HeavyCalculation());  // move CPU work off this thread
string s = await a.WaitAsync(TimeSpan.FromSeconds(5));  // add a timeout
```

### 15.3 Cancellation

Long-running operations should accept a `CancellationToken` so callers can stop them. A `CancellationTokenSource` creates the token and signals cancellation, either on demand or after a timeout. Pass the token down to every async call you make.

```csharp
using var cts = new CancellationTokenSource(TimeSpan.FromSeconds(10));
try
{
    await ProcessAsync(cts.Token);
}
catch (OperationCanceledException)
{
    Console.WriteLine("Cancelled or timed out.");
}

async Task ProcessAsync(CancellationToken ct)
{
    foreach (var item in items)
    {
        ct.ThrowIfCancellationRequested();
        await HandleAsync(item, ct);
    }
}
```

### 15.4 Async streams

An async iterator combines `async` with `yield return` to produce values over time. Consume it with `await foreach`.

```csharp
async IAsyncEnumerable<int> ReadSensorAsync()
{
    for (int i = 0; i < 5; i++)
    {
        await Task.Delay(200);
        yield return Random.Shared.Next(100);
    }
}

await foreach (int reading in ReadSensorAsync())
    Console.WriteLine(reading);
```

### 15.5 Rules for async code

- Name async methods with an `Async` suffix.
- Use async all the way up the call chain. Blocking on a task with `.Result` or `.Wait()` wastes a thread and can deadlock.
- Avoid `async void` except for event handlers, because its exceptions cannot be caught by the caller.
- Exceptions thrown inside a task are rethrown when it is awaited, so ordinary `try`/`catch` works.
- In library code, `await task.ConfigureAwait(false)` avoids resuming on the caller’s context.

### 15.6 Parallelism

Async is about waiting efficiently; parallelism is about using several CPU cores at once for computation. The `Parallel` class splits work across threads, and PLINQ does the same for LINQ queries.

```csharp
Parallel.For(0, 1000, i => Compute(i));
Parallel.ForEach(files, file => Compress(file));

await Parallel.ForEachAsync(urls,
    new ParallelOptions { MaxDegreeOfParallelism = 4 },
    async (url, ct) => await DownloadAsync(url, ct));

var primes = numbers.AsParallel().Where(IsPrime).ToList();
```

### 15.7 Thread safety

When several threads access the same data and at least one writes to it, you must synchronise access or results will be corrupted. A `lock` lets only one thread at a time run a block of code. `Interlocked` performs simple atomic operations. `SemaphoreSlim` limits how many callers can enter at once and works with `await`. Concurrent collections handle synchronisation internally.

```csharp
private readonly Lock _gate = new();
private int _count;

public void Increment()
{
    lock (_gate) { _count++; }
}

Interlocked.Increment(ref _count);              // atomic, no lock needed

var throttle = new SemaphoreSlim(3);            // at most 3 at a time
await throttle.WaitAsync();
try { await DoWorkAsync(); }
finally { throttle.Release(); }

var cache = new ConcurrentDictionary<string, int>();
cache.AddOrUpdate("hits", 1, (key, old) => old + 1);
```

You cannot `await` inside a `lock` block; use `SemaphoreSlim` when the protected code is asynchronous.

For producer-consumer pipelines, `Channel<T>` passes items safely between tasks:

```csharp
using System.Threading.Channels;

var channel = Channel.CreateUnbounded<int>();
_ = Task.Run(async () =>
{
    for (int i = 0; i < 5; i++) await channel.Writer.WriteAsync(i);
    channel.Writer.Complete();
});

await foreach (int item in channel.Reader.ReadAllAsync())
    Console.WriteLine(item);
```

### 15.8 Timers and measuring time

`PeriodicTimer` runs code at a regular interval in async code. `Stopwatch` measures elapsed time precisely.

```csharp
using var timer = new PeriodicTimer(TimeSpan.FromSeconds(1));
while (await timer.WaitForNextTickAsync(ct))
    Console.WriteLine(DateTime.Now);

var sw = Stopwatch.StartNew();
DoWork();
Console.WriteLine($"Took {sw.ElapsedMilliseconds} ms");
```

## 16. Files, streams, JSON and HTTP

Most real programs read and write data: configuration files, logs, CSV exports, JSON from web APIs. .NET provides simple one-line helpers for common cases and streams for large or continuous data. The types in this chapter live mainly in `System.IO`, `System.Text.Json` and `System.Net.Http`.

### 16.1 Reading and writing whole files

The static `File` class reads or writes an entire file in one call. These methods are ideal for small and medium files. Every method has an asynchronous version ending in `Async`.

```csharp
string text = File.ReadAllText("notes.txt");
string[] lines = File.ReadAllLines("data.csv");
byte[] bytes = File.ReadAllBytes("image.png");

File.WriteAllText("out.txt", "Hello");          // creates or overwrites
File.AppendAllText("log.txt", "New entry\n");
await File.WriteAllLinesAsync("list.txt", items);

if (File.Exists("old.txt"))
{
    File.Copy("old.txt", "backup.txt", overwrite: true);
    File.Delete("old.txt");
}
```

For large files, `File.ReadLines` reads lazily one line at a time instead of loading the whole file into memory.

```csharp
foreach (string line in File.ReadLines("huge.log"))
    if (line.Contains("ERROR")) Console.WriteLine(line);
```

### 16.2 Directories and paths

`Directory` manages folders, and `Path` builds and takes apart file paths. Always combine paths with `Path.Combine` instead of string concatenation so the code works on Windows, Linux and macOS.

```csharp
Directory.CreateDirectory("output/reports");    // creates all missing folders
string[] csvFiles = Directory.GetFiles("data", "*.csv", SearchOption.AllDirectories);

string path = Path.Combine("data", "2026", "report.csv");
Path.GetFileName(path);                    // report.csv
Path.GetFileNameWithoutExtension(path);    // report
Path.GetExtension(path);                   // .csv
Path.GetDirectoryName(path);               // data/2026
Path.GetFullPath("report.csv");            // absolute path

string appFolder = AppContext.BaseDirectory;
string docs = Environment.GetFolderPath(Environment.SpecialFolder.MyDocuments);
```

`FileInfo` and `DirectoryInfo` offer the same operations as objects, along with properties such as `Length` and `LastWriteTime`.

### 16.3 Streams

A stream is a sequence of bytes that you read or write incrementally. Streams let you process data larger than memory and work with network connections and compression. `StreamReader` and `StreamWriter` add text handling on top of a stream. Always dispose streams with `using`.

```csharp
using (var reader = new StreamReader("input.txt"))
{
    string? line;
    while ((line = reader.ReadLine()) is not null)
        Console.WriteLine(line);
}

using (var writer = new StreamWriter("output.txt", append: true))
{
    writer.WriteLine("A line of text");
}

using var source = File.OpenRead("big.bin");
using var destination = File.Create("copy.bin");
await source.CopyToAsync(destination);
```

`MemoryStream` is a stream backed by a byte array in memory, and `BinaryReader` and `BinaryWriter` read and write primitive values in binary form. To convert between strings and bytes, use an encoding such as `Encoding.UTF8.GetBytes(text)` and `Encoding.UTF8.GetString(bytes)`.

### 16.4 JSON

`System.Text.Json` converts objects to JSON (serialisation) and back (deserialisation). By default, property names are matched exactly; options let you use camelCase, ignore case, indent the output, and write enums as strings.

```csharp
using System.Text.Json;
using System.Text.Json.Serialization;

public record Product(int Id, string Name, decimal Price);

var options = new JsonSerializerOptions
{
    WriteIndented = true,
    PropertyNamingPolicy = JsonNamingPolicy.CamelCase,
    PropertyNameCaseInsensitive = true
};

var product = new Product(1, "Laptop", 55000m);
string json = JsonSerializer.Serialize(product, options);
// { "id": 1, "name": "Laptop", "price": 55000 }

Product? back = JsonSerializer.Deserialize<Product>(json, options);
```

Attributes customise individual properties:

```csharp
public class User
{
    [JsonPropertyName("user_name")] public string Name { get; set; } = "";
    [JsonIgnore] public string PasswordHash { get; set; } = "";
}
```

When you do not have a class that matches the JSON, read it as a document:

```csharp
using var doc = JsonDocument.Parse(json);
int id = doc.RootElement.GetProperty("id").GetInt32();

var node = System.Text.Json.Nodes.JsonNode.Parse(json)!;
string? name = (string?)node["name"];
```

### 16.5 HTTP requests

`HttpClient` sends HTTP requests. The `System.Net.Http.Json` extensions combine requests with JSON serialisation. Create one `HttpClient` and reuse it (or use `IHttpClientFactory` in applications with dependency injection); creating a new client per request can exhaust network sockets.

```csharp
using System.Net.Http.Json;

var http = new HttpClient { BaseAddress = new Uri("https://api.example.com/") };

Product? p = await http.GetFromJsonAsync<Product>("products/1");

HttpResponseMessage response = await http.PostAsJsonAsync("products", newProduct);
response.EnsureSuccessStatusCode();                 // throws on 4xx/5xx
Product? created = await response.Content.ReadFromJsonAsync<Product>();
```

### 16.6 XML and CSV

LINQ to XML (`System.Xml.Linq`) loads and queries XML documents. Simple CSV files can be read with `File.ReadLines` and `Split`; for CSV with quoted fields or commas inside values, use a library such as CsvHelper.

```csharp
using System.Xml.Linq;

XDocument doc = XDocument.Load("books.xml");
var titles = doc.Descendants("book").Select(b => (string?)b.Element("title"));

var rows = File.ReadLines("people.csv")
    .Skip(1)                                   // skip header
    .Select(line => line.Split(','))
    .Select(f => new { Name = f[0], Age = int.Parse(f[1]) });
```

## 17. Everyday library

The .NET base class library contains thousands of ready-made types. This chapter covers the ones you will reach for almost daily: dates and times, mathematics, random numbers, regular expressions, the environment, and culture-aware formatting.

### 17.1 Dates and times

`DateTime` represents a date and time. `DateTimeOffset` adds the offset from UTC and is the better choice for timestamps that cross time zones. `DateOnly` and `TimeOnly` hold just a date or just a time, and `TimeSpan` represents a duration.

```csharp
DateTime now = DateTime.Now;           // local time
DateTime utc = DateTime.UtcNow;        // store and compare in UTC
DateTime today = DateTime.Today;       // midnight today
var birthday = new DateTime(1998, 12, 19);

DateTime nextWeek = today.AddDays(7);
int year = birthday.Year;
DayOfWeek day = birthday.DayOfWeek;

TimeSpan age = today - birthday;
Console.WriteLine(age.TotalDays);
TimeSpan ninetyMinutes = TimeSpan.FromMinutes(90);

DateOnly date = DateOnly.FromDateTime(today);
TimeOnly time = new(9, 30);
DateTimeOffset stamp = DateTimeOffset.UtcNow;
```

Formatting and parsing use format strings. `ParseExact` is the safe choice when the input format is known.

```csharp
string s1 = now.ToString("yyyy-MM-dd HH:mm");   // 2026-12-19 23:00
string s2 = now.ToString("dd MMM yyyy");        // 19 Dec 2026
string iso = now.ToString("o");                 // ISO 8601 round-trip

DateTime parsed = DateTime.ParseExact("19/12/2026", "dd/MM/yyyy", CultureInfo.InvariantCulture);
bool ok = DateTime.TryParse("2026-12-19", out DateTime d);
```

| Code | Meaning | Example |
| --- | --- | --- |
| `yyyy` / `yy` | Year | 2026 / 26 |
| `MM` / `MMM` / `MMMM` | Month | 12 / Dec / December |
| `dd` / `ddd` / `dddd` | Day | 19 / Sat / Saturday |
| `HH` / `hh` | Hour (24 h / 12 h) | 23 / 11 |
| `mm` / `ss` / `fff` | Minutes / seconds / milliseconds | 05 / 09 / 123 |
| `tt` | AM or PM | PM |
| `zzz` | UTC offset | +05:30 |

To convert between time zones, use `TimeZoneInfo`:

```csharp
var ist = TimeZoneInfo.FindSystemTimeZoneById("Asia/Kolkata");
DateTime indiaTime = TimeZoneInfo.ConvertTimeFromUtc(DateTime.UtcNow, ist);
```

### 17.2 Math

The `Math` class provides common mathematical functions and constants. Note that `Math.Round` uses banker’s rounding by default (rounding halves to the nearest even number); pass `MidpointRounding.AwayFromZero` for the school-style behaviour.

```csharp
Math.Abs(-5);                // 5
Math.Pow(2, 10);             // 1024
Math.Sqrt(144);              // 12
Math.Round(2.5);             // 2  (banker's rounding)
Math.Round(2.5, MidpointRounding.AwayFromZero);   // 3
Math.Round(3.14159, 2);      // 3.14
Math.Floor(2.7);             // 2
Math.Ceiling(2.1);           // 3
Math.Clamp(15, 0, 10);       // 10
Math.Max(3, 7);              // 7
Math.PI;  Math.E;
```

For integers larger than `long` allows, use `System.Numerics.BigInteger`.

### 17.3 Random numbers and unique IDs

`Random.Shared` is a thread-safe random number generator suitable for games and simulations. For passwords, tokens or anything security-related, use `RandomNumberGenerator` instead. `Guid` creates globally unique identifiers.

```csharp
int dice = Random.Shared.Next(1, 7);          // 1 to 6 (upper bound exclusive)
double fraction = Random.Shared.NextDouble(); // 0.0 to 1.0
Random.Shared.Shuffle(cards);

var seeded = new Random(42);                  // same sequence every run

int secure = RandomNumberGenerator.GetInt32(1_000_000);
Guid id = Guid.NewGuid();
```

### 17.4 Regular expressions

A regular expression is a pattern for matching text. Use it to validate formats, extract parts of strings, or perform complex replacements. Write patterns as verbatim strings (`@"..."`) so backslashes do not need escaping.

```csharp
using System.Text.RegularExpressions;

bool validPin = Regex.IsMatch("411001", @"^\d{6}$");

Match m = Regex.Match("Order 2026-12-19", @"(?<year>\d{4})-(?<month>\d{2})");
if (m.Success)
    Console.WriteLine(m.Groups["year"].Value);    // 2026

foreach (Match word in Regex.Matches("one two three", @"\w+"))
    Console.WriteLine(word.Value);

string tidy = Regex.Replace("too    many   spaces", @"\s+", " ");
```

For patterns used often, the `[GeneratedRegex]` attribute compiles the pattern at build time for the best performance:

```csharp
public static partial class Patterns
{
    [GeneratedRegex(@"^[^@\s]+@[^@\s]+\.[^@\s]+$")]
    public static partial Regex Email();
}

bool ok = Patterns.Email().IsMatch("asha@example.com");
```

| Pattern | Matches |
| --- | --- |
| `.` | Any character except newline |
| `\d`, `\w`, `\s` | A digit, a word character, whitespace (uppercase versions mean “not”) |
| `^`, `$` | Start and end of the input |
| `*`, `+`, `?` | Zero or more, one or more, zero or one |
| `{n}`, `{n,m}` | Exactly n, between n and m |
| `[abc]`, `[^abc]`, `[a-z]` | Any of the set, none of the set, a range |
| `(...)`, `(?<name>...)` | Capturing group, named group |
| `a\|b` | Either a or b |
| `\b` | Word boundary |

### 17.5 Environment and processes

The `Environment` class gives information about the machine and process. `Process` starts other programs.

```csharp
string? home = Environment.GetEnvironmentVariable("HOME");
int cores = Environment.ProcessorCount;
string newline = Environment.NewLine;
bool isWindows = OperatingSystem.IsWindows();

// requires: using System.Diagnostics;
Process.Start(new ProcessStartInfo("https://example.com") { UseShellExecute = true });
```

### 17.6 Culture and formatting

Numbers, dates and currencies are formatted differently around the world. Formatting uses the current culture by default. Pass a specific `CultureInfo` when the format matters, and `CultureInfo.InvariantCulture` when reading or writing data files, so the program behaves the same on every machine.

```csharp
using System.Globalization;

var india = new CultureInfo("en-IN");
Console.WriteLine(1234567.5m.ToString("C", india));   // ₹12,34,567.50

double value = double.Parse("3.14", CultureInfo.InvariantCulture);
string stored = value.ToString(CultureInfo.InvariantCulture);
```

## 18. Advanced language features

This chapter covers features you will not need every day but will meet in libraries and performance-sensitive code: operator overloading, indexers, attributes, reflection, spans, memory management and a few newer language additions.

### 18.1 Operator overloading

A type can define how operators such as `+` and `==` work on it. This makes mathematical types read naturally. Comparison operators must be overloaded in pairs (`==` with `!=`, `<` with `>`). Conversion operators define how a type converts to and from other types: `implicit` for safe conversions, `explicit` for ones that need a cast.

```csharp
public readonly record struct Vector(double X, double Y)
{
    public static Vector operator +(Vector a, Vector b) => new(a.X + b.X, a.Y + b.Y);
    public static Vector operator *(Vector v, double k) => new(v.X * k, v.Y * k);
    public static Vector operator -(Vector v) => new(-v.X, -v.Y);

    public static implicit operator Vector((double X, double Y) t) => new(t.X, t.Y);
    public static explicit operator double(Vector v) => Math.Sqrt(v.X * v.X + v.Y * v.Y);
}

Vector a = (1, 2);              // implicit conversion from a tuple
Vector b = a + a * 3;           // (4, 8)
double length = (double)b;      // explicit conversion
```

### 18.2 Indexers

An indexer lets objects be accessed with square brackets, like arrays. It is declared like a property named `this` with parameters.

```csharp
public class Matrix(int rows, int cols)
{
    private readonly double[,] _data = new double[rows, cols];

    public double this[int row, int col]
    {
        get => _data[row, col];
        set => _data[row, col] = value;
    }
}

var m = new Matrix(3, 3);
m[0, 1] = 4.5;
```

### 18.3 Attributes

Attributes attach metadata to code. The compiler, the runtime, and libraries read this metadata to change behaviour, for example to mark code as obsolete, map properties to JSON names, or configure validation.

```csharp
[Obsolete("Use CalculateTotal instead.")]
public decimal Total() => CalculateTotal();

public void Log(string message, [CallerMemberName] string caller = "")
    => Console.WriteLine($"{caller}: {message}");

public bool TryFind(string key, [NotNullWhen(true)] out string? value) { ... }
```

You can define your own attributes by deriving from `Attribute`:

```csharp
[AttributeUsage(AttributeTargets.Class | AttributeTargets.Method)]
public class AuthorAttribute(string name) : Attribute
{
    public string Name { get; } = name;
}

[Author("Asha")]
public class ReportGenerator { }
```

### 18.4 Reflection

Reflection inspects types at runtime: their properties, methods and attributes. It can also create objects and call methods whose names are known only at runtime. Frameworks use reflection heavily, but it is slow and breaks when code is trimmed, so avoid it in hot paths and prefer source generators where possible.

```csharp
Type type = typeof(Person);             // or obj.GetType()
Console.WriteLine(type.FullName);

foreach (PropertyInfo p in type.GetProperties())
    Console.WriteLine($"{p.Name}: {p.PropertyType.Name}");

object person = Activator.CreateInstance(type)!;
type.GetProperty("Name")!.SetValue(person, "Asha");

MethodInfo greet = type.GetMethod("Greet")!;
greet.Invoke(person, ["Hello"]);

AuthorAttribute? author = type.GetCustomAttribute<AuthorAttribute>();
```

### 18.5 Span\<T> and memory efficiency

`Span<T>` is a view over a contiguous region of memory: part of an array, a string, or stack memory. Slicing a span does not copy data, so parsing and processing code can avoid allocations entirely. `ReadOnlySpan<T>` is the read-only version, and many .NET APIs accept spans directly.

```csharp
int[] numbers = [1, 2, 3, 4, 5];
Span<int> middle = numbers.AsSpan(1, 3);   // { 2, 3, 4 }, no copy
middle[0] = 20;                            // changes numbers[1]

ReadOnlySpan<char> text = "2026-12-19";
int year = int.Parse(text[..4]);           // parses without creating a substring

Span<byte> buffer = stackalloc byte[256];  // memory on the stack, no garbage
```

`Span<T>` is a `ref struct`, so it can only live on the stack: it cannot be a field of a class, be captured by a lambda, or be held across an `await`. Use `Memory<T>` when you need to store the reference or use it in async code. `ArrayPool<T>.Shared` rents and returns reusable arrays to reduce allocations further.

### 18.6 Garbage collection and memory

The garbage collector (GC) automatically frees heap objects that are no longer reachable. It divides objects into generations: new objects start in generation 0, which is collected often and cheaply; objects that survive move to generations 1 and 2, which are collected less often. Objects of 85 KB or more go to the large object heap.

The GC manages memory only. Files, sockets and database connections must be released explicitly with `IDisposable` (Chapter 11). To reduce GC pressure in performance-critical code, allocate less: use structs for small values, spans for slicing, `StringBuilder` for building text, pooling for buffers, and avoid boxing value types.

### 18.7 Unsafe code and pointers

C# can work with raw pointers inside an `unsafe` block. This is needed only for interop with native code or extreme performance work, and requires `<AllowUnsafeBlocks>true</AllowUnsafeBlocks>` in the project file. `fixed` pins a managed object so the GC cannot move it while a pointer refers to it.

```csharp
unsafe
{
    int value = 10;
    int* p = &value;
    *p = 20;

    byte[] data = new byte[4];
    fixed (byte* bp = data)
        bp[0] = 255;
}
```

A safer middle ground is a `ref` local, which aliases a variable or array element without pointers:

```csharp
ref int first = ref numbers[0];
first = 100;                // numbers[0] is now 100
```

### 18.8 Other modern features

```csharp
// Type aliases for any type, including tuples
using Point = (int X, int Y);

// Collection expressions and spread
List<int> list = [1, 2, 3];
int[] combined = [..list, 4, 5];

// File-local types: visible only in this source file
file class Helper { }

// The field keyword accesses a property's backing field (C# 14)
public string Name { get; set => field = value.Trim(); }

// Extension members: properties as well as methods (C# 14)
public static class StringExtensions
{
    extension(string s)
    {
        public bool IsBlank => string.IsNullOrWhiteSpace(s);
    }
}
```

### 18.9 Source generators and Native AOT

Source generators are compiler plug-ins that write code during the build. They replace slow runtime reflection with generated code; examples include `[GeneratedRegex]`, `[JsonSerializable]` for JSON, and `[LoggerMessage]` for logging.

Native AOT (ahead-of-time compilation) compiles an application into a single native executable with fast startup and low memory use. Enable it with `<PublishAot>true</PublishAot>`. AOT applications cannot generate code at runtime, so reflection-heavy libraries may need source-generated alternatives.

## 19. Tooling and good practice

Writing C# well involves more than the language. This final chapter covers the `dotnet` command-line tool, project files, configuration, dependency injection, testing, naming conventions, and a checklist of habits that make code reliable and easy to maintain.

### 19.1 The dotnet command-line tool

The `dotnet` CLI creates, builds, runs, tests and publishes projects. Everything an IDE does can also be done from the terminal.

```bash
dotnet --info                              # installed SDKs and runtimes
dotnet new list                            # available project templates
dotnet new console -n MyApp                # console app
dotnet new classlib -n MyApp.Core          # class library
dotnet new webapi -n MyApp.Api             # web API
dotnet new xunit -n MyApp.Tests            # test project

dotnet new sln -n MyApp                    # solution file
dotnet sln add MyApp MyApp.Core MyApp.Tests
dotnet add MyApp reference MyApp.Core      # project-to-project reference
dotnet add package Serilog                 # NuGet package

dotnet build -c Release
dotnet run -- arg1 arg2                    # arguments after -- go to your program
dotnet watch run                           # rebuild on every save
dotnet test
dotnet format                              # apply code style
dotnet publish -c Release -r win-x64 --self-contained
```

### 19.2 Project files

A `.csproj` file describes a project: its output type, target framework, language settings, packages and references. A solution (`.sln` or `.slnx`) groups several projects so they can be built together.

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net10.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <TreatWarningsAsErrors>true</TreatWarningsAsErrors>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Serilog" Version="4.0.0" />
    <ProjectReference Include="..\MyApp.Core\MyApp.Core.csproj" />
  </ItemGroup>
</Project>
```

NuGet is the package manager for .NET. Packages added with `dotnet add package` appear as `PackageReference` entries and are downloaded automatically on build.

### 19.3 Configuration and logging

The .NET Generic Host provides configuration, logging and dependency injection in one place, for console apps, background services and web apps alike. Configuration is read from `appsettings.json`, environment variables and command-line arguments, with later sources overriding earlier ones.

```csharp
using Microsoft.Extensions.Hosting;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Logging;

var builder = Host.CreateApplicationBuilder(args);

string? connection = builder.Configuration["ConnectionStrings:Default"];
builder.Services.Configure<EmailOptions>(builder.Configuration.GetSection("Email"));

var host = builder.Build();
var logger = host.Services.GetRequiredService<ILogger<Program>>();
logger.LogInformation("Started at {Time}", DateTime.Now);   // structured logging
```

Use message templates with named placeholders, as above, instead of string interpolation in log calls. Logging systems can then store and search the values separately.

### 19.4 Dependency injection

Dependency injection (DI) means a class receives the objects it depends on, usually through its constructor, instead of creating them itself. This makes classes easier to test and to change. You register services with a lifetime, and the container creates and supplies them.

```csharp
builder.Services.AddSingleton<IClock, SystemClock>();      // one instance for the app
builder.Services.AddScoped<IOrderRepository, OrderRepository>();  // one per request or scope
builder.Services.AddTransient<IEmailSender, SmtpEmailSender>();   // new instance every time

public class OrderService(IOrderRepository orders, IEmailSender email, ILogger<OrderService> log)
{
    public async Task PlaceAsync(Order order)
    {
        await orders.AddAsync(order);
        await email.SendAsync(order.CustomerEmail, "Order received");
        log.LogInformation("Order {Id} placed", order.Id);
    }
}
```

| Lifetime | One instance per | Typical use |
| --- | --- | --- |
| Singleton | Application | Caches, configuration, clocks |
| Scoped | Request or scope | Database contexts, unit-of-work |
| Transient | Every request for the service | Lightweight, stateless services |

Never inject a scoped service into a singleton: the singleton would keep it alive far longer than intended.

### 19.5 Unit testing

Unit tests check small pieces of code automatically. xUnit is the most common .NET test framework. `[Fact]` marks a test with no parameters; `[Theory]` with `[InlineData]` runs the same test with several inputs. Name tests to describe the method, scenario and expected result.

```csharp
using Xunit;

public class CalculatorTests
{
    [Fact]
    public void Add_TwoPositiveNumbers_ReturnsSum()
    {
        var calc = new Calculator();
        int result = calc.Add(2, 3);
        Assert.Equal(5, result);
    }

    [Theory]
    [InlineData(0, 0, 0)]
    [InlineData(-1, 1, 0)]
    [InlineData(10, 5, 15)]
    public void Add_VariousInputs_ReturnsSum(int a, int b, int expected)
        => Assert.Equal(expected, new Calculator().Add(a, b));

    [Fact]
    public void Divide_ByZero_Throws()
        => Assert.Throws<DivideByZeroException>(() => new Calculator().Divide(1, 0));
}
```

Common assertions include `Assert.Equal`, `Assert.True`, `Assert.Null`, `Assert.Contains`, `Assert.Empty`, `Assert.Throws<T>` and `Assert.ThrowsAsync<T>`. Libraries such as Moq and NSubstitute create fake implementations of interfaces so a class can be tested in isolation.

### 19.6 Naming conventions

Consistent naming makes code easier to read. These are the standard .NET conventions.

| Element | Convention | Example |
| --- | --- | --- |
| Namespaces, classes, structs, records, enums | PascalCase | `OrderService` |
| Interfaces | `I` + PascalCase | `IRepository` |
| Methods, properties, events, constants | PascalCase | `CalculateTotal`, `MaxRetries` |
| Local variables and parameters | camelCase | `orderCount` |
| Private fields | `_camelCase` | `_logger` |
| Generic type parameters | `T` or `T` + PascalCase | `T`, `TKey` |
| Async methods | Suffix `Async` | `LoadOrdersAsync` |
| Boolean members | Prefix `Is`, `Has` or `Can` | `IsActive`, `HasItems` |

### 19.7 Good-practice checklist

- Enable nullable reference types and treat their warnings seriously.
- Keep methods short and focused on one task.
- Prefer immutable data: records, `init` properties and `readonly` fields.
- Validate arguments at the start of public methods.
- Dispose resources with `using`, and use async all the way through I/O code.
- Return empty collections instead of `null`.
- Expose `IReadOnlyList<T>` or `IEnumerable<T>` from public APIs rather than mutable lists.
- Compare strings with an explicit `StringComparison`.
- Use `decimal` for money and UTC or `DateTimeOffset` for timestamps.
- Write tests for logic that matters, and run them before every commit.

### 19.8 C# version history

Knowing when a feature arrived helps when reading older code or targeting older frameworks.

| Version | Year | Key features |
| --- | --- | --- |
| C# 7 | 2017 | Tuples, pattern matching, local functions, `out var` |
| C# 8 | 2019 | Nullable reference types, switch expressions, async streams, ranges |
| C# 9 | 2020 | Records, top-level statements, `init`, relational patterns |
| C# 10 | 2021 | Global usings, file-scoped namespaces, record structs |
| C# 11 | 2022 | Raw string literals, list patterns, `required`, generic math |
| C# 12 | 2023 | Primary constructors, collection expressions, type aliases |
| C# 13 | 2024 | `params` collections, the `Lock` type |
| C# 14 | 2025 | `field` keyword, extension members, null-conditional assignment |

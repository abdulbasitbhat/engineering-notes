## Type System
C# is strictly typed. Types are determined at compile time. 

```csharp
//Explicit
int count = 10;
double temperature = 33.6;

//Compiler-infered (determined at compile time and unchangable like Explicit ones)
var name = "C#";
var items = new List<String> {"one","two","three"};

//Types used in method parameters and types
static string GetGreeting(string name, int visitCount){}
```
Conversions (???)  
1. Implicit Conversions (Dont loose data)
2. Explicit Conversions (Requires to indicate conversion)

## Built-in types
```charp
//Classes
//Structs
//Records
//Interfaces
//Enumerations
//Tuples
//Generics
```

## Value Types and Reference Types

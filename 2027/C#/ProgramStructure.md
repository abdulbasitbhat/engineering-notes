## Application Style
1. File Based
  Single .cs File
  dotnet run file-name.cs
  or
  dotnet file-name.cs
2. Project Based
  Multiple .cs Files using a .csproj project file
  Uses dotnet CLI commands
  dotnet new
  dotnet build
  dotnet run

## Top-Level Statements  
A new way to define Main (entry point of project)
Old way
```csharp
//Program.cs
namespace MyNamespace;

class Program
{
  static void Main(string[] args){
    Console.WriteLine("");
  }
}
```
New way
```csharp
Console.WriteLine("");
```
A project can only have one entry point file


## Using directives and Namespace
```csharp
using System;
namespace MyApp.Services;

class Greeter
{
  static void Greet(string name){
    Console.WriteLine($"Hello {name}");
  }
}
```
using System allows us to use Console by its simple name. In the System namesapce, console is defined. System.Console.WriteLine() gets shortened to Console.WriteLine. 
Here Greeter is defined in MyApp.Services.Greeter. It can be used in any file by using directive. using MyApp.Services.Greeter;

## Namespace: 
A named group of related types like  
- classes
- structs
- interfaces

It helps to organize related code and distinguish types with same name. Eg. 
Timer is an internal library, if we create our own we can use a namespace to our custom Timer.
If a type is not having namespace, it becomes part of a global namespace. It prevents collisions and makes related types easier to find.  
# Best Practices
1. Match namespaces to folder structure (reqd in Java, optional in C#)
MyApp.Services.Payments    
Services/Payments
2. Organize namespace by feature/responsibility, not type kind.
Place interface, its implementations, and supporting types togerther with same namesapce.

## Program Organization
# Some terms  
1. ***Solution***: A container of related projects 
eg MyApp.slnx  
2. ***Project***: Project defines what gets compiled together. Its a build unit that produces one assembly (either .dll (class library) or .exe (executable)). Single project work for small applications and must not be split prematurely. Primary reason of split of a project to multiple is reusability into more than one app.  
Reasons to split Project to multiple projects:  
>- Share code across applications: We can make a dll (class library) and import it and use it into other applications  
>- Separate Concerns: Data access, business login, presentation layers of a feature isolated.  
>- Control Dependency: Allow a project to only use types form projects it references.  

3. ***Assemblies***: Unit of deployment and versioning. Compiled .dll or .exe
4. ***Type***: A class, struct, interface, enum, or delegate.

Access Modifiers
1. public: accessible from any assembly that references this assembly
2. internal: accessible only withing the same assembly (default top level types)
3. private, protected, private protected, private internal: accessible based on containing type, the assembly or derived types.





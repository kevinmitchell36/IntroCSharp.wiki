# Introduction to C#

C# is considered an interpreted language like Ruby, Python, JavaScript, etc. This means that C# code must be complied into an intermediate language and requires a runtime to execute. C# uses CLR (Common Language Runtime) which come with the .NET framework. 

## Some nuts and bolts. 

Most C# files require the use of System namespace. [Microsoft docs](https://docs.microsoft.com/en-us/dotnet/api/system?view=net-5.0) defines System saying it 'contains fundamental classes and base classes that define commonly-used value and reference data types, events and event handlers, interfaces, attributes, and processing exceptions.'

If I wanted to print something to the console, I need write `System.Console.WriteLine("");`. This will also work is I write `using System;` outside of the project namespace. The `using` directive tells the compiler which namespace (`System`) has the class (`Console`) that is being called.

## Structure 
Much of C# is written using code block designated by braces {} surrounding the code to be executed. Code is written inside a method which will be inside of a class. Parentheses are used to list parameters that are used when calling a method. A namespace is used to group related classes together. 

## The Main method
The importance of the Main method is to serve as the entry point to our console program.
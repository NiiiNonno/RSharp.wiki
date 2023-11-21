It's time to write your first R# program. It's traditional when learning a new language to write a little program that prints the text `Hello, world!` to the screen, so we'll do the same here!

## Creating a Project
You can make an R# project initially using the exact same steps as C#.
So please take a look at this site.

Next, please open the project file and add `PreBuild` item as below:
```
rsharp compile -h
```

## Writing and Running a R# Program.
Next, make a new source file and call it *Program.rs*. R# supports the top-level statements. R# files always end with the *.rs* or *.rsharp* extension.

Now open the *Program.rs* file you just created and enter the code in Listing 1-1.

Filename: Program.rs
```CSharp
using System;
Console.WriteLine("");
```

Oops! Don't create files with the same name. It sometimes confuses the compiler. If you already have `Program.cs`, you must rename or delete it.
Let's jump into R# by working through a hands-on project together! This chapter have you recognize R# is very similar to C#.

We'll implement a classic beginner programming problem: a guessing game. Here's how it works: the program will generate a random integer between 1 and 100. It will then prompt the player to enter a guess. After a guess is entered, the program will indicate whether the guess is too low or too high. If the guess is correct, the game will print a congratulatory message and exit.

## Setting Up a New Project

## Processing a Guess

Enter the code in Listing 2-1 into *Program.rs*.

Filename: Program.rs
```CSharp
using System;

var rand = new Random();
var number = rand.Next(0, 100);

Console.WriteLine("Guess the number!");

while (true)
{
    var guess = Int32.Parse(Console.ReadLine());
    
    switch (number - guess)
    {
    case < 0:
        Console.WriteLine("It is greater than exact number.");
        break;
    case > 0:
        Console.WriteLine("It is less than exact number.");
        break; 
    case 0:
        Console.WriteLine("Congratulations!");
        break;
    } 
}
```

OK. Where is different with C#?

Actually, it's compiled to C# file with exactly same contents because it haven't any **R# keywords**.
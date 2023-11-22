As opposite to Rust, variables are mutable by default. However you can make your variables immutable. Let's explore how and why R# support immutability and why you should use the function.

When a variable is immutable, once a value is bound to a name, you can't change that value. All you should do when you want make immutable variable is add `readonly` keyword before variable sentence.

Filename: Program.rs
```CSharp
readonly var x = 5;
Console.WriteLine($"The value of x is {x}");
x = 6;
Console.WriteLine($"The value of x is {x}");
```

In addition, R# don't support shadowing.
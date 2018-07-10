## Declaring a Variable
```
a = 1
name = "Hello world"
vector = [1 2 3 "a" "b", "c"] // separators are optional
dictionary = [ 
    1 => "a"
    "b" => 2 ,  // separators are optional
    3 => "c"
]
```

## Simple Expressions

```
1 + 1     // evaluates to 2
a = 1 + b // assignment from expression
{1+1}     // evaluates to 2
a = {1+b} // same as "a = 1+b"
a = {
    printl("hello")   // evaluates everything, and the final value...
    1+b               // ... is the result of the last evaluation.
}
```

## Scoping

```
a = 1
b = 2
{   // creates a scope
    a = 100         // accesses outer a
    my b = 101      // local view of b
    c = 4           // creates c
    my d = 5        // creates d locally
    print(a, b, c, d)  All variables are defined
}

// Outside the scope, a was overwritten and c is created anew.
print(a, b, c)  // a=100, b=2, c=4, d is undefined.
```


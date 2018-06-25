The base construct in Falcon2 is the *expression*, and the base mechanism is the *evaluation*.
Expressions are grouped in *sequences*, which are evaluated one after another.

All the other elements of the language (prototyping, aspect programming and C-rel) are expressed in terms of *expressions* and their *evaluation*, although there are specific supports for those concepts in the form of particular expressions or *attributes* of expressions.

As expressions are *first class entities*, which means, they are both the *mean* through which the language operates and the *entities* on which it operates on, the base of the language is typically functional, although a more "natural" infix grammar (also called *sugar grammar*) is provided, in order to make programs more readable. 

> At source level, the compiled expression retains whether it was expressed through sugar grammar or in its native, functional form, on order to be (possibly) represented the same way it was intended by its writer.

## Atomic expressions and evaluation

*Evaluating* an expressions means to decide what value is associated to it. Some expressions are simply values; for example:

```
nil
{}
true
123
12.5e4
"Hello world"
```

are *atomic values*; their value is exactly what they represent in symbolic terms, or in other words, they *evaluate to themselves*.

Other expressions, as:

```
1+1
a = b + 1
print("Hello world")
```

are evaluated into a different value. 

Evaluation *might* also have some *side effect*, as, for example, giving a certain *symbol* a value that can be then used in further evaluations, or writing some text on the output stream.

## Implicit and explicit evaluation

Each expression that reaches the *topmost syntactic level* is *implicit evaluated*. This roughly means that writing a program as:
```
1+1
``` 
means that the expression "1+1" is to be evaluated immediately, as it is declared at the *topmost syntactic level*.

Expressions can be *nested*, so that topmost level expressions embed inner ones. The postfix parenthesis operator "()" is the *explicit evaluation* (or simply *evaluation*) operator.

> Work in progress...


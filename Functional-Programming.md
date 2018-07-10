Falcon2 is based on a purely functional engine, with extensions for OOP/AOP and C-Rel paradigms. As such, every _instruction_ is an _evaluation_. The basic evaluation unit is the _expression_, which can be parametric, if it has
local symbols which are given a value during the evaluation process, or _direct_ if it doesn't.

_Expression sequences_ are themselves expressions, whose evaluation consists in evaluating each expression contained in them. 

Functions are special kind of expressions, which evaluation forms a _function frame_, which can be manipulated (i.e. exited) specifically.

## Basic evaluation

Expressions written directly are immediately evaluated. Parenthesis at the right of an expression express an _explicit evaluation_, and the expressions within the parenthesis are parameters for the evaluation
```
1+1          // Evaluates to 2
a = 10       // Evaluates to "assign 10 to a"
x            // Evaluates the symbol 'x', i.e. take its value
x()          // Evaluates the value in x
x()()        // Evaluates the result of the evaluation of the value of x
x(1,2)       // Evaluates the value of x passing 1 and 2 as parameters.
```

## Indirect expressions
The symbol `{...}` declares a list of expressions to be evaluated in sequence; it's value is the value of the last evaluated expression:

```
val = {
    printl("I will have the value 2")
    1+1
}
printl(val)   // 2
```

> The symbol `{...}` is equivalent to the function `:run(...)`.

The symbol `{() ...}` declares a _simple expression_, which evaluates to the expression contained between the brackets.
```
e = {() printl("Hello world")}   // e is the expression `printl("Hello world")`
e()                              // now "Hello world" gets printed
```
> `{() ...}` expands to `:expr( ...)`.

### Parametric Expressions

```
expr = {(a) a+1}
expr(1)           // evaluates to 2 
```

### Closed Expressions

```
c = 100
d = 0
expr = {(a)[c,d=10] a+c+d}  // closes "c" and creates a local "d"
c = 0
expr(1)         // evaluates to 111
```

## Functions and closures

Functions/closures are similar to parametric/closed expressions, with some differences:
* Can optionally have a name as part of their metadata
* All variable declarations are scoped locally (can't access nor overwrite outer scope variables)
* Different return semantic (see leave/return)
* Unless having an explicit return, evaluates to `nil`. 

```
function NAME {(...)[...]
    a = 1
    b = 2
    expr1()
    expr2()
    return v
}

NAME()
// Here a and b are undefined 
```

## Evaluation eagerness control -- Eta parameters

```
// b is an ETA parameter.
square = {(&a) my v = a(); v * v} 
square(func())      // func() is NOT evalauted, but taken as is. 
// it gets evaluated by "a()" in square(...)
```

## Parameter Declaration

Parameter declaration syntax

```
f = {(eagerParam, &lazyParam, p="DefaultValue", ...) 
    // ellipses "..." declare varadic parameters
    doSomething()
}

f(
    a+1,   // a+1 is evaluated here, and its result is passed to f
    b+2,   // the expression "b+2" is passed as-is, and could be evaluated in other contexts
           // (where b is a different local variable)
    x: 1   // a named pararmeter -- as it's not in the list of formal params, it goes varadic
)
```

## Closure declaration
```
a = 100
f = {()[a, b=10, c] 
    // here a takes the value of 'a' in the parent context
    // b is initialized to 10 no matter its value in the parent context
    // as c is not in the parent context, closing c is an error.
}  
```

## Frame exit: leave and return

The keword leave (with the options ? and *) terminates the current evaluation frame, assigning
a value to it.
```
// :leave(value=nil, more=false, evalOnReturn=false)
// leave -> :leave()
// leave x -> :leave(x)
// leave? x -> :leave(x, true)
// leave& x -> :leave(x, false, true)
// leave?& x -> :leave(x, true, true)


generator = {(v)[idx=0]
   id = idx; idx += 1
   :leave(v[id], idx < v.len)
}
for i in generator([1 2 3])
    printl(i)
```    
valOnReturn takes an expression and evaluates it after return, in the calling context

```
squareA = {() leave& a*a}
a = 10
f()     // This becomes "a*a" in this context
// Return is the same as leave, but it exits the current function frame.
```

```
returner = {(v) :return(v)}
leaver = {(v) :leave(v); "left"}

function f(&expr,r,l) {
    x = 1
    if expr() {
        x = l(0)
    }
    else {
        r(1)
    }
    printl("I didn't return")
}

f(0, returner, leaver)  // nil and prints "I didn't return" 
                        // leaver is executed, but it doesn't return, it just leaves itself
f(0, returner, leaver)  // 1 -- returner is executed
                        // :return() exits the innermost function when invoked.
```

## Frame control flow -- break/continue

```
// break is a frame exit statement. It exits the innermost loop frame.
// continue restarts the innermost loop frame.
for a in [1 2 3 4]
   if a == 2 continue  // skip 2
   elif a == 3 break   // exits at 3
   else print(a)
   
// equivalent to :continue() and :break(exitValue) function

val = :for(v, [1 2 3 4], {:if(v==2, :break(v*2))})
printl(val)   // 4

```

## Message coda

Parametric expressions and functions can have a clause called "message coda", which publishes some
of their locally visible symbols to the caller context (or towards the successor concept, when the
expression is the weight of an arc).

```
function f(a) {
    b = a*2
    return a/2
    => b         // message coda, equivalent to :coda(b)
}

printl(f(10))    // 5
printl(b)        // 20 -- was exported by f()'s coda
```

> Expression sequences can't have a coda.
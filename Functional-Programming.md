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
}

NAME()
// Here a and b are undefined 
v = NAME()   // runtime error, as NAME() didn't return a value 
```

> The `function` syntax construct is equivalent to the `:function()` function. More about parameter declarations in the functional model later.

## Parameter Declaration

Parameter declaration syntax is common for parametric expressions an functions. The specification for parameters is:
```
PARAMS := PARAMLIST ?SEPARATOR ?ELLIPSE;
PARAMLIST := *PARAMDECL;
PARAMDECL := (?LAZYDECL NAME ?DFLT_VAL) | (HIDDENDECL ?LAZYDECL NAME DFLT_VAL);
LAZYDECL := '&';
HIDDENDECL := '*';
DFLT_VAL := '=' VALUE;
NAME := 0-9 a-z A-Z etc...
SEPARATOR = ' ' | ',' | EOL;
```
An _eager parameter_ receives an expression that is evaluated before the final evaluation is performed.
An _lazy parameter_ receives the parameter expression _as is_, without pre-evaluation.
An _hidden parameter_ has no positional value in the parameter list, and must be explicitly named to give it a value. It's mandatory to provide a default value for hidden parameters.
The ellipse indicates that other positional parameters are accepted (and can be accessed through several means).

For example:

```
f = {(eagerParam, &lazyParam, p="DefaultValue", *hidden="DfltHidden" ...) 
    // ... do something ...
}

f(
    a+1,       // a+1 is evaluated here, and its result is passed to f
    b+2,       // "b+2" is passed as-is, and could be evaluated within f
               // (where b is a different local variable)
    hidden: 1  // explicitly set hidden...
    "p val"    // ... but p can still be set positionally as third param
    10, 11, 12 // these are varadic parameters passed in coda.
)
```

## Closure declaration
Square brackets after parameter specification in expression and function declaration generate a closure. 

Empty square brackets `[]` indicate that every non-local symbol is to be considered an external symbol to be closed. It is preferable to specify the closed symbols directly, so that non-declared symbols accessed in the declaration will be considered undefined and generate an error.

It is possible to specify an initial value for the closed symbol; this will create a closure instance specific symbol, value, which will not be closed from the outer context.

Examples:
```
a = 100
c = 101
f1 = {() [] printl(a) }      // Closes 'a', as it's undefined in f1
f2 = {() [] printl(b) }      // Searches 'b' but it will not find it
f2 = {() [a] printl(a) }     // Preferred way to close 'a'
f3 = {() [c=10] printl(c) }  // Will be 10, as 'c' the external c is ignored.
}  
```

## Lazy parameters

Lazy parameters, prefixed with `&`, receive the expressions passed as parameters _as is_, that is, not pre-evaluated. This allows to receive expressions directly and then decide if (and how) to evaluate them at a later time.

The following example evaluates the passed expression once every two calls.
```
// expr is a lazy parameter:
f = {(&expr)[a=0] 
    if a % 2 == 0 
       expr()
    a += 1
}

f(printl("one"))    // "one"
f(printl("two"))    // nothing
f(printl("three"))  // "three"
f(printl("four"))   // nothing
```

> Notice that this would be equivalent to having an eager parameter which receives a indirect expression, but declaring
the laziness of the parameter evaluation in the expression parameters allows for a simpler and more readable syntax.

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
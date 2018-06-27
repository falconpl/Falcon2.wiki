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

## Parametric Expressions

```
expr = {() 1+1}   // this doesn't get evaluated -- it creates an expression
expr()            // evaluates to 2

expr = {(a) a+1}
expr(1)           // evaluates to 2 
```

## Closed Expressions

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
* Unless having an explicit return, its value is considered nil 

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

## Standard functions and reflection

All the expressions, even the simple ones we have seen, are grammar sugar for the underlying
function. The translation happens before the actual compilation step takes place.
Standard function are in the "common" namespace, which is accessed through ":"

```
a = 1+1     // --> :let(a, :+(1,1))

{
    print("hello")
    print("world")
}                    // --> :run(print("hello"), print("world"))

inc = {(a) 1+a}      // --> :let(inc, :expr(:params(a), 1+a))

function NAME {(p0, p1)[c0=0, c1=0] 
    c1 = c0+c1
    c0 = p0+p1
} 
// --> :let(NAME, :defun(NAME, :params(p0,p1), :close(c0, c1), 
//          :run(:let(c1, :+(c0,c1) ), :let(c0, :+(p0,p1)))
//          ))
```

## Evaluation eagerness control -- Eta parameters

```
// b is an ETA parameter.
square = {(&a) my v = a(); v * v} 
square(func())      // func() is NOT evalauted, but taken as is. 
// it gets evaluated by "a()" in square(...)
```

## Parameter Declaration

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

## Flow control -- if

```
// The functional form...
// :if( check, &exprIfTrue, &exprIfFalse)
// ... is the same as
if check
    exprIfTrue
else 
    exprIfFalse

// Notice the usage of {} (:run) for expression lists:

if check {
    printl("is true")
    a = 0
}
else {
    printl("is false")
    a = 1
}

// which is equivalent to:
:if( check, :run(print("is true"); a=0), :run(print("is false"); a=1))
```

## Flow control -- While

```
// :while(check, &expr)
a = 10
while a > 0 {
    printl(a)
    a -= 1
}
```

## Flow control -- for

```
// :for(&symbol, start, end, step, &body, &first={}, &last={}, &middle={})

for i = 1 to 10 step 1
    printl(i)
```

## Flow control -- for/in

```
// :forin(&symbol, sequence, &body, &first={}, &last={}, &middle={})

for i in generator
    print(i)
    forfirst print("\"")
    formiddle print(", ")
    forlast printl(".")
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

*more to come...*
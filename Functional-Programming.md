The base construct in Falcon2 is the *expression*, and the base mechanism is the *evaluation*.
Expressions are grouped in *sequences*, which are evaluated one after another.

> Expression sequences are themselves a kind of expression.

The result of expression evaluation is a *value*. Values are considered *atomic* and they can be directly expressed. Evaluating a value results (normally) in the value itself. For instance, `1` is a value, and the evaluation of `1` yields exactly `1`.

In Falcon2, every *value* is also a *concept*. Concepts are similar to *objects* or *instances* in OOP programming: they are entities which interacted with in several ways.

## Expressions, Parametric Expressions and Functions

Expressions are conceptually divided into three categories:

* Symbolic expressions: they are comprising only *values* or *symbols* representing values. The language provides some symbols as pre-defined. For example, the function `if` is pre-defined in the language, and an expression comprising it can be considered a purely symbolic expression.
* Parametric expressions: in those, some special symbols (the *parameters*) are defined as part of the *evaluation* process. This includes symbols "closed" prior evaluation, but actualized when the evaluation takes place
* Functions: they are parametric expressions which obey to special rules concerning the definition of symbols and the control of the flow of expression evaluation.

## Base constructs and grammar sugar

Every entity in Falcon2 can be expressed or defined through atomic values, expressions and evaluation. A set of *grammar sugar* constructs is provided to improve the readability of some key expressions. During compilation, the grammar sugar is reduced to its expression/evaluation form (shortly `EEF`), but the information about whether it was originally expressed as an expression or as grammar sugar is retained, for debug/representation purposes.

The language comprises the following constructs.

### Atoms

Atomic values are the following:

* `Nil`: a value representing the absence of any value.
* `true` and `false`: a boolean representation of logic vales.
* numbers: expressed through various convention (typically, the well known integer decimal, octal, hexadecimal, floating point an scientific notations).
* strings: Sequences of characters representing a text.

Although atoms, this entities might be understood differently in different evaluations. For example, an empty string might be understood as a `false` value in a boolean evaluation, or a number might be understood as a UNICODE character in a string evaluation.

Also, although this values are atoms, they are also *concepts* and can receive messages and expose properties.

### Language constructs

Falcon2 exposes a series of functions in the `default namespace` as language/evaluation control flow constructs. The default namespace is accessed through `:` in font of the function.

The following functions/constructs are provided:
* :if(&expr, &ifTrue, &ifFalse={}) 

> Todo.









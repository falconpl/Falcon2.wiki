Falcon2 is based on a programming paradigm called __Concept-Relation Programming__ (C-rel, spelled _krel_): it’s an extension of __Functional Programming__ over __Graph Theory__ with elements of __Aspect Oriented Programming__, and naturally generating _heavily parallel_ programs.

Falcon2 has also elements of procedural/imperative programming, which are merged in the language as grammatic sugar and shortcuts for simple computations.

## C-Rel concepts

A Concept-Relation sub-program is a _Directed Weighed Graph_ of _Concepts_ connected through _Relations_.

_Concepts_ are similar to _nodes_ in traditional graph theory, with the addition of an unspecified set of _value functions_, which associate the _Concept_ to a _Value_. 

_Relations_ are akin to _weighed arcs_ in graph theory, with the relevant difference that weights are not values, but _functions_. Weights operate on set of _Values_ extracted from the nodes with their value functions, and after some computation, they yield other _Values_.

With the generic name of _concept value_ we indicate the set of all the possible _values_ that the application of all the defined _value functions_ to a given concept might yield.

The value of a node is either “given”, when it’s a _source_ for the graph, or _fully determined_ by the value of its ancestors, transferred by the _weights_ of the relations connecting them, through the mediation of a _composition function_, which is concept-specific.

A C-rel sub-program consists in the evaluation of the value of the _sink_ concepts, which are those without descendants, given the value of the _source_ concepts. This operational step is said _Graph Evaluation_, and it’s considered atomic from the outside. The evaluation can be interrupted for inspection and debugging purposes, but it cannot be redirected, modified or purposefully used in other evaluations before completion.

After the computation is complete, the computed concepts can be used as sources in other sub-programs, or queried through imperative stile programming constructs. 

### Value types

C-rel is fundamentally a _typeless_ paradigm when considering the classical definition of _typing_. On the other hand, values in C-rel are strongly associated with the _value function_ that associates _values_ with their _concept_ of origin.

For example, the simple operation `1 + 1` in a C-rel paradigm programming model becomes:

```
[Num1]   [Num2]
    \     /
   w \   / w: { number(Descendant) = number(Ancestor) }
      (+)
     [Sum]
```

where `Num1` and `Num2` are _source_ concepts, `w` is a weight function querying the _“number”_ value of the ancestor concept, and `Sum` is the sink concept that has the `+` mathematical operation as its _composition function_.

> While it is theoretically possible to write a complete program in C-Rel paradigm, and while what happens behind the scene in the virtual machine is very similar to the graph evaluation described here, the language itself is not that draconian, and expressions as `x = y + z` will work as expected.

Under this paradigm, the _typing_ of the values is strictly determined by the _value function_ of the concepts. The values being manipulated in evaluation itself are considered _typeless_, as it is required that a type _adequate for the upcoming evaluation_ is obtained from the node through a value function. The failure of a concept to properly provide a valid value for an evaluation, or _receive_ a value as an intermediate or sink node in the graph, is considered an exception and makes the evaluation invalid.

### Aspect orientation

While it is _theoretically_ possible to perform a C-Rel graph evaluation solely leaning on _Graph Theory_ and _Lambda Calculus_, the way _value functions_ are deeply integral in the theory and the fact that _concept values_ are _typeless_ yet distinguished by the _value function_ that is yielding them calls for the integration of _Aspect Orientation_.

C-rel interprets _value functions_ as _messages_ the concepts receive and reply by providing the associated values. Concepts can be produced as single entities responding to certain messages, or as instances of classes all similarly structured, or as extensions from a base prototype. Any concept, regardless of how it was built, may be given the ability to respond to different messages, or it may drop the ability to respond to some message, or it might _delegate_ (or required to delegate) some message handling to a different concept. 

From the point of view of the “external world”, any entity, including what is normally considered a _basic type_ (as a number or a string) is simply a _concept_, and can only be manipulated through message passing. 

> TODO

### Lambda Calculus and Functional Evaluation

> TODO

### Intrinsic parallelism

> TODO

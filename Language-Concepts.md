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

C-rel is fundamentally a _typeless_ paradigm, when considering the classical definition of _typing_. On the other hand, values in C-rel are inferred through the _value function_ that associates _values_ with their _concept_ of origin.

For example, in C-rel paradigm programming model, the simple operation `1 + 1` becomes:

```
[Num1]   [Num2]
    \     /
   w \   / w: {@number -> @number }
      (+)
    [Result]
```

where `Num1` and `Num2` are _source_ concepts, `w` is a weight function querying the _number_ value function of the ancestor concept and transferring it to the _number_ value function of the target, and `Result` is the sink concept where the final result will be stored, and has that has the `+` mathematical operation as its _coalesce function_.

> Whilst theoretically possible to write a complete program in C-Rel paradigm, and while what happens behind the scene in the virtual machine is very similar to the graph evaluation described here, the language itself is not that draconian, and expressions as `x = y + z`, or common imperative statements as if/else will work as expected.

Under this paradigm, the _typing_ of the values is strictly determined by the _value function_ of the concepts. The values in the evaluation are considered _typeless_, as it is required that a type _adequate for the upcoming evaluation_ is obtained from the node by the _weight function_, through a value function. The failure of a concept to provide a _value function_ as the _weight function_ requires, or receive a value as an intermediate or sink node in the graph, is considered an exception, and makes the evaluation invalid.

### Aspect orientation

It is _theoretically_ possible to perform a C-Rel graph evaluation solely leaning on _Graph Theory_ and _Lambda Calculus_. However, the _value functions_, which are deeply integral to the theory, are somewhat akin to _propertoes_ in OOP. On the other hand, the applicability of properties to OOP entities depends on their _type_, while _concepts_ are _typeless_, and part of the role of the _value function_ is that of discovering what _kind_ of value is associated with a concept in a certain domain.

This element of the C-rel programming is better modelled by the _Aspect Oriented Paradigm_. By “better modelled” we mean that the AOP require less symbolic overhead with respect to any other paradigm (including functional and OOP) to express the concept of _value functions_. 

C-rel interprets _value functions_ as _messages_ received by concepts, which they reply by providing the associated values. Similarly, the assignment of values to non-source concepts happens by sending them a message which request them to properly update their internal state in order to reflect the values produced by the weights.

Since aspect orientation is naturally part of C-rel, Falcon2 offers a complete implementation of the paradigm, to the point that a complete program could be written in AOP and imperative constructs only.

Concepts can be produced as single entities responding to certain messages, or as instances of classes all similarly structured, or as extensions from a base prototype. Any concept, regardless of how it was built, may be given the ability to respond to different messages, or it may drop the ability to respond to some message, or it might _delegate_ (or required to delegate) some message handling to a different concept. 

From the point of view of the “external world”, any entity, including what is normally considered a _basic type_ (as a number or a string) is simply a _concept_, and can only be manipulated through message passing. As the AOP implementation is complete, messages are not limited to cover the role of _value functions_. OOP method-like messages can be used in this context as well.


### Lambda Calculus and Functional Programming Paradigm

Another aspect of C-rel is the presence of _functions_ acting as _weights_ for graph arcs. The CR-Algebra on which C-rel is based leverages on _lambda calculus_ to compute the non-source node values, and this makes functional programming, based on lambda calculus, a natural component of C-rel.

In C-Rel, any non-atomic part of the language is a _function_, or in other words, an expression (possibly parametric) to be evaluated. This includes “seemingly” imperative statements. For example:

```
if a == 1
   print(“A is 1”)
end
```

is sintactically and semantically equivalent to:

```
{if a == 1
   print(“A is 1”)
end}()
```

or again

```
expr = {if a == 1
          print(“A is 1”)
       end}
expr()
```
In other words, every slice of code is actually a sugar syntax for an equivalent function.

## The coalesce functions

A concept receives values from the entering arcs through a _coalesce function_. The coalesce function is just an arbitrary function that is notified about entering arcs having provided new values.
The system invokes a coalesce function for a concept under different conditions, which depends on their declaration:
* Sequential (default): as a new value becomes available, they are immediately invoked to process it.
* Batch-stacked: the function is invoked only when all the arc values become available. If an arc presents a new value before the old one can be processed, the new value is queued, and becomes immediately ready for a subsequent evaluation.
* Batch-overridden: As all the values become available, the coalesce function receives the completed set atomically, but any new value arriving from an arc having being previously ready overrides the previous one.

Also, the update might be received by different threads. The policy regarding parallel updates can be:
* Serial: Each update (sequential or batch) is processed serially by a single agent.
* Parallel: Each update is processed as soon as it is available, and multiple instances of the coalesce function can run in parallel.
* Thread-specific (default): Updates are delivered in the same thread they come from. Multiple instances of the coalesce function can run in parallel, but each instance will receive data from a single thread only.

Finally, coalesce functions can declare how they see values delivered to them:
* Arc-oriented (default): Each arc generates one parameter, which might contain different values.
* Value-oriented: Each arc can generate multiple values, and it's the values generated by the arcs that are seen directly as parameters.

Each concept can have up to two coalesce functions active at each time. One coalesce function deals with "direct arcs", coming from pure upstream concepts. The other (optional) coalesce function deals with recursive arcs, connected to concepts that have the current concepts as their ancestors.

> More to come 
While _concepts_ are the main _data structure_ in Falcon2, Graphs are the main _procedural structure_. 
For _procedural structure_, we mean the way in which the program logic flows. 

Structurally, the graph is a set of _relations_ between concepts. Relations can be seen as functions
getting _values_ from upstream concepts, and presenting transformed _values_ to _downstream concepts_

The procedural flow is automatically parallelized, and each computation is performed when necessary,
in order to transfer the values to all the _sink_ concepts.

After a graph is evaluated, all the sinks (and intermediate nodes) receive the updated values.

## Defining relations

A relation is defined with the _arrow_ construct:
```
Source -> weight -> Sink
```
where `Source` and `Sink` are concepts, and the `weight` is a function (or a parametric expression).
The function parameters are the _values_ pulled from the Source with a _value request message_, while
it's evaluation result goes into the _coalesce_ function of the sink.

For example:
```
A -> {(v1, v2) v1 + v2 } -> B
```
is _somewhat_ equivalent to:
```
B.coalesce(A.v1 + A.v2)
```
> Actually, something more complex goes on in this process, with parallelism, error management, caching 
copying and other automatisms being managed by the virtual machine.

### Relation concepts

The arrow construct generates a _relation concept_ that can be used to manage the relation.
```
R = A -> f -> B
print(R.initial)       # A
print(R.weight)        # f
print(R.terminal)      # B

R.detach()             # The relation is canceled
```

> Once created, the relation is immutable; however, it's possible to alter the graph where the relation
takes place by detaching the relation and creating a new one.

The sink and source concept themselves aren't oblivious about their connections in the graph. The relation concept keeps 
also traks of other relations having their initial and terminal concepts as sources or sinks.

* Relation.sources returns a pair of sets of relations having the initial and terminal nodes as their terminal
* Relation.sinks returns a pair of sets of relations having the initial and terminal nodes as their initial

### Evaluating relations

Generally, relations are evaluated in a graph context (by evaluating the graph in which they are defined). However it is
possible to evaluate the relation only.

```
R = 4-> {(asNumber) asNumber*2} -> Sink
R()
print(Sink)                # 8
```

For all intent and purpose, evaluating a relation corresponds to creating an anonymous graph containing the relation only, and evaluating that graph.

### Terminal-less relations

It is possible to define a relation comprising the initial concept and a weight function only, in order to perform some computation on the values extracted during the computation. For example:

```
R = C -> {(value) print(v1+v2)}
```

Evaluating `R()` won't modify `C`, but will print the sum of the values `v1` and `v2`.

### Relate function

The _arrow construct_ 

`initial -> weight -> terminal`

is grammar sugar for the `:relate(initial, weight, terminal=nil)` function.

## Defining Graphs

Graphs are defined similarly to concepts and functions. The construct `graph name expr` creates a graph where all the
arrow constructs (or `:relate` functions) are seen as component of the graph.

In the following code, the expression in the `graph` construct _generates_ the graph, as well as performing other activities. Then, the graph is evaluated.

_working out the details..._
```
sink = :Number()
graph Inc {
    print("Busy creating the graph here...")
    1 -> {(asInt) asInt + 1} -> sink
}
Inc()
print(sink)        # 6
```

```
Y = :Number()

graph G {
    1 -> {(asInt) asInt+1} -> Y
}

G()
print(Y)        # 2
```

_...more to come..._

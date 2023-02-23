
# Table of Contents

1.  [ModelPositions](#org0736e55)
    1.  [Proposal](#org0996cae)
2.  [Operations](#orgd71807b)
    1.  [Proposal](#org2889a71)
        1.  [Operations](#org31dc1df)
        2.  [Mutators](#org88703c3)



<a id="org0736e55"></a>

# ModelPositions

ModelPositions are our abstraction of a caret position in the dom. As the dom selection is notorious
for its ambiguity, the goal of the ModelPosition is to provide a well-defined way to describe any possible
caret position on the page.

In the current implementation, this mission has failed a bit. Some of the ambiguity of the DomSelection
is still present. This causes the extra abstraction layer to be more confusing than useful.
Currently, positions are defined by a path of child indices from the root, with the last item of the path
being an offset within the node defined by the second-to-last path item. This is practically fully equivalent
to the way the DOM defines a position.

The advantage of this approach is an easy conversion to and from the domselection.
However this is outweighed by the disadvantage of maitaining the ambiguity of the domselection
while also introducing an unnecessary abstraction layer.


<a id="org0996cae"></a>

## Proposal (implemented)

We keep the concept of a path from root, but rather than working with indices, we work with offsets.
The offset of a position in a node is defined as the sum of the offsetSizes of all "things"
before that position.

In this interpretation, the offsetSize of a single character is 1, which means the offsetSize of a TextNode
equals the length of that TextNode. The offsetSize of an Element is always 1.

It may not be immediately obvious, but this approach eliminates the ambiguity that the domselection brings.

examples (the brackets represent what the path to that position would look like):

```html
    <root>[0]abc[3]<span>[3,0]</span>[4]</root>
    <root>[0]abc[3]<span>[3,0]<span>[3,0,0]def[3,0,3]</span>[3,1]</span>[4]</root>
```


<a id="orgd71807b"></a>

# Operations

Currently, Commands are free to change the model how they see fit. Most of these changes are being made
through methods on ModelNode objects. This is a simple approach that works reasonably well, but
introduces some problems:


<a id="org88ef390"></a>

#### Discovery

As the interface to the ModelNodes is still in flux (and will be for a while),
it can be hard to keep track which methods exist and how to use them.


<a id="org2ec17c4"></a>

#### Encapsulation

This is the main issue with this approach. Since commands modify the model directly,
we have no control over which changes are being done when. It has become apparent that
such a control can be very useful. One of the areas it could really help is the behavior
of the selection. Since every command can do whatever it wants with the model, it is also
responsible entirely for what the selection should look like after the command has finished.

While this is certainly a responsibility by design, it introduces a heavy burden on the
implementor of a command, since there is no sensible default behavior. On the contrary, the
default behavior of the selection when modelchanges are being made is usually to break and dissapear.

To provide this default behavior, we have to be aware of exactly which changes a command is making.


<a id="org2889a71"></a>

## Proposal


<a id="org31dc1df"></a>

### Operations

The proposal is to define a small set of well-defined "Operations". These are inspired by the concepts
behind [Operational Transformation](https://en.wikipedia.org/wiki/Operational_transformation). The idea is that they are simple enough to fully understand
and combine, akin to mathematical operators like "sum" and "multiply", but expressive enough to allow
any arbitrary transformation of the model to be expressed as a sequence of these basic operations.

While collaborative editing and as such the meat of Operational Transformation is not (yet) a goal
for the editor, the design brings a lot of benefits for our current problems as well.

Here we could for example define a sensible default behavior for the selection after an operation.
This is feasible because the number of operations is expected to be small (less than 10).
A command would then consist entirely of a combination of these operations, and as such would also
inherit the sensible default behavior of the selection

**NOTE** it is the intention that all Operations will operate on ModelPositions as mentioned above.
This is to facilitate the later implementation of Transformations, as having an array of numbers is
much easier to work with than an array of nodes for the sort of algorithms transformations will require.
(e.g. the concept of "ordering" is much easier to express with numbers)

####  Initial list of operations

Note this is very much open for discussion, this is just a start

-   insertOperation - insert new content into a range

-   deleteOperation - delete content of inside a range (could maybe be implemented with insert and empty content?)

-   moveOperation - move a range to a different range (could be a delete + insert)

-   mergeOperation - merge two ranges (could be a move maybe?)

-   attributeOperation - update the attributes of all nodes in a range

-   splitOperation - split a node at an offset


<a id="org88703c3"></a>

### Mutators

While having a limited set of operations is handy, it is not very ergonomic for command implementors.
This is where Mutators will come in. They will provide a set of methods similar to the ones that currently
exist on ModelNode instances, however they will be implemented solely using Operations. A Command
will then receive an instance of a Mutator and use its methods to implement the desired behavior.

This also increases encapsulation by taking away access to the raw model
and ensures operations are used properly.

To ensure consistent selection behavior, it will probably be necessary to use the same approach
for commands that want to modify the selection (aka that want to deviate from the default behavior)
by implementing a SelectionMutator.


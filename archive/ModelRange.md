A ModelRange is a container holding two ModelPositions and is the main unit of operations. 

# Interface

**Under construction**

### `hasCommonAncestor(predicate: (elem: ModelElement) => true)`

true if start and end have a common ancestor that satisfies the predicate


### `contains(predicate: (node: ModelNode) => true)`

true if any node between start and end satisfies the predicate.

this uses the `visitParentUpwards` strategy of [ModelTreeWalker][treewalker]

This means that when reading the xml representation top to bottom left to right, visit and check a node when you encounter _either_ its start or end tag.


## Ideas for future extensions

### `touches(predicate: (node: ModelNode) => true)`

true when `contains` returns true for predicate. Additionally, also returns true when range.start.nodeBefore or range.end.nodeAfter satisfies the predicate.

### `wraps(predicate: (node: ModelNode) => true)`

true if any node fully contained by this range satisfies the predicate.

When reading the xml representation: only visit a node when you have encountered both its start _and_ end tag

[treewalker]: https://github.com/lblod/ember-rdfa-editor/wiki/TreeWalker
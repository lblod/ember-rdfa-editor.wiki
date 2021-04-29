The insert operation deals with inserting a list of nodes into a certain range. Any existing nodes in the target range will be overwritten.

# Interface
```ts
export default class InsertOperation extends Operation {

  constructor(range: ModelRange, ...nodes: ModelNode[]) {
    //...
  }
//...
}
```
The insert operation is defined over a target range and a list of nodes to insert. **This list may be empty** (see below). Any content in the target range will get overwritten. 

# Collapsed Range

Inserting nodes into a collapsed range is fairly intuitive to understand. The algorithm goes as follows:

- Split the textnode at range.start if necessary
- insert the nodes one by one, left to right at that position. 
- return a collapsed range set after the last inserted node

Some invariants this implies:
- the first node of the nodeList will have previousSibling set to the node before the start position (or null if there is none)
- the last node of the nodeList will have nextSibling set to the node after the start position (remember, we split first so this may be part of the textnode that was there before)

### empty nodeList

If the range is collapsed and the nodeList is empty, the split still happens, but no nodes are inserted. The resulting range is the same as the target range.

# Uncollapsed Range

With uncollapsed ranges, there are multiple ways to logically define an overwriting insert operation. We do it as follows:

- delete the nodes in the range (see below)
- insert the nodes in the nodeList into the parentElement of the startPosition, at the parentOffset of that position
- return a range encompassing the newly inserted nodes

### empty nodeList

With an empty nodeList, the nodes in the range are deleted, and none are inserted. The resulting range is collapsed at range.start.

# Deleting nodes

Because the InsertOperation both overwrites and supports "inserting" an empty list, we can see that it doubles as a DeleteOperation. Once again, deleting nodes in a range can have multiple definitions. Here is how we do it:

- split the textNodes at start and end if necessary
- get the minimumConfinedRanges set of the range
- for every confined range in the set, use the [treewalker][treewalker] to walk from start to end **without descending**
- for every node that we encountered, remove it from the tree


_reminder_: a confined range is a range for which the start and end position have the same parent

[treewalker]: https://github.com/lblod/ember-rdfa-editor/wiki/TreeWalker
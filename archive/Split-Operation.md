The split operation deals with splitting nodes into two new nodes at a certain position.
Both nodes will have identical types and attributes.

# Interface
```ts
export default class SplitOperation extends Operation {

  constructor(range: ModelRange, splitParent = true) {
    //...
  }
//...
}
```
Like all operations, the split operation is defined over a ModelRange. In addition to the range, the split operation
also takes a splitParent boolean, which is true by default. If splitParent is false, only textNodes at the edges of the range will be split. If it is true, textnodes will be split, and also the parentelement of the start and endpositions. In the rest of this document, unless otherwise stated, we assume splitParent to be true, since the other case is often trivial.

# Splitting
While the operation is defined on a range, it makes more sense to describe the splitting algorithm with a single position.

We define a single splitting operation on a position as follows:
- if position is inside of a textnode, split it at that position. This will result in two textnodes either side of the position. The resulting position will be unchanged.
e.g.:
```
<text>ab|cd</text>
will become
<text>ab</text>|<text>cd</text>
```

* then, if parentElement is true, split the parent of position. This goes as follows:
   * create a shallow copy of the parent (a new node with identical type and attributes, but without any children)
   * add all children of the parent _after_ the position to the copy
   * add the copy to the parent of the parent, at index parent.index + 1 (so the copy ends up being the nextSibling of the parent), e.g:
```
<div><text>ab|cd</text></div>
will become
<div><text>ab</text></div>|<div><text>cd></text></div>
```

* the resulting positon is right between the parent and the copy

# Ranges

With the above algorithm in mind, we can now define how ranges are handled.

#### Collapsed range:

* perform the split on range.start.
* The resulting range is a collapsed range on the resulting position

#### Uncollapsed range:

* perform the split on range.end
* perform the split on range.start
* the resulting range contains all content that was originally selected. This is not simply the same as a range made up of the two resulting positions,
since the position from the first split will be invalid after the second split. 
# ModelTreeWalker

The treewalker is our main method of traversing the model tree. It's algorithms are modified versions of the ones specified in the [DOM specification][domspec]. The core idea behind the traversal method is that it traverses in _document order_. 

# Core walking algorithm

This can best be described as follows:
- Print out the xml representation of the model. 
- Now pick two positions anywhere in the tree. 
- Start reading on the "first" position, reading left to right top to bottom as if it were a book. 

Every text node and **opening** tag encountered will be visited, in the order you are reading them.

If either of the positions are inside of a textnode, that node is included.

Note here that you do not "visit" a node when you encounter its **closing** tag. This can mean that you visit a node's children without visiting the node itself. If this is not what you want, you can enable the `visitParentUpwards` toggle. This now means that you visit the node whenever you encounter a closing tag as well. Note that this means that a lot of nodes may be visited twice!

# Filtering

The treewalker can also accept a filter. Once again this is inspired by the DOM specification. A filter is a function that accepts a node as it's only parameter, and returns a `FilterResult` enum value.
The following values are available:
- `FilterResult.FILTER_ACCEPT`: This node will be visited as normal.
- `FilterResult.FILTER_SKIP`: This node will not be visited, but otherwise traversal will continue as normal (keep reading as specified above, just ignore this node)
- `FilterResult.FILTER_REJECT`: This node will not be visited, and neither will its children (skip reading until this node's closing tag, and then resume reading from there)

Note that these filterresults carry the same definitions as the constants of the same names in the dom spec.

# Configuration

```ts
export default class ModelTreeWalker<T extends ModelNode = ModelNode> implements Iterable<T> {
  constructor(config: ModelTreeWalkerConfig) { //... }
}

export interface ModelTreeWalkerConfig {
  filter?: ModelNodeFilter;
  range: ModelRange;
  descend?: boolean;
  visitParentUpwards?: boolean;
}
```

### Type parameter (optional)

Being a generic class, the treewalker can accept a single type parameter which specifies the types of nodes returned. This defaults to `ModelNode`, which is the common supertype of all nodes in the model. You can specify a subtype of `ModelNode` here if you are certain that only nodes of that type will be visited. This allows you to inform typescript of what your filter is doing, and avoiding annoying casts later on. However, keep in mind that this is still a cast, and as such typescript provides no guarantees of its correctness.

### Range (required)

The operating range of the walker. As specified, if the range stars or ends "inside" of a textnode, that node will also be visited.
To visit all nodes in the tree, provide a range from before the first child of the root until after the last, like so:
```ts
const range = ModelRange.fromPaths(root, [0], [root.getMaxOffset()]);

//equivalent

const range = ModelRange.fromInElement(root, 0, root, getMaxOffset());

//equivalent

const start = ModelPosition.fromBeforeNode(root.firstChild);
const end = ModelPosition.fromAfterNode(root.lastChild);
const range = new ModelRange(start, end);
```

### Filter (optional)

The filter function by which visited nodes are tested. See above for more details. When no filter is provided, all nodes are visited.

### Descend (optional, defaults to true)

If false, do not visit child nodes. In the reading analogy: 
- start reading from the start of the range
- when you encounter an opening tag, visit it
- skip to the closing tag of that node, and continue reading
- if you have skipped over the end position in doing so, stop reading.

### visitParentUpwards (optional, defaults to false)

When true, also visit nodes when you encounter their end tag (as explained above)

# Interface

The most common usage of the walker is through its iterable interface. This means you can loop over the nodes with a `for...of` loop, 
or you can convert it to an array with the spread operator (keep in mind this takes linear time, if you just want to loop over the nodes, use the iterator interface directly):
```ts
const nodes = [...walker]
//equivalent
const nodes = Array.from(walker)
```

However, the treewalker also implements the other methods as provided by the domspec which allow you to manually control which nodes the walker visits through a set of next/previous/firstChild/lastChild/parent controls.

#### Warning

With exception to the nextNode method, which is the one that the Iterator uses to advance itself, these methods are fully compliant to the domspec and as such do not yet take into consideration the available configuration options other than the filter.


[domspec]: https://dom.spec.whatwg.org/#interface-treewalker

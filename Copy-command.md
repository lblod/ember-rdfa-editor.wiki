# Copy command

## Differences from cut
Very similar to the cut command, except for the following details:

1. Use `splitRangeUntilElements` mutator method for splitting without  writing back the result to the actual DOM:
    - Use a boolean `writeBack` in the method `change` of the `Model` class that is false when you don't want the result of the mutator written back to the actual DOM and true (default value) otherwise.
    - ...
    
    Restore VDOM state to old VDOM state that was active right before the call of the `change ` method:
    - Manually trigger new read.
    - (prefered) Keep two seperate VDOMs in memory. One with the changes applied to it and one without the changes applied to it. Provide a method `restoreModel` e.g. that can easily restore the old vdom without the changes. Trade-off between efficiency and memory. 
    
2. Don't delete the selected nodes in the range we get back from the `splitRangeUntilElements` function.

## Implementation
Perhaps create a super class for the `DeleteSelectionCommand` that takes an extra boolean to its `execute` method, e.g. `doDelete`. If that boolean is true, the split is performed on the actual DOM and the nodes inside the selection are also deleted from the actual DOM. If it false on the other hand, the split is only performed on the VDOM, but not written back to the actual DOM. Also the nodes inside the selection are not deleted. In both case, the selected nodes are returned.

Then we can create two sub classes of this super class.
- `ReadSelectionCommand`: which calls `super.execute` in its execute with the boolean on false
- `DeleteSelectionCommand`: which calls `super.execute` in its execute with the boolean on true
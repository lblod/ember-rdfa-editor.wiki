# Implicit Assumptions

This document is meant as _quick and dirty_ repository for assumptions that we make about the state of the
internal model.

It is meant as a precursor to a more robust specification of constraints we place on the shape and structure of our internal
model. 

Throughout this document, the HTML specification is taken as a starting point, but this document is not limited to deviations from
the spec. It can, for example, be useful to mention constraints that are also defined in the html spec, but which most browsers do not enforce.

It is very much a draft document, and anyone should feel comfortable editing it without worrying too much about consistency. 
Basically, whenever you find yourself in a situation where you think "hmm this works, but will probably break if we ever
end up in a weird state which I'm actually not sure we should support in the first place", this is the document you should put those
thoughts.


**An assumption being listed here does not mean that it is enforced, merely that any state that breaks them is not officially supported (but may still work anyway)**


#### Notation convention

use `<tag>` for an html element, and `[tag]` for a ModelElement

### 1. The order of the nesting of text-styling elements does not matter, and consistency is not guaranteed

example: `<strong><em>hello</em></strong>` could be rendered after conversion to the model as `<em><strong>hello</strong></em>`

The assumption here is that the user does not care if the order gets rearranged


### 2. the parent of a `[li]` is always an `[ul]` or `[ol]`

### 3. `[ul]`'s and `[ol]`'s can not have non-`[li]` children

### 4. the sibling of a `[li]` is always a `[li]`, if it exists.

this follows from assumption 2 and 3

### 5. Setting or removing a textproperty does not change the textual content

This includes invisible spaces.





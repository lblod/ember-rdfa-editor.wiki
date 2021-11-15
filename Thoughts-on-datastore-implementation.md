- [Introduction](#orgf86f9c5)
- [Basic insights](#org79967b8)
  - [Subjects are important](#org71b389b)
    - [What am I editing?](#org461ce3f)
- [Common usecases](#org6711b29)
  - [What &ldquo;context&rdquo; am I currently in?](#org2f439f1)
    - [Answerable questions (non-exhaustive)](#org4952765)
    - [Problems](#org12ab9eb)
  - [Find me locations in the document based on my rdf query](#org1223eff)
    - [All information about a resource](#orgf696bbf)
    - [All information about resources with certain properties](#org1dc80e4)




<a id="orgf86f9c5"></a>

# Introduction

The purpose of this document is to explore the implementation and associated challenges of an in-browser triplestore-like interface specifically made for
live editing RDFa-annotated HTML pages.
All html-examples were made using [The rdfa play tool](https:rdfa.info/play/). It is recommended to use this tool to visualize the rdfa-knowledge in the examples.
Additionally, we will often ignore generated triples related to &ldquo;metadata&rdquo; such as vocabularies and others.


<a id="org79967b8"></a>

# Basic insights


<a id="org71b389b"></a>

## Subjects are important

The design of RDFa is centered around telling the world &ldquo;what&rdquo; the content of a webpage <span class="underline">is</span>. In this usecase,
the subject of a triple is often unimportant. An example:

```html
<div vocab="http://xmlns.com/foaf/0.1/" typeof="Person">
   <p>
    <span property="name">Alice Birpemswick</span>,
    Email: <a property="mbox" href="mailto:alice@example.com">alice@example.com</a>,
    Phone: <a property="phone" href="tel:+1-617-555-7332">+1 617.555.7332</a>
  </p>
</div>
```

In this example, the following triples are generated:

```ttl
_:1
   rdf:type foaf:Person;
   foaf:name "Alice Birpemswick";
   foaf:mbox <mailto:alice@example.com>;
   foaf:phone <tel:+1-617-555-7332> .
```

This `_:1` is how the playground generates [BlankNodes](https://en.wikipedia.org/wiki/Blank_node), aka a sort of &ldquo;placeholder&rdquo; node to complete triples. It is fine to use these blanknodes, since we
don&rsquo;t actually care about the absolute URI of the resource that is being described here. All that matters is that this piece of the content describes
the properties of a &ldquo;thing&rdquo; with type Person, name Alice Birpemswick, etc, etc.

As a human, we would say that this piece of content is &ldquo;about&rdquo; Alice. In RDF, we say that this piece of content describes an unnamed resource, which has a foaf:name Alice.


<a id="org461ce3f"></a>

### What am I editing?

In many of the questions we would like to be able to answer in the editor, the link between a triple and a ModelNode is something that is vitally important.
But how do we make this link? After all, a triple is usually constructed from the information in multiple nodes. There is no one-to-one triple-to-node mapping.
However, there <span class="underline">is</span> a useful mapping from nodes to <span class="underline">subjects</span>, and it is this: **Every node is can be mapped to a single subject**. As mentioned above, this subject will often be
a BlankNode, blanknodes are uniquely distinguishable within a single document, so that shouldn&rsquo;t be too much of a problem.

e.g (we use explicit resources for clarity):

```html
<div vocab="http://xmlns.com/foaf/0.1/" typeof="Person" resource="#alice"> <!-- about:alice -->
   <p> <!-- about:alice -->
    <span property="name">Alice Birpemswick</span>,<!-- about:alice -->
    Email: <a property="mbox" href="mailto:alice@example.com">alice@example.com</a>,<!-- about:alice -->
    Phone: <a property="phone" href="tel:+1-617-555-7332">+1 617.555.7332</a><!-- about:alice -->
     <span resource="#bob"> <!-- about:bob -->
       <span property="bobprop">test</span> <!-- about:bob -->
     </span>
  </p>
</div>
<div vocab="http://xmlns.com/foaf/0.1/" typeof="Person" resource="#bob"> <!-- about:bob -->
   <p> <!-- about:bob -->
    <span property="name">Bob Birpemswick</span>, <!-- about:bob -->
    Email: <a property="mbox" href="mailto:alice@example.com">bob@example.com</a>, <!-- about:bob -->
    Phone: <a property="phone" href="tel:+1-617-555-7332">+1 617.555.7333</a> <!-- about:bob -->
  </p>
    <span resource="#alice"> <!-- about:alice-->
        <span property="aliceprop">test</span> <!-- about:alice-->
    </span>
</div>
```

Every node is annoteded in comments to which subject it corresponds. Even non-rdfa-annotated nodes can be linked to a single subject,
by simply using the subject of their closest rdfa-annotated ancestor. The example also demonstrates that
information about a subject is not confined to a single subtree. We can easily define information
about Bob <span class="underline">inside</span> a subtree that is otherwise about Alice.


<a id="org6711b29"></a>

# Common usecases


<a id="org2f439f1"></a>

## What &ldquo;context&rdquo; am I currently in?

When editing, this question naturally comes up. Say we are editing a person&rsquo;s name. Maybe we&rsquo;d like to show some kind of address-book like
name-completion popup. Of course, we <span class="underline">dont</span> want to show this when we are <span class="underline">not</span> editing a name.
But RDFa doesn&rsquo;t come readily shipped with the notion of &ldquo;context&rdquo;. So how can we translate this intuitive concept into
RDFa?

We start with our selection. There are various well-defined ways to interpret the idea of &ldquo;modelnodes which are relevant to this selection&rdquo;.
A selection could be &ldquo;inside&rdquo; a node, or &ldquo;touching&rdquo; it. The definition of these strategies is outside of the scope of this document.
Given that we have the set of &ldquo;interesting nodes&rdquo;, how do we determine which triples are relevant to these nodes?

As described above, the obvious mapping from node to triple happens via the subject. For every node, we can easily determine the
subject, and for each subject, given a triplestore that contains the triples for the entire document, we can determine all triples
where the subject in question is the subject of the triple.

This gives us a solid definition of the &ldquo;knowledge of a node&rdquo;: it is simply the set of triples where this node&rsquo;s subject is the subject of the triple.
By extention, this gives us the &ldquo;knowledge of a range&rdquo;, given a strategy to find &ldquo;interesting nodes&rdquo; for a range, as described above.


<a id="org4952765"></a>

### Answerable questions (non-exhaustive)

-   What is the type of the resource I&rsquo;m currently editing?
-   Does the resource I&rsquo;m currently editing have a certain propery? And what is its value?
-   How many resources are in this range? What are their types?


<a id="org12ab9eb"></a>

### Problems

This is all well and good, but there is a serious problem with the above definition. Consider the following example:

```html

<div vocab="http://xmlns.com/foaf/0.1/" typeof="Person" resource="#bob">
   <p>
    <span property="name">Bob Birpemswick</span>,
    Email: <a property="mbox" href="mailto:alice@example.com">bob@example.com</a>,
    Phone: <a property="phone" href="tel:+1-617-555-7332">+1 617.555.7333</a>
   </p>
  <div property="foaf:knows" resource="#alice" typeof="Person">
   <p>
    <span property="name">Alice Birpemswick</span>,
    Email: <a property="mbox" href="mailto:alice@example.com">alice@example.com</a>,
    Phone: <a property="phone" href="tel:+1-617-555-7332">+1 617.555.7332</a>
   </p>
  </div>
</div>
```

Here, we have linked Alice and Bob with the `foaf:knows` predicate. In this case, this relationship is constructed by nesting the DOM elements, but that&rsquo;s not necessary.
So when we put our cursor in alice&rsquo;s email address and start typing, lets answer the question again: what are we editing?

According to the above definition, we are editing the resource with name Alice. However we could ask ourselves, are we also editing the resource with name Bob?
In a pure RDF world, answering this question is simple: no. No triples with subject &ldquo;#alice&rdquo; were affected.

In an editing world however, things are not so clear. Imagine &ldquo;#bob&rdquo; is not a person, but an Agenda. And &ldquo;#alice&rdquo; is an agenda-item. If we are interested in whether or not
we are editing &ldquo;an agenda&rdquo;, intuition tells us that yes, when editing the agenda-item, we are also editing the agenda.
What would this mean in RDFa?

<span class="underline">Given the subject of the current node, consider also all the resources for which this subject is an object in a triple where the resource is subject.</span>

Of course, this is not limited to 2 levels of nesting, and the relationships can even be cyclic. What the above example also demonstrates, is that whether the &ldquo;parent subjects&rdquo;
are relevant or not can be open for interpretation. Maybe when working with people that know eachother, only the &ldquo;direct&rdquo; subject of the node is relevant, but when working
with agendas, the &ldquo;parent subject&rdquo; also becomes important.


<a id="org1223eff"></a>

## Find me locations in the document based on my rdf query

Along with knowing the rdf information related to our current editing context, we would also like to be able
to perform the inverse lookup. We can imagine different types of queries that could arise:


<a id="orgf696bbf"></a>

### All information about a resource

This is the simplest query we could make. We are interested in all places where something is said about
a certain resource. This is purely the inverse mapping from the one described above. Instead of going from node->subject,
we go from subject->nodes. Note that we expect multiple nodes returned here. (sidenote: When converting to ranges, we would likely expect
overlapping ranges to be merged into one.)


<a id="org1dc80e4"></a>

### All information about resources with certain properties

This query type can be converted into the first one by first looking up all subjects matching the properties, and then
performing the above lookup.

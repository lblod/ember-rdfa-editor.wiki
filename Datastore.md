# Datastore

The datastore is the primary interface to interact with rdfa-knowledge in the document. It is an object owned by the raw-editor instance and is available on all controllers.

### definitions

It's important to not mix up the following two concepts:

- datastore: interface defined in the rdfa-editor for interacting with rdfa-knowledge in the document
- dataset: an interface designed to store and query quads as defined by [rdfjs](https://rdf.js.org/dataset-spec/). The datastore uses a dataset as
its underlying quad storage solution.


The datastore api is kept as simple as possible. It's a [fluent interface](https://en.wikipedia.org/wiki/Fluent_interface) with the main idea being that you progressively limit the dataset you are interested in through a combination of `match`, `limitToRange` and `transformDataset` calls, all of which return a **new** datastore instance (none of the methods mutate the original datastore!), and then consume the left-over triples in whatever format you want, as a generator (to allow for lazy evaluation).

example usages:
```typescript
// find out if cursor is inside a node which has a certain type
datastore.limitToRange(selection.lastRange, "rangeIsInside").match(null, "a", "besluit:Agendapunt").size > 0;

//find all nodes in document which have a "firstName" property
const rslt = [...datastore.match(null, "foaf:firstName").asSubjectNodes()]
// you can see what I mean with this being a bit clunky
rslt.map(({subject, nodes}) => {console.log([...nodes])})

//do some crazy set logic on the underlying dataset
datastore
    .transformDataset(
        // the underlying dataset's match method doesnt support concise terms, so we use the provided converter
        (dataset, converter) => dataset.difference(otherDataset).match(null, converter("a"), converter("schema:Person"))
     )
    .limitTorange(range, "rangeContains")
    .asQuads()
```

## Transformers

Transformers are methods that return a new datastore instance.

There are currently 3 transformers:
- `limitToRange`: contracts the dataset to only contain quads which are relevant for the contextual nodes of that range (how these nodes are determined depends on the RangeContextStrategy)
- `match`: filters the triples by matching subject, predicate, object in a similar way as sparql queries (pass in `null` where you would pass in a 
variable). See below for the convenient "concise triple syntax" it supports. (it also supports rdfjs Term objects)
- `transformDataset`: allows you to do whatever you want with the underlying dataset in a callback, but returns a real new datastore like the other transformers so you can keep the chain going.

### Warning

`limitToRange` should be considered experimental and might not work as you expect. Here is the current algorithm:

- start building a new empty dataset
- get the contextnodes for the range according to RangeContextStrategy
- for all contextnodes, check if the node has a mapping to a Subject (does not consider parents, only if the node directly defines a subject)
- if a subject is found, add all triples with that subject to the new dataset
- return a new datastore with the new dataset as backend, and with copies of the node-to-term mappings

Feedback with examples for what triple content you would expect for which scenarios would be appreciated.

## Consumers

Consumers are methods that _don't_ return a new datastore instance.

There are currently 6 consumers:
- `size`: gives you the amount of triples in the current datastore
- `dataset`: gives you the underlying RDFjs-compliant dataset (which has a ton of useful set-operations)
- `asQuads`: gives you a quad generator
- `asSubjectNodes`: gives you a generator which loops over all quads, and for every _unique_ subject, finds all nodes which define that subject. (see below for response format)
- `asPredicateNodes`: same as above, but for predicates
- `asObjectNodes`: same as above, but for objects

Currently the format of items you get back from `asSubjectNodes` is structured as follows:
```typescript
interface SubjectNodesResponse  {
  subject: RDF.Quad_Subject,
  nodes: Set<ModelNode>
}
```
aka the nodes are grouped by subject, but are provided in no particular order. I can already see this causing issues, and it's not the most intuitive format, but it was the easiest.

For asPredicateNodes and asObjectNodes, the response format is analogous. 


### Concise terms

Nobody likes writing triples as RDFjs interfaces, so with inspiration from graphy I implemented a simplified version of their [concise triples](https://graphy.link/concise#string/c1) syntax. The idea is to identify node types with a single prefix character to make parsing very simple (aka no closing delimiters, as in turtle)
It is loosely inspired by turtle syntax. Heres a quick overview (also refer to the test file for usage examples)

absolute iri: `">http://schema.org/Person"`
prefixed iri: `"schema:Person"`
languaged literal: `'@nl"blabla'`
datatyped literal: `'^>http://w3.org/types/thing"blabla'` (note the datatype can also be a prefixed iri following the above syntax rules)
explicit literal string: `'"this:will:not:be:>interpreted:as:prefixes'`
rdf "type" predicate alias: `"a"`
blanknode with specific label: `"_:label"`

basic JS datatypes `number` and `boolean` are also supported and will be automatically converted to the right datatyped literal

When no prefix is found, it is assumed to be a literal string.

Concise terms are accepted by the `match` method of the datastore. (Note, it is not accepted by the underlying dataset, but a converter is provided in the `transformDataset` escape hatch, so you can still use it)

### performance

currently the datastore is rebuilt on every change event (this is already debounced at 1sec). I believe minimal updates are possible and should be just as hard to implement as minimal dom updates (likely implementation of either will also imply the other)

The parser seems fast enough for now though (rebuilding only takes linear time)
There are perfomance problems on chrome but they seem unrelated to this logic
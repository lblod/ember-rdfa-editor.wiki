### Installation

#### Supported ember versions

We currently support the latest lts and 3.28.

#### Prerequisites

The editor currently has a peerdependency on [ember-appuniversum] and [ember-cli-sass].
They can be installed as follows:

- `ember install @appuniversum/ember-appuniversum`.
- `ember install ember-cli-sass`
 
#### Installation

`ember install @lblod/ember-rdfa-editor@v3`


### Minimal Setup

The editor is structured as a core component with a suite of plugins. It is rare to run the editor without any 
plugins, as even basic functionality such as bold/italic and lists are packaged as plugins.


#### A word about schemas

The only strictly required argument to the basic editor is the [schema][pm-schema] argument. It defines which types of nodes
the editor is aware of and how a document is structured. A minimal functional schema consists of 3 nodes: a `doc` node,
which defines the root node of the document, a paragraph node, and a `text` node, which defines, you guessed it, text. The `doc` node must
come first in the node array.

```ts
// my-editor.ts
import component from "@glimmer/component";
import { schema } from "@lblod/ember-rdfa-editor";
import { doc, paragraph, text } from "@lblod/ember-rdfa-editor/nodes";

interface args {}

export default class myeditorcomponent extends component<args> {
  schema: schema = new schema({ nodes: [doc, paragraph, text], marks: {} });
}

```
```handlebars
{{!--my-editor.hbs--}}

<editor @schema={{this.schema}} />

```

#### Controlling the editor

In almost all cases, you'll need some kind of way to interact with the editor from your javascript code. 
For this, we use a callback:

```diff
// my-editor.ts
import component from "@glimmer/component";
import { schema } from "@lblod/ember-rdfa-editor";
import { doc, paragraph, text } from "@lblod/ember-rdfa-editor/nodes";

interface args {}

export default class myeditorcomponent extends component<args> {
  schema: schema = new schema({ nodes: [doc, paragraph, text], marks: {} });
  +controller?: Controller
  +onEditorInit(controller: Controller) {
  +this.controller = controller;
  +}
}

```
```diff
{{!--my-editor.hbs--}}

<editor @schema={{this.schema}} 
        +@rdfaEditorInit={{this.onEditorInit}}
/>
```







[ember-appuniversum]: https://github.com/appuniversum/ember-appuniversum
[ember-cli-sass]: https://www.npmjs.com/package/ember-cli-sass
[pm-schema]: https://prosemirror.net/docs/guide/#schema
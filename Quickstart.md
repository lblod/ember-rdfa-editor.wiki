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

The only strictly required argument to the basic editor is the [schema][pm-schema] argument. It defines which types of
nodes
the editor is aware of and how a document is structured. A minimal functional schema consists of 3 nodes: a `doc` node,
which defines the root node of the document, a paragraph node, and a `text` node, which defines, you guessed it, text.
The `doc` node must
come first in the node array.

```ts
// my-editor.ts
import component from "@glimmer/component";
import { schema } from "@lblod/ember-rdfa-editor";
import { doc, paragraph, text } from "@lblod/ember-rdfa-editor/nodes";

interface args {
}

export default class myeditorcomponent extends component<args> {
  schema: schema = new schema({ nodes: [doc, paragraph, text], marks: {} });
}

```

```handlebars
{{!--my-editor.hbs--}}

<Editor @schema={{this.schema}} />

```

#### Controlling the editor

In almost all cases, you'll need some kind of way to interact with the editor from your javascript code.
For this, we use a callback:

```diff
// my-editor.ts
import component from "@glimmer/component";
-import { schema } from "@lblod/ember-rdfa-editor";
+import { schema, SayController } from "@lblod/ember-rdfa-editor";
+import { action } from '@ember/object';
import { tracked } from '@glimmer/tracking';
import { doc, paragraph, text } from "@lblod/ember-rdfa-editor/nodes";

interface args {}

export default class myeditorcomponent extends component<args> {
  schema: schema = new schema({ nodes: [doc, paragraph, text], marks: {} })
+ @tracked
+ controller?: SayController
+ @action
+ onEditorInit(controller: SayController) {
+   this.controller = controller;
+ }
}

```

```diff
{{!--my-editor.hbs--}}

-<Editor @schema={{this.schema}} />
+<editor @schema={{this.schema}} rdfaEditorInit={{this.onEditorInit}} />
```

One of the most common uses of the controller is to get and set the content of the editor.

```ts
const content: string = this.controller.htmlContent;
this.controller.setHtmlContent("<p>hello world!</p>")
```

All properties of the controller are tracked, so you can simply use ember reactivity patterns as normal.

### A more complete example

The minimal example demonstrates the capability to start from scratch and build an editor completely to your needs.
However, for most applications, it's really a bit _too_ barebones.

For the complete example, we will include all "core" plugins, that is, plugins that are shipped with the editor itself.
We will also demonstrate the EditorContainer component, which is a shortcut way to provide a standard layout
with a toolbar and a sidebar. However, it's worth noting that nothing here is special, it all uses the same basic
interfaces that are available to the host app. This means you can -and are encouraged to- build this layout yourself,
make custom nodes, plugins, buttons, form fields, etc.

First, lets look at the basic editor, with all the plugins active:

```ts
import Controller from '@ember/controller';
import {
  NodeViewConstructor,
  Plugin,
  SayController,
  Schema,
} from '@lblod/ember-rdfa-editor';
import {
  block_rdfa,
  doc,
  hard_break,
  horizontal_rule,
  invisible_rdfa,
  paragraph,
  repaired_block,
  text,
} from '@lblod/ember-rdfa-editor/nodes';
import { tracked } from '@glimmer/tracking';
import { action } from '@ember/object';
import { inline_rdfa } from '@lblod/ember-rdfa-editor/marks';
import {
  em,
  strikethrough,
  strong,
  subscript,
  superscript,
  underline,
} from '@lblod/ember-rdfa-editor/plugins/text-style';
import {
  tableKeymap,
  tableNodes,
  tablePlugin,
} from '@lblod/ember-rdfa-editor/plugins/table';
import { image } from '@lblod/ember-rdfa-editor/plugins/image';
import { link, linkView } from '@lblod/ember-rdfa-editor/plugins/link';
import { blockquote } from '@lblod/ember-rdfa-editor/plugins/blockquote';
import { heading } from '@lblod/ember-rdfa-editor/plugins/heading';
import { code_block } from '@lblod/ember-rdfa-editor/plugins/code';
import {
  bullet_list,
  list_item,
  ordered_list,
} from '@lblod/ember-rdfa-editor/plugins/list';
import { placeholder } from '@lblod/ember-rdfa-editor/plugins/placeholder';

export default class AppliationController extends Controller {
  @tracked controller?: SayController;

  @tracked plugins: Plugin[] = [tablePlugin, tableKeymap];
  @tracked nodeViews: (
    controller: SayController
  ) => Record<string, NodeViewConstructor> = (controller: SayController) => {
    return {
      link: linkView(this.linkOptions)(controller),
    };
  };

  get schema() {
    return new Schema({
      nodes: {
        doc,
        paragraph,

        repaired_block

        list_item,
        ordered_list,
        bullet_list,
        placeholder,
        ...tableNodes({ tableGroup: 'block', cellContent: 'block+' }),
        heading,
        blockquote,

        horizontal_rule,
        code_block,

        text,

        image,

        hard_break,
        invisible_rdfa,
        block_rdfa,
        link: link(this.linkOptions),
      },
      marks: {
        inline_rdfa,
        em,
        strong,
        underline,
        strikethrough,
        subscript,
        superscript,
      },
    });
  }

  get linkOptions() {
    return {
      interactive: true,
    };
  }

  @action
  rdfaEditorInit(controller: SayController) {
    this.controller = controller;
    this.controller.setHtmlContent("<p>hello world</p>");
  }
}
```

```handlebars
{{!--my-editor.hbs--}}

<Editor @schema={{this.schema}}
        @rdfaEditorInit={{this.rdfaEditorInit}}
        @plugins={{this.plugins}}
        @nodeViews={{this.nodeViews}}/>

```

It looks intimidating, but we've deliberately gone light on the syntactic sugar to provide the host app with
as much flexibility as possible. And really, it's not that bad.

First, lets look at the 2 new arguments.

#### Plugins

The term "plugin" has historically been, and unfortunately still is, a bit overloaded when it comes to the editor.
In essence there are 2 definitions:

- a high level "bundle" that provides a certain feature
- a [prosemirror plugin][pm-plugin]

So far, we've been using the first definition.
Take the table plugin for example. We import it like this:

```ts
import {
  tableKeymap,
  tableNodes,
  tablePlugin,
} from '@lblod/ember-rdfa-editor/plugins/table';
```

These three elements combined provide the full table feature. Of these three things, the tableKeymap and the tablePlugin
are actual Prosemirror Plugins.

In the case of the table plugin, these Plugin instances are exported directly. Some plugins might export constructors
instead, allowing them to take in configuration arguments. Every plugin will provide its own documentation on how to
import it and set it up.

#### Nodeviews

The term NodeView once again comes directly [from Prosemirror][pm-nodeviews]. They provide a way to directly manage
the View (= DOM representation) of a certain node. This is mainly used to provide special UI and controls within the
text.

The details of these concepts are only relevant when the need arises to create your own plugins. For general use, it's a
matter of importing everything from the plugin bundle and putting the lego blocks in the right places.

#### Schema

We've already encountered the schema, but here it's taken a more realistic form. For most nodes, it's easy to see why
they're included. But this also demonstrates that the schema is exhaustive and explicit. When the editor parses an HTML
element
that doesn't correspond to any node defined in the schema, it will skip it (but will continue parsing its content,
meaning that at the very least all text information is kept, since a schema must always have a text node).
To learn more about node definitions, which are called NodeSpecs, [go here][pm-nodespecs].

With this in mind, we can understand some of the less intuitive nodes the editor provides.

##### block_rdfa, inline_rdfa and invisible_rdfa

In traditional wysiwyg documents, html elements, with very few exceptions, are really only used to manipulate the
visible output to what the user expects. 
This means that most editors can actually get by with a very minimal subset of html.
For example: we could normalize deeply nested tree `div` elements to a visually equivalent list of adjactend `p`
elements, which are much easier to manage.
However, since the say-editor explicitly supports rdfa-enriched html, we need some way to explicitly preserve any
structure and nesting that is semantically significant.
While in a lot of applications we achieve this by defining custom nodes
for rdfa that we expect and want to provide tooling for, we need a "catchall" to make sure that any rdfa we do not
explicitly manage is still at least preserved as-is.

##### repaired_block

The HTML spec defines explicit rules for the allowed types of content in every html element. Unfortunately, it is
extremely common to ignore these rules, and browsers are incredibly good at rendering "erroneous" html.
The repaired_block node takes care of the most relevant case of non-compliant html: a non-[phrasing][mdn-phrasing] node
inside a node that only allows phrasing content. In practice, this is typically a "block" node, (such as a `div`, or
a `p`) inside an "inline" node (such as a `span`).
"block"-ness and "inline"-ness are incredibly important concepts for the Prosemirror editing engine, and as such must be
explicitly managed. The `repaired_block` node captures erroneous block elements inside inline elements, and converts
them to `span` elements with their attributes preserved.


[ember-appuniversum]: https://github.com/appuniversum/ember-appuniversum

[ember-cli-sass]: https://www.npmjs.com/package/ember-cli-sass

[pm-schema]: https://prosemirror.net/docs/guide/#schema

[pm-plugin]: https://prosemirror.net/docs/ref/#state.Plugin

[pm-nodeviews]: https://prosemirror.net/docs/ref/#view.NodeView

[pm-nodespecs]: https://prosemirror.net/docs/ref/#model.NodeSpec

[mdn-phrasing]:https://developer.mozilla.org/en-US/docs/Web/HTML/Content_categories#phrasing_content
# What is a plugin

In rdfa-editor, we make a distinction the "core" and plugins. The core takes care of managing the VDOM state and 2-way sync between DOM and VDOM. It defines a set of primitive operations with which the document state can be queried and changed. Plugins use these primitives to actually implement the desired user-facing behavior and UI. Some plugins are developed right in the rdfa-editor repo and can be considered "internal" plugins. There is however no real distinction between them and "external" plugins, they use the exact same interface to do their thing.

## Example: what happens when you press a key

Let's ignore all the complicated stuff your keyboard and computer do and start at the point where the browser fires a `keydown` event. This event gets handled by the Emberjs framework and gets sent to the `ContentEditable` component, which wraps it in an `EditorEvent` and refires it in the `EventBus`. 

As of the time of writing, that wrapping is trivial and doesn't add anything, but we are currently working on enhancing that event with an rdfa context.

At this point, should there be no plugins loaded, the story ends. Of course, that's not what we want. That's where plugins come in.

In comes the `typing-plugin`. In its initialize method, it registers a handler for the `KeydownEvent` (recall, this is an `EditorEvent` now). It can do this using the `EditorController` instance it received as an argument to the initialize method. In the handler, it uses `controller.executeCommand` to execute a `Command`, in this case, `insert-text`. This is the only way a plugin can change the state of the document. 

But wait a second, where did that command come from? In this case, it is the `typing-plugin` itself that provided it. In an arbitrary place in its source code (but preferably in a folder called `commands`, lets keep things tidy), it defined a class `InsertTextCommand` (read more about defining commands [here][commands]). It then also registered that command so that the editor is aware of its existence. This happens again in the `initialize` method, using
`controller.registerCommand(InsertTextCommand)` (note you pass in the class and not an instance).

## Example: lets write a plugin

TODO
# Interface

## `async initialize(controller: EditorController)`
This is the entrypoint for a plugin. In this method, plugins should:
- register any [commands][commands] and [queries][queries] they themselves define
- register any [widgets][widgets]
- setup any event listeners
The method is awaited on, so plugins are able to depend on async operations before they are expected to be "ready".
In this method, plugins should not:
- execute commands (this will most likely simply fail, and will probably be completely impossible in the future)

Plugins can expect other plugins that come before them in the plugin-config array (aka editor-profile, to be refined) to be fully initialized. However, it is not advised to depend on this fact.

## static create()

This method is an implementation detail of Ember factories and will likely go away soon (in favor of defining such a factory in the ember intializer itself, meaning plugin authors won't have to worry about it)


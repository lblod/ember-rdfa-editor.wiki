# What is a command

A command is an abstraction of a modification to the VDOM state. It is the mutating half of the [Command-Query-Separation](https://en.wikipedia.org/wiki/Command%E2%80%93query_separation) pattern. Commands are the only way in which [plugins][plugins] can modify the editor state. 

Throughout the lifetime of the editor (which is identical to the lifetime of its ember component in the host app) a single instance of each registered command will be made. It is discouraged to rely on this and keep state between command executions. (The reason for it being a class rather than a function is that we may need to keep things like disabled/enabled state in the future. Arguments can be made here both ways, but this is what we have at the moment.)

**Commands are defined by [plugins][plugins]**



# Interface

## `execute(source: string, ...args: A): R`

This is where the magic happens. Commands are allowed to freely choose what arguments they require. Typically commands take in some sort of [`Range`][ranges] or other context (TODO: first-class support for using rdfa-context as a specifier, it's already possible but still a bit cumbersome) on which they operate. 

Modifications to the VDOM are made through the [`MutableModel`][editormodel] interface, of which commands receive an instance in their constructors (see below).
This interface provides not much more than a single `change(callback: (mutator: Mutator, inspector: Inspector ) => void)` method (TODO: real interface can also return a ModelElement, likely to become irrelevant eventually). Commands use the inspector to query for VDOM state, and the mutator to change it. This single entrypoint allows the editor to precisely manage its own state, enabling async editing in the future.

## `canExecute(...args: A): boolean`

This method is used to signal if a command "makes sense" in a certain context. It is a bit of an oddity, at the moment only few commands actually implement it. It is as of yet unclear if this is a good place for this kind of logic to live.

## `constructor(model: MutableModel)`

This is where the model instance is received. Commands are expected to setup `this.model` here for use in `execute`



[plugins]: https://github.com/lblod/ember-rdfa-editor/wiki/Plugins

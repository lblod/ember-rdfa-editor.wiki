# Core architecture

![Overview of the current architecture](./editor_overview_V2.svg)

## RdfaEditor

The entrypoint ember component to be rendered in the host app. It's responsible for all initialization (some of which it delegates to `ContentEditable`) and provides the host app with an `EditorController`. 

## ContentEditable

Ember component which wraps the actual contenteditable div. Responsible for setting up event listeners (which simply refire `EditorEvents` to allow custom event structures) and initializing the editor instance

## Editor

Single instance (but not singleton!) container class exposing core editing API. Sets up a model and an `EventBus` which it manages for its entire lifetime. 

## EditorModel

Holds the virtual dom, a `ModelSelection`, and exposes methods to modify it via a `Mutator`. Think of it as the "document". 

## EditorController

Consumers (aka plugins or the host app) receive a controller instance as their interface to the editor. Every consumer gets its own unique instance. A controller simply wraps the editor instance and delegates most of its api to it. Where relevant it injects its own unique name, so any modification and event can be traced back to its originating controller. This is crucial and the main reason for the existence of controllers. This way, plugins can safely listen to `contentChange`-type events and modify the vdom in their handlers, cause they can easily filter out change events that originate from their own changes, preventing infinite loops.

## EventBus
Manages firing events and listener registration. A single instance exists per `Editor` instance, but again is not a singleton to prevent global namespace pollution. Almost all interactions with this will happen through controllers.

## EditorPlugin

Plugin entrypoint class. Plugins are first-class modules in this architecture. This means that "core" functions such as handling of typing normal keys, handling backspace/delete, handling basic text styles, etc... are all bundled as plugins which can be loaded on demand by the host app. 
The `EditorPlugin` class is responsible for initialization of the plugin. This means registering any `Commands`, `Queries` and/or `Widgets` the command provides, and setting up event listeners. This all happens through the contoller instance, which the class receives in its `initialize` method

## Command

Abstraction of a useful change to the vdom. Essentially a function, but kept as a class for future proofing (some disabled/enabled state might be added). Receives the (mutable) model instance in its constructor, which it can interact with through the `model.change` method. 
This method is the single entrypoint for modifications to the vdom. Since only commands have access to this method, this means that any vdom modifications are guaranteed to be encapsulated in commands. The `model.change()` method takes a callback, which will receive a `Mutator` instance, through which the vdom can be edited. This in turn ensures proper usage of `Operations` at all times, enabling the basis for Operational Transformation and async editing in the future.

## Query

Abstraction of an information query on the vdom. Essentially, it is a command which is not allowed to modify the vdom at all. This enables some optimizations and further reduces the risk for unwanted side-effects

## Widget

Simply an ember component which a plugin can provide and register with the `controller.registerWidget` method. The component will receive the plugin's controller and the plugin instance itself as arguments, which allow it to perform actions on the vdom. The component is responsible for its own conditional rendering.
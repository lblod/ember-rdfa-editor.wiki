# Core architecture

![Overview of the current architecture](./editor_overview_V2.svg)

## RawEditor

Core entrypoint for any editing operations. Plugins and core components receive a RawEditor
instance and are expected to delegate any DOM operations to it via the use of Commands. 
Editing the DOM directly is not supported.


## Model

Abstraction layer over the DOM. This is the only class that is allowed to interact with the raw DOM.
It should implement a model of the document which commands can then modify. Whether this is implemented 
as a Virtual DOM with a read-update-write cycle or as a collection of utility methods for the real DOM should
not matter for the consuming components.

### ModelSelection

Represents and calculates contextual information of the current selection such as text attribute state. 
Should be performant as it runs on every selectionchange event, which fires very often.

It's structure is subject to change.


## Command

Encapsulates an action on the model. A core collection of commands will be always available, but the idea 
behind this interface is that external plugins should easily be able to extend it by registering their
own custom commands. 

A command only receives a reference to the Model, and thus cannot call other commands.


## Compatibility Layers

PernetRawEditor and LegacyEditor (not pictured) are compatibility versions of the RawEditor to allow existing plugins to keep
functioning while the system is under construction. New code should avoid using their methods,
but they are available in case quick fixes need to be made. For the time being, consuming code can expect
to have access to the full LegacyRawEditor, but as mentioned, this will be deprecated soon(ish).


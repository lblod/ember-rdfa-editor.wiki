
The event bus is a simple event system for internal and external use. It's purpose is to decouple editor events from the browser for more control and easier testability. This feature should be considered to be in an experimental stage, although the outward facing API is kept very simple and is unlikely to change significantly.

# External API

Both the `Editor` class and the `EditorController` class expose the `on` and `off` methods, which are explained below. Additionally, the [embeddable package](https://github.com/lblod/frontend-embeddable-notule-editor) also exposes these methods on the `simple-editor` component. 

Currently, it is not possible for external consumers to fire events of their own. This may change in the future when the need arises.

# Available Events

_Note that this section may not always be completely up to date. For a guaranteed up-to-date list, check out the [EDITOR_EVENT_MAP](https://github.com/lblod/ember-rdfa-editor/blob/3d25c9a573cd50487478a4a55056dd6958b54b22/addon/utils/event-bus.ts#L8)


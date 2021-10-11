
The event bus is a simple event system for internal and external use. It's purpose is to decouple editor events from the browser for more control and easier testability. This feature should be considered to be in an experimental stage, although the outward facing API is kept very simple and is unlikely to change significantly.

# External API

Both the `RawEditor` class and the `RdfaDocument` class expose the `on` and `off` methods, which are explained below. Additionally, the [embeddable package](https://github.com/lblod/frontend-embeddable-notule-editor) also exposes these methods on the `simple-editor` component. 

Currently, it is not possible for external consumers to fire events of their own. This may change in the future when the need arises.

# Available Events

_Note that this section may not always be completely up to date. For a guaranteed up-to-date list, check out the [EDITOR_EVENT_MAP](https://github.com/lblod/ember-rdfa-editor/blob/3d25c9a573cd50487478a4a55056dd6958b54b22/addon/utils/event-bus.ts#L8)

Currently, only a single event is available: the `contentChanged` event, which fires whenever a change was made to the document (in a debounced fashion). It sends no payload.

# Interface

EventBus is implemented as a singleton. Simply import the class and use the below static methods directly. They delegate to the singleton instance.

### `on<E extends EditorEventName>(eventName: E, callback: (event: EditorEvent<E> => void): void`

Registers `callback` to be called whenever an event with the name `eventName` fires. `EditorEventName` is a type alias for `keyof EDITOR_EVENT_MAP`, which is simply a map of all supported event names with their corresponding payload types. The callback will receive an EditorEvent object, which consists of a `name` (which is the same name as `eventName`) and a `payload`. The type of the payload depends on the event in question and is defined in the `EDITOR_EVENT_MAP`.

### `off<E extends EditorEventName>(eventName: E, callback: EditorEventListener<E>): void`

Unregisters `callback`, stopping it from being called on any subsequent event emissions. 

### `emit<E extends EditorEventName>(eventName: E, payload: EDITOR_EVENT_MAP[E]): void`

Emits an event with name `eventName` and payload. 


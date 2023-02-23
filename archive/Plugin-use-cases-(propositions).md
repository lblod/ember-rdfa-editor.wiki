# ember-rdfa-editor plugin use cases

A description of all the different use cases mentioned in this document can be found [here](https://github.com/lblod/ember-rdfa-editor/wiki/plugin-use-cases).

A first implementation of some of the ideas mentioned below, can be found here: https://github.com/RobbeDP/ember-rdfa-editor-event-based-plugin. Make sure to also check the wiki of this repository for more information.

## General problems
Plugins need to make use of classes defined in the core editor (call their constructor, call their static methods etc). Also types defined in the editor might be useful in the plugins (if we use typescript). 

We don't want to redefine these classes and types in every plugin.

Solution: 
1) Import the editor in every plugin -> overhead, because we import a lot of unnecessary code. 

2) Move classes and types used by the core editor and by the plugins to its own package that gets inserted in the core editor and the plugins. Such classes and types are:
    - Model
    - ModelSelection
    - ModelRange
    - Command
    - ...
    
3) Offer the editor as a factory:
    e.g. to create a new ModelNode: `const myModelNode = editor.factory.modelNode(...);`

## Case 1: abbrevation plugin

### should be able to hook into keyboard input
Key press -> global event (internal editor components and plugins can bind to them).

What if multiple observers exist for a same key press event? 
Do we want to execute all events or only some events? 
In this use case, tab must "scroll" between possible expansions for  an abbreviation at cursor position.
BUT: Tab is also common button for list indentation.

So, what to do if abbrevation is in \<li> element?

Make use of some sort of priority based events.
The events that remain will be executed if they have the highest priority.

Evaluate a certain condition before emitting the event to a specific listener or call every listener unconditionally?

https://docs.guzzlephp.org/en/5.3/events.html

### should be able to visualize suggestions
Should decide on what visualizations to allow for plugins.

Toolbar buttons? `raweditor.addToolbarButton(componentName)`
Sidemenu card? `rawEditor.addCard(componentName)`
...

(toolbar buttons partly implemented)

If using ember for plugins as well -> create components in plugin itself + all of its functionality. Just pass component name to core editor where the component can be inserted into the appropriate template.

### triggered by text input/changes
Let plugin service or even the approriate component of your plugin listen to the right events (implemented).

### triggered by cursor movement
Idem as text input/changes.

## Case 2: validation plugin

### manually triggered, should be able to provide trigger button
Should be able to register toolbar buttons in the plugin. On click a validation command will be triggered. 

### needs full (rdf) knowledge of the document
The plugin always gets an instance of the editor, which contains the vdom (model). This model is a virtual representation of the current document and also contains all the rdfa attributes of the elements. We thus can extract all available rdf knowledge from this model to pass it to the shacl validator.

### provides command for reuse
Plugin gets an instance of the editor. Can write its own command and register it with the editor. This way, the editor and other plugins can call this command as well.

### should be able to visualize validation report
Decide on what visualizations to allow. Show validation report as a side menu card e.g.

### generally
Create a toolbar button -> can be just an ember component since plugins aswell as the editor use ember.

Create a command that extracts all rdf knowledge from the model in a format that can be passed to a SHACL validator.

Register this command in the editor and call it when the button mentioned above is clicked.

This SHACL validator will return a validation report (possibly further parse this in a user readable form). Show the (parsed) validation report in a card that is registered in the rdfa editor.

## Case 3: editing/creating links

### should be able to provide button to insert new links
Register buttons in the editor ... see above

### should know when cursor is inside a link (reacts on cursor changes)
Register plugin (or its button components) for selection/cursor change events. Can check if a cursor is inside a link by checking is the range is collapsed and if there exists an ancestor of the range that is an element of type \<a>.

### should be able to change the document structure (adding new nodes, modifying existing ones)
If the plugin and its components contain a reference to the core editor, this can be done easily. The editor contains a reference to the model and this model can be manipulated to your liking.

### generally
Create a plugin that defines three components and three commands.

- An insert link button that is visible when the range is collapsed and the cursor is not inside a link tag. On click of this button, a small dropdown is shown with a text field for a uri, a text field for a label and a confirmation button. Then, on click of this confirmation button a new element of the following format \<a href=uri>label\</a> is inserted at the position of the cursor.

- A remove link button that is visible when the range is collapsed and the cursor is inside a link tag. On click of this button, execute a remove link command. This command will unwrap the surrounding the \<a> tag, which means that we replace this tag by its children. This corresponds to removing the link but keeping the label (this is a ModelText that is a child of the link tag).

- An update link button that is also only visible when the range is collapsed and the cursor resides inside a link tag. On click a similar dropdown can be shown as with the insert link button. Here a uri and label can be filled in. On click of the confirmation button, the uri and label of the link tag in which the cursor resides will update to the filled in value. Here we make use of a third command, namely the update link command.

## Case 4: citation plugin: scenario 1

### should be able to provide a button when cursor is inside a certain rdfa context
On cursor change or text change, the plugin checks if he is inside a certain rdfa context. This can be done by starting from the current selection. For adding the button to the toolbar, see earlier in this document.

### should be able to provide an extensive interface to the users
// TODO: what kind of interface to allow

### should be able to get the current selected text and it's rdfa context
The plugin can request the current selection from the raw editor he gets. From this selection, he can determine which text is selected. It can also do some calculations in order to detect the rdfa context in which the cursor resides.

### should be able to modify the document structure
This can be done by registering its own command to the editor and calling this command (with the right arguments) afterwards.

## Case 5: citation plugin: scenario 2

The plugin can try to identify all the possible citations in the document on a content change. 

A possibility is to only pass the elements in the document that are actually changed in a content change event, so the plugin doesn't need to check the whole document every call.

The presentation of the possible citations could be done in a side menu card or even a pop up menu. We should decide on the types components we allow to be added.

## Case 6: template plugin NG

### is aware of the relevant rdf knowledge
see earlier

### aware of the current cursor position
can request cursor position from the raw editor

### can modify the document structure on other locations than the current cursor position (for example adding a sibling article)
The plugin has an overview of the whole document since it has acces to the model of the raw editor.
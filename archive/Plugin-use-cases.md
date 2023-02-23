# plugin use cases

This document tries to describe a few use cases for plugins in the editor. The idea is to capture different ways a plugin can/wants to interact with the user and the document. When designing an API for plugins we can then see how these different use cases would be solved using the API. The use cases are presented here in a random order and are not exhaustive. Feel free to add use cases that present interactions not present in other use cases.

See also research on plugins in other editors for how it could look visually https://www.figma.com/file/7pluW0V9gbc38iNEHWJzq7/plugin-research?node-id=0%3A1 and how that could translate to our editor https://www.figma.com/file/7pluW0V9gbc38iNEHWJzq7/plugin-research?node-id=0%3A1 (you can switch pages with the menu on the left).


## Case 1: abbreviation plugin
This is a very simple plugin that recognizes a configurable set of abbreviations and allows a user to expand the abbreviation with tab. The plugin should be able to visualize the suggestion and allow a user to choose between multiple options if necessary. Ideally this should work with just the keyboard, for example using tab to select a suggestion.

 - should be able to hook into keyboard input
 - should be able to visualize suggestions
 - triggered by text input/changes
 - triggered by cursor movement

## Case 2: validation plugin
This plugin loads configured shacl profiles (these describe a shape of data, for example a lblod:Besluit must have exactly 1 property with predicate eli:title and object of kind rdfs:Literal). It should be able to determine all the knowledge available inside the document and based on that provide warnings and or errors about missing or incorrect data.
This plugin could offer the validation as a command for use in other plugins, manually triggerable from some kind of user interaction or even automatically on saving the document.

 - manually triggered, should be able to provide trigger button
 - needs full (rdf) knowledge of the document
 - provides command for reuse
 - should be able to visualize validation report
 
## Case 3: editing/creating links
This plugin provides a way for inserting new links as well as editing existing links. With editing we mean adjusting it's label and href as well as removing a link.

 - should be able to provide button to insert new links
 - should know when cursor is inside a link (reacts on cursor changes)
 - should be able to change the document structure (adding new nodes, modifying existing ones)
## Case 4: citation plugin: scenario 1
This plugin allows plugins to annotate citations in the "motivation" (bad translation) of a decision. The plugin is active if a users cursor is in the correct RDFa context. At that point the user is presented with a button to search for new annotations. If no text is selected it just opens a searchbox (for example with previous searches or favorites to insert). If text is selected that text is analysed and used to suggest search parameters.

Once a user has found the legislation they want to cite the selected text is converted to a link to the relevant legislation. If multiple citations (for example multiple articles inside a legislation) were selected the user can provide the corerct text for each citation.


 - should be able to provide a button when cursor is inside a certain rdfa context
 - should be able to provide an extensive interface to the users
 - should be able to get the current selected text and it's rdfa context
 - should be able to modify the document structure

## Case 5: citation plugin: scenario 2
Similar to case 4, but in this case the plugin proactively tries to identify possible citations. The user is then presented with a list of possible new citation on which he can act. Could possibly also offer the manual trigger specified in case 4 in a sort of hybrid plugin.


## Case 6: template plugin NG
A powerfull template plugin that is aware of the rdf knowledge available in the full document and can guide a user into creating a compliant document. This plugin would know that a user is currently in a decision but that it doesn't have a title yet and could offer to insert a title. This title would have a basic template so that it has both the correct annotations and look (e.g. the title could be a h1). Similarly if there is cardinality greater than 1 one, the plugin could suggest to add a sibling when in the currently linked resource. An example being articles of a decision. 

 - is aware of the relevant rdf knowledge
 - aware of the current cursor position
 - can modify the document structure on other locations than the current cursor position (for example adding a sibling article)
 
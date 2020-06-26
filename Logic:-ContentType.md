# Content Type Logic
## Overview
Content Types are groupings of content for a specific gamesystem that will all follow a similar grouping of rules. For example, in D&D 5e, 'spells' would be an example of content type. Furthermore, content types may be used by entities as a typing system for placing certain spells in certain areas of an entity sheet automatically. Finally, content type may be given specific scripts or rules when activated in a certain way in game, such as casting a spell, rolling dice, and so on. 

Content Types are required before adding any content to a game system or module. 

## Creation
Content types must be created for a specific gamesystem, though they may be duplicated over from a pre-existing game system. For example, an action in Pathfinder and D&D 5e may be incredibly similar, so rather than starting from scratch it can be pre-populated. 

The following fields are required:
- the name of the content type, such as 'Spells'
- the key used in the url for referencing in a readable way. This can be taken from the name. It must not match any other content type key for this game system.
- which type of agnosticContentType this is, such as spells or actions.

The following are not required, but may be added: 
- a description of the content type

## Post-Creation
### Fields
After the content type is created, the user will be directed to create the fields. The fields are effectively a list of the variables that may or will be set, such as an action description or the damage roll. The fields should allow for a few simple variable types, specifically numbers, strings, booleans, file references, or a selection from a few options. 

### Layout
After the fields are created, the layout of the content type will be created using the fields. This will be the general structure used for both display and input and rendered as a component. 

## Editing
The contentType may be edited at any time. The name, key, agnosticContentType, description, fields, and layout may be changed at any time. The key or agnosticContentType should not be changed if at all possible to avoid issues with SEO. The fields may be added to as needed, but deleting after creation should be difficult or impossible as it may delete data. The layout may be changed without issue. 

## Deleting
ContentTypes should be only able to be deleted if there is no content using it to prevent a loss of data. If this is attempted, a warning will appear and nothing done. Deleting it without any content using it will hard delete. 






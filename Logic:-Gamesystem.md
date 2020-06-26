# Gamesystem Logic
## Overview
The gamesystem defines a single game and ruleset, such as Dungeons and Dragons 5e and Pathfinder. The goal of the gamesystem object is to hold all information pertaining to a single game that may not be specific to a module, a collection of campaigns, content, and entities. This information present in the gamesystem includes identifying information; content and entity types; and styling information, but generally serves as a common link between all the various content that falls under its umbrella. 

## Creation
Gamesystems will be created by administrators by default. Players who currently have a premium membership will be able to create their own gamesystems as well. On creation, a gamesystem will have a default module created for it by default, a single place for immediately available content, entities, and other resources to be placed. It will be marked as active and unpublished by default. 

Those looking to create a new gamesystem will need to fill out the following fields: 
- the name of the gamesystem
- the url key
- whether or not it is purchasable

Other additional information may be added, but not required:
- a description of the game system
- a theme to be used for styling content, entities, and campaigns, if any

## Post-Creation
After creating the game system, the user will be brought to a new page where they can begin creating new material for that gamesystem. Immediately available will be the default module, created with the gamesystem, the ability to add content types (for example, spells), and entity types (such as PC and NPC). 

The first thing the user should be presented with after creating a new gamesystem are content types. These are **required** for adding content to modules, and users should be given an indication that they must add something if there are no content types saved. 

After content types, entity types are the next most important before modules. The entity types will include at a basic level player character and non-player characters. While not explicitly required, it is recommended that these are created beforehand. 

Modules will be displayed next in a list, indicating identifying information, the amount of content, entities, and campaigns created for it, whether or not they are published, and action items. Modules will not be available to create for player-created gamesystems. 

Displayed after this is information regarding the ability to purchase, cost, number of campaigns using it, and so on. This will be more fleshed out later in time. 

## Editing
Owners and admins may edit the gamesystem information without issue. The key *may* be edited, but it is recommended against for admins to prevent problems with SEO. 

## Deleting
As with all things, deleting a gamesystem will soft-delete it and preserve it for thirty days. Gamesystems that are or were at any point purchasable may *not* be deleted. At most, they may be inactivated and left unable to be used for new campaigns. 
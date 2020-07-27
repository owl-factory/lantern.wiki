# Module Logic
## Overview
Modules are collections of content, entities, campaigns, assets, and any other resources that may be packages together and optionally sold to players. Examples of modules include D&D 5e's SRB, the Monster Manual, or Lost Mines of Phandelver. Modules may be free, such as the SRB, or purchasable. 

Content, entities, and other rules do not necessarily belong to a module, such as when a user creates custom content. The creation of a module is needless overhead and should be avoided in this case, unless a player specifically creates a custom module for that game system. 

## Creating
A default module is created when a new gamesystem is created. By default, the name will be `Core [Gamesystem Name]`. 

New modules may also be added to an existing gamesystem. The required fields are required:
- the module name. Must be unique to modules in the current gamesystem
- the url key. Must also be unique to modules in the current gamesystem

The following are not required, but recommended: 
- the description of the module

On creation, the `gamesystemID`, the `ownerID`, `isPublished`, and `isPurchasable` are all set. `gamesystemID` is set to the current gamesystem, `ownerID` is set only if it's player-created, `isPublished` is false, and `isPurchasable` is false. 

## Post-creation
After the module is created, the user is free to add content, campaigns, and entities to the module. They are given information as to what resources have already been added.

### Campaigns
Campaigns are created as if it were a custom campaign. ***TODO - flesh out campaigns later***

### Content
Content may be created as normal, though on save it is marked with the specific module it was created for and setting the `isPurchasable` field to match the Module. It is not owned by anyone, having been created by an administrator. 

### Entities
Similar to content, entities are created as normal (see Logic: Entities). On save, it is marked with the module it was created for and setting the `isPurchasable` field to match the module. It is not owned by anyone, having been created by an administrator. 

## Editing

## Deleting
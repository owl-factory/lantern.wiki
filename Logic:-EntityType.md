# Entity Type Logic
## Overview
Entity Types are different descriptions of entities that define the fields used in an entity, the default layout, and which other entity types can be made into this entity or vice versa without loss of data. Entity Types specifically exist within a certain gamesystem and will have an agnosticEntityType that describes the general idea of what it should be outside of a system, such as a character or NPC. 

## Creation
After a gamesystem is created, entityTypes may be created. ContentTypes are not required, but may be used in the layout later so they are recommended. 

The following fields are required for an entityType:
- the name of the entity type. Must be unique for this gamesystem.
- the key used in urls. This can be inferred from the name or the agnosticEntityType by default but can be set manually. It must not overlap with other entityTypes for this game system.
- the agnosticEntityType id this falls into. 

## Post-creation
On creation, the gamesystemID is set automatically. A simple default layout is created and set as well. 

### Fields
After the entity type is created, the user will be directed to create the fields. The fields are effectively a list of the variables that may or will be set, such as HP or initiative. The fields should allow for a few simple variable types, specifically numbers, strings, booleans, file references, or a selection from a few options.

### Layout
After the fields are created, the layout of the entity type will be created and/or edited using the fields. This will be the general structure used for both display and input and rendered as a component in the finished version. 

A default layout is created on creation. This may be edited freely. New layouts may be freely created and edited, but cannot be deleted if they are the default layout. 

### Sub- and Super-sets
An entity type may be a sub- or super-set of another entity type. This is used to safely upgrade one entity from one type to another, such as creating a player character from an NPC. This can be initiated from 

***TODO - hash out the best way of handling this. Do we want OO style where x inherits y? This seems a complicated problem and should be hashed out more. For example, what happens when a sub-set adds a new variable? What happens when a sub-set wants to have a variable from a super-set? And so on. Translations should also be possible, such as in the case of Monster of the Week where different character types can and should be different entities, but a player might wish to respec between them***

## Editing
The entityType may be edited at any time. The name, key, agnosticEntityType, description, fields, and layout may be changed, though the key and agnosticEntityType should be done so with caution as they will interfere with SEO.

## Deleting
An entityType may be deleted freely provided that no entity uses it. Furthermore, on deletion, all fields and layouts are lost and any links in other entityTypes are removed. 

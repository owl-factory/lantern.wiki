# Database Designs
## Common Fields
Fields inherited by all tables
- `isActive` - boolean. If true, this is marked as a currently active entry and visible and usable to the public. Default true.
- `createdBy` - the id of the user to create the entry
- `editedBy` - the id of the user to edit the entry
- `deletedBy` - the id of the user to delete this entry
- `createdAt` - the datetime the entry was first created
- `editedAt` - the datetime the entry was last edited
- `deletedAt` - the datetime the entry deleted

## Gamesystems
The umbrella entry for a gamesystem, such as D&D 5e
- `name` - the public-facing name for the game system (for example, `Dungeons and Dragons 5e`).
- `key` - the public-facing key used for urls. For example, `dnd-5e`. 
- `description` - a description of the gamesystem for anyone reading about it
- `isUserCreated` - boolean. True if created by a player, false if created by an admin
- `ownerID` - the owner of the gamesystem. Null if created in the admin section
- `modules` - an array of module ids that compose the gamesystem. For example, the SRB, Lost Mines of Phandelver, Xanathar's, etc.
- `defaultModule` - the default module that contains resources for players who own this gamesystem. For example, the SRB in 5e. 
- `contentTypes` - a collection of the different content types used by the gamesystem. For example, spells, languages, items, etc.
- `isPublished` - boolean. If true, this is available to view by players. Default false.
- `isPurchasable` - boolean. If true, certain information is viewable but not usable in-game unless the GM or current player has bought the module.
- `defaultTheme` - the default theme to be used for rendering the campaign, content, and entities in a consistent manner. This may be overridden on a per-campaign basis 

## Modules
A single module of rules and content for a single gamesystem, such as the SRB, Lost Mines of Phandelver, or Xanathar's Guide. 
- `name` - the publicly displayed name for the module. For example, `Lost Mines of Phandelver`.
- `key` - the public-facing key used for urls. For example, `lost-mines`. 
- `description` - the public facing description used for informing players what is in the module
- `gamesystemID - the id of the gamesystem this module is a part of
- `ownerID` - the owner of the module if custom created. Null if created in the admin section
- `isPublished` - boolean. If true, this is available to view by players. Default false.
- `isPurchasable` - boolean. If true, certain information is viewable but not usable in-game unless the GM or current players has bought the module. 

## Campaigns
All of the content used in and for a campaign. Campaigns are usually created from scratch and will start blank, but campaigns may be included as part of a module and may be cloned to a new campaign, coming pre-installed with all of the NPCs, maps, and other resources and content used. 
- `name` - the name of the campaign. For example, `The Endless Sea - Balance`.
- `ownerID` - the id of the creator of the campaign.
- `moduleID` - the module this campaign originally belongs to (if it was cloned). 
- `isPurchasable` - boolean. True if this is part of a purchasable module. If true, it cannot be viewed in-depth unless the moduleID is in the collection of what the player owns, with the exception of if this campaign is cloned by a player who does own it. 
- `isPlayable` - boolean. True if this is created by a player. False if this is a pre-made campaign, such as Lost Mines of Phandelver. 
- `players` - a dictionary of player ids of who is allowed to view and enter into this campaign, containing additional information as to what the players can access
  - `modules` - a per-player array of modules that they have access to
  - `content` - content visible only to the player in the campaign compendium. It may be published to campaign's root content
- `gms` - an array of player ids of who is given GM privileges in this campaign. 
- `gamesystemID` - the id of the gamesystem being used for this campaign
- `modules` - allowed modules. By default the modules owned by the GM. 
- `content` - any content created by the GM or players that is put into a public space within the campaign. 
- `theme` - the theme to be used for rendering the content, entities, and other campaign details

## Content
Content used in a module for a gamesystem. These can be cloned. 
- `name` - the name of the content
- `key` - the public-facing key used in urls, such as `fireball`. A longer url would look like `/dnd-5e/spells/fireball`.
- `ownerID` - the owner of this content, if created by a player. A url for this would look similar to `/dnd-5e/spells/waals/fireball`.
- `originID` - the id of the content that this content was cloned from, if any. Null if original.
- `contentType` - the type of content this is. For example, spell or action.
- `moduleID` - the module this content belongs to. Null if player-created.
- `isPurchasable` - boolean. If true, this cannot be viewed in-depth unless the current player owns the module. 
- `fields` - a dictionary of fields and their values, as defined by ContentType `fields`.
- `isPublic` - boolean. True if anyone can view. Default false.
- `sharedWith` - a list of user ids this content is visible to. 

## AgnosticContentTypes
A system-agnostic means of categorizing content, such as when someone is attempting to search or perusing through their created content. 
- `name` - the name of the agnostic content type
- `key` - the public-facing key used in urls, such as `spells`. This may be overridden by the contentType. 
- `description` - a description of the agnostic content type and perhaps examples of what it should cover. 

## ContentTypes
A descriptor of a specific type of content, such as what goes into a spell or an action. 
- `name` - the name of the content type
- `key` - the public-facing key used in urls, such as `spells`. A longer url would look similar to `/dnd-5e/spells`.
- `agnosticContentTypeID` - an id of the agnosticContentType, if any, to allow for grouping of similar content
- `description` - a description of the content type and what it is supposed to do
- `gamesystemID` - the id of the gamesystem this belongs to
- `fields` - a dictionary containing fields used to describe the particular type of content. 
- `layout` - an array of dictionaries indicating how content of this type should be rendered. 

## LayoutItems
An item describing a generic component that may be used in a layout, including what variables and styling it should be given. 
- `name` - the name of the layout item as displayed for use.
- `component` - the component key indicating what component this uses
- `variables` - an array of dictionaries describing fields that can be filled in. Includes the name of the variable, a brief description, the required type, and a default value. 
- `stylingTags` - an array of fields that may be given additional styling

## ContentTypeFields 
A possible means of storing field information regarding the contentType fields. **Do we want this?**

## Entities
Content used in games that may be edited, such as characters, treasure chests, carts, and so on. They can be cloned as well.
- `name` - the name of the entity.  
- `gamesystemID` - the id of the gamesystem this entity belongs to
- `agnosticEntityType` - the system agnostic entity type this is, such as `character` or `npc` in a system-agnostic sense.
- `entityTypeID` - the type of entity this is, such as `character` or `npc`, for a specific game. 
- `entityLayoutID` - the layout used 
- `layout` - the entity layout if using a custom, non-saved layout.
- `data` - a dictionary of keys linking up with the fields defined in the associated entity type containing the data for the entity. 
- `moduleID` - the module this entity belongs to. Null if player-created outside of a gamesystem.
- `isPurchasable` - boolean. If true, the entity may not be viewed in-depth unless the module is owned by the player
- `sharedWith` - an array of ids that this entity is shared with. Players this is shared with may view it freely. 
- `campaignID` - the id of the campaign this entity is currently a part of. Players in the same game with correct permissions may view or edit this entity out of game. Null if a module entity.
- `permissions` - a collection of player ids and the level of access they have. Null if a module entity.

## AgnosticEntityTypes
System agnostic entity types that allow for linking entity types together across different games, such as characters from D&D 5e and Pathfinder, for easier organization
- `name` - the name of the entity type, such as `Character`
- `key` - the public-facing key used in urls. For example, `/user/waals/characters/`
- `description` - a description of what this entity type is. May be overwritten by the entity type description. 

## EntityTypes
System-specific entity types for describing what this type of entity should possess in-game. Entities may be converted from one type to another (npc -> character) but there may be a loss of data. 
- `name` - the name of the entity type
- `key` - the public-facing key used in urls for gamesystem specific entities. For example, `/user/waals/dnd-5e/player-characters`.
- `gamesystemID` - the id of the gamesystem that this entity belongs to. 
- `fields` - a dictionary of fields used to describe the information this entity will have. 
- `defaultEntityLayoutID` - the default layout used for rendering this entity type
- `supersetOf` - an array of entityTypeIDs for this gamesystem which indicate which entityTypes have some or all of the fields of this current entityType for conversion purposes
- `subsetOf` - an array of entityTypeIds for this gamesystem which indicate which entityTypes this entityType may be converted up to without issue

## EntityLayouts
Layout information for an entity type for a specific game. In practice this can be different character sheets, from custom sheets to accessible sheets. 
- `name` - the name of the entity layout
- `description` - a brief description of the layout, if any. 
- `entityTypeID` - the id of the entity type this layout belongs to.
- `layout` - an array of dictionaries describing how the fields of this entity type should be displayed. 

## Assets
All non-text content used in games, such as images, music, maps, and so on. All uploaded content owned by players is used to calculate their total storage usage. 
- `name` - the name of the asset. By default it is the uploaded filename
- `assetType` - the type of asset. Includes images, audio, etc.
- `filename` - the name of the file
- `ownerID` - the id of the user who owns the file
- `sizeInBytes` - the size of the file in bytes

## Users
- `displayName` - the name users display to the public
- `firstName` - the user's first name
- `lastName` - the user's last name
- `storageUsedInBytes` - the total amount of storage used by a user's assets in bytes. 

## Themes
Themes are admin-created stylesheets that will be applied to content, entities, and campaigns for a gamesystem. 
- `name` - the name of the theme
- `description` - a description of the theme
- `primaryColor` - the primary theme color
- `secondaryColor` - the secondary theme color
- `tertiaryColor` - the tertiary theme color
- `backgroundColor` - the background theme color
- `rawSCSS` - the raw SCSS supplied by the user. It will be compiled down to CSS using the color variables.
- `themeLocation` - the location of the compiled CSS theme

# Non-Database Structures
Definitions of structures that exist but aren't tables in the database

## Layout
A single layout item for use in layouts arrays
- `layoutItemID` - the type of layout item to use. 
- `variableValues` - an array of static strings or references to variables. 
- `sizing` - a dictionary containing numeric values for `xs`, `sm`, `md`, `lg`, `xl` used in bootstrap. Any or all of these may be left blank. 
- `styling` - a dictionary of strings referencing stylingTags in the layoutItem table. 
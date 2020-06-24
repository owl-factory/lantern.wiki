# Common Fields
Fields inherited by all tables
- `isActive` - boolean. If true, this is marked as a currently active entry and visible to the public. Default true.
- `createdBy` - the id of the admin to create the entry
- `editedBy` - the id of the admin to edit the entry
- `createdAt` - the datetime the entry was first created
- `editedAt` - the datetime the entry was last edited
- `deletedAt` - the datetime the entry deleted

# Gamesystems
The umbrella entry for a gamesystem, such as D&D 5e
- `name` - the public-facing name for the game system (for example, `Dungeons and Dragons 5e`).
- `key` - the public-facing key used for urls. For example, `dnd-5e`. 
- `description` - a description of the gamesystem for anyone reading about it
- `ownerID` - the owner of the gamesystem. Null if created in the admin section
- `modules` - an array of module ids that compose the gamesystem. For example, the SRB, Lost Mines of Phandelver, Xanathar's, etc.
- `defaultModule` - the default module that contains resources for players who own this gamesystem. For example, the SRB in 5e. 
- `contentTypes` - a collection of the different content types used by the gamesystem. For example, spells, languages, items, etc.
- `isPublished` - boolean. If true, this is available to view by players. Default false.
- `isPurchasable` - boolean. If true, certain information is viewable but not usable in-game unless the GM or current player has bought the module.

# Modules
A single module of rules and content for a single gamesystem, such as the SRB, Lost Mines of Phandelver, or Xanathar's Guide. 
- `name` - the publicly displayed name for the module. For example, `Lost Mines of Phandelver`.
- `key` - the public-facing key used for urls. For example, `lost-mines`. 
- `description` - the public facing description used for informing players what is in the module
- `gamesystemID - the id of the gamesystem this module is a part of
- `ownerID` - the owner of the module if custom created. Null if created in the admin section
- `isPublished` - boolean. If true, this is available to view by players. Default false.
- `isPurchasable` - boolean. If true, certain information is viewable but not usable in-game unless the GM or current players has bought the module. 

# Campaigns
All of the content used in and for a campaign. Campaigns are usually created from scratch and will start blank, but campaigns may be included as part of a module and may be cloned to a new campaign, coming pre-installed with all of the NPCs, maps, and other resources and content used. 
- `name` - the name of the campaign. For example, `The Endless Sea - Balance`.
- `ownerID` - the id of the creator of the campaign. 
- `isPlayable` - boolean. True if this is created by a player. False if this is a pre-made campaign, such as Lost Mines of Phandelver. 
- `players` - an array of player ids of who is allowed to view and enter into this campaign
- `gms` - an array of player ids of who is given GM privileges in this campaign. 
- 

# Content
Content used in a module for a gamesystem. These can be cloned. 
- `name` - the name of the content
- `key` - the public-facing key used in urls, such as `fireball`. A longer url would look like `/dnd-5e/spells/fireball`.
- `ownerID` - the owner of this content, if created by a player. A url for this would look similar to `/dnd-5e/spells/waals/fireball`.
- `contentType` - the type of content this is. For example, spell or action.
- `modules` - an array of modules that this belongs to, such as Lost Mines of Phandelver and SRB. 
- `fields` - a dictionary of fields and their values, as defined by ContentType `fields`.

# ContentTypes
A descriptor of a specific type of content, such as what goes into a spell or an action. 
- `name` - the name of the content type
- `key` - the public-facing key used in urls, such as `spells`. A longer url would look similar to `/dnd-5e/spells`.
- `description` - a description of the content type and what it is supposed to do
- `gamesystemID` - the id of the gamesystem this belongs to
- `fields` - a dictionary containing fields used to describe the particular type of content. 
- `display` - an array of dictionaries indicating how content of this type should be rendered. 

# ContentTypeFields 
A possible means of storing field information regarding the contentType fields. **Do we want this?**

# Entities
Content used in games that may be edited, such as characters, treasures, and so on. 

# Assets
All non-text content used in games, such as images, music, maps, and so on. All uploaded content owned by players is used to calculate their total storage usage. 
- `name` - the name of the asset. By default it is the uploaded filename
- `assetType` - the type of asset. Includes images, audio, etc.

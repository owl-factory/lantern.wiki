# Phase One
Phase one boils down to the core features that are required for someone to use only our toolkit and be able to play a successful tabletop roleplaying game, with the benchmark being set for D&D with our group of friends. 

## Administration & Data Entry Section
A section of the site devoted solely to specific, pre-approved used who act as data entry and management for the whole of the webapp. The functionality of this site is limited to those who have both approval as administrators as well as the specific permissions of that area of the webapp. For example, data entry accounts will not be able to affect users. 

Data entry may further be limited in that those creating stuff would be limited to the items they create or that their group creates. 

### Game System Entry and Management

### Module Entry and Management

### User Management

### Group Management

## Security
Both the administration section and the player sections will require a heavy amount of security to prevent the viewing and editing of data.

### Group Security
Groups would be a collection of users with specific permissions. One example of a group would be "Data Entry", which when assigned to users grants them the ability to view and edit game systems, modules, and content. A "Full Access" group would give full permissions to everything, and would save on difficulties of creating exact permissions for each user. 


## Comprehensive Markdown WYSIWYG Editor

## User Library
A user will have access to their library of content that they'll be able to look through delineated by game systems, then modules (which will include custom content). 

## User Asset Management
### Easy Organization
### Tokenize
Users will be able to take image assets that they own or have access to and create a token of it. The tokenizing process will open up the image and give the user control to select the square area that they wish to capture into a token, additionally selecting the shape (square, circular, oval) and the sort of border (color, shape). The token will then be exported out into a new image. Additionally, Token configurations for shape and border settings should be savable. 

## Virtual Tabletop
### Peer-to-Peer Server
### Dice Rolling
### Maps



# Phase Two
Phase two is more tooling to make the life of a GM or player easier. 

## Virtual Tabletop
### Entity Interaction
People who have certain access to an entity may trade, buy, or sell items between one another by dragging and dropping that item from one sheet to another.

* Buying and selling goods from traders
* Giving items to another player
* Looting a chest

### Sandbox
A single user variation of a 

## Sprite-based Token Creator
The sprite-based token creator is envisioned as a two-part system that creates both a set of sprites for representing characters within the game board as well as a non-pixel art 3/4 headshot of that character. The inspiration is taken from the RPG Maker's own character creator, but with a higher degree of flexibility in sizes, appearance, ancestry, and more while additionally streamlining the process of taking that token and profile and place it into a game.

Three to five sprites will be rendered, depending on the format of sprites that we go with. In all cases, a collapsed, unconscious sprite will be created. The two formats are RPG-style, where a character faces in one of the four cardinal directions; and Fire Emblem-style, where a character faces in the four diagonals: front-left, front-right, back-left, and back-right. The two back options are optional.

The tiles will be 64x64 squares. 

### Component-based Sprites
Component-based sprites take individual pieces of clothing and breaks them up into component parts. A dress would become a skirt, a top, and a right and left sleeve, for example. Additional pieces may be overlaid for increasing complexity of clothing while maintaining character freedom. 

Component-based sprites will allow for players to have a higher degree of freedom over their characters. It will allow for the creation of standardized outfits by admins and players. It will allow for minimizing work done by artists to create unique clothing while providing clothing for various sizes of people. It will allow for the future implementation of slight animations such as as an idle 'breathing' animation or perhaps walking. It will allow for  characters with disabilities, such as missing or prosthetic limbs or eyes. 

### Sizing
Sprites will have different sizes that they can use. The three primary sizes are small, normal, and large. Normal sprites will be the common size for most ancestries, such as humans and elves. Short may be used for smaller creatures, like goblins, children, hobbits, and so on. The large option may be used for those of larger ancestry, such as ogres, minotaur, and so on. 

### Tile Overlap
Sprites, particularly larger sprites and those with bulky clothes, may overflow out of their tile and particularly over the top, such as if a centaur wished to wear a top hat. This is to be expected and will be allowed up to a certain degree, the specifics of which have yet to be decided. Any part of a character that goes over the top bound of their tile will cover up part or all of the icon behind it. Mousing over the covered icon will make the overlapping sprite partially translucent. Furthermore, an icon that overlaps will only be selectable from the tile it is currently occupying; attempting to pick up a centaur by their hat from the above tile will not work. 

### Easily Swappable Icons
Icons should be easily swappable for characters, and a character can have several sets of icons allotted to them at once. The player may be able to switch between them at will should they desire without the need for a DM. This will allow for more player control over their character's appearance, allowing for in-game depictions of disguises, injured states (should the player desire), armored or unarmored characters, to list a few ideas. 

### Auto Generation
Certain kinds of Content Type will allow for the creation of a new NPC from scratch. These NPC Archetypes will allow for the automatic creation of varied looking icons based off of a selection of pre-defined outfits and appearances. Generic characters who otherwise would be faceless will be given unique appearances of hair, color, gender, and clothing to fit their archetype.

This will initially allow for only humanoid characters, but future additions may allow for other creatures, such as changing the scales, teeth, color, and spikes of a dragon.

## Map Maker
The map-maker system will be system split into two parts: a grid-based

## D&D Beyond Character Sheet Import
Allow for users to easily import their D&D Beyond character sheet into Reroll without any overhead. 

## API
Create an API for users to access their character sheet, content, and other entities.

### Avrae Connection
Communicate with the devs and implement an API connection with the Avrae Discord bot for getting characters to the bot. 

## Store
A store for officially published content, content that may be sold, and community content
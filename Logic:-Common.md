# Common Logic
Common logic is that which shall be used throughout the site, unless otherwise defined or overwritten elsewhere. 

## Creating, Editing, Deleting Logging
All three of creating, editing, and deleting of data will indicate information regarding the last person to do so and when. On creation, the fields `createdAt` and `createdBy` are both set. For users, the `createdBy` field should either be null or the id of the just-created user. 

In a similar vein, `editedAt` and `editedBy` are both set whenever someone saves. On creation, these will match `createdAt` and `createdBy`. Future edits will result in these fields being changed each time. 

For deletion, `deletedAt` and `deletedBy` are set whenever something is soft deleted (see Deleting entry). If something is undeleted, then both fields are cleared and replaced with null values.

## Deleting
As a rule, almost nothing should be hard deleted. People and players will make mistakes and may accidentally lose an entire campaign to a misclick, or a hack or disgruntled player may attempt to cause problems by removing a character sheet, or perhaps an issue with the code causes a deletion. 

To prevent issues with accidentally losing lots of data, all deletes will be soft deleted by populating their `deletedAt` field. This will prevent them from being pulled nearly anywhere in the web app, with certain exceptions for reviewing deleted content in the user's page or on the admin section. 

To prevent soft deleted data from clogging up the database, soft deleted data will be hard deleted thirty days following it's soft deletion. 
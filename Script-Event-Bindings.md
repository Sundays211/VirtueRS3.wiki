VirtueRS3 uses a script system for content. Scripts can be triggered by the following events:

+ EventType.OPLOC1 - Called when a player selects option one on a scene location. Triggered by the location ID specified
+ EventType.OPLOC2 - Called when a player selects option two on a scene location. Triggered by the location ID specified
+ EventType.OPLOC3 - Called when a player selects option three on a scene location. Triggered by the location ID specified
+ EventType.OPLOC4 - Called when a player selects option four on a scene location. Triggered by the location ID specified
+ EventType.OPLOC5 - Called when a player selects option five on a scene location. Triggered by the location ID specified
+ EventType.OPLOCU - Called when a player uses a backpack item on a scene location. Triggered by the location ID specified
+ EventType.OPNPC1 - Called when a player selects option one on an NPC. Triggered by the NPC ID specified
+ EventType.OPNPC2 - Called when a player selects option two on an NPC. Triggered by the NPC ID specified
+ EventType.OPNPC3 - Called when a player selects option three on an NPC. Triggered by the NPC ID specified
+ EventType.OPNPC4 - Called when a player selects option four on an NPC. Triggered by the NPC ID specified
+ EventType.OPNPC5 - Called when a player selects option five on an NPC. Triggered by the NPC ID specified
+ EventType.OPNPCU - Called when a player uses a backpack item on an NPC. Triggered by the NPC ID specified
+ EventType.OPHELD1 - Called when a player selects option one on an item held in their backpack. Triggered by the item ID specified
+ EventType.OPHELD2 - Called when a player selects option two on an item held in their backpack. Triggered by the item ID specified
+ EventType.OPHELD3 - Called when a player selects option three on an item held in their backpack. Triggered by the item ID specified
+ EventType.OPHELD4 - Called when a player selects option four on an item held in their backpack. Triggered by the item ID specified
+ EventType.OPHELD5 - Called when a player selects option five on an item held in their backpack. Triggered by the item ID specified
+ EventType.OPHELDU - Called when a player uses an item held in their backpack with another item in their backpack. Triggered by the item ID of the item used *on* (I.E. if the player selected item 1 and then clicked item 2, the event would be triggered by item 2)
_List may be updated with new API's. Feel free to post below and we'll update this._

**api methods:**

```
api.sendMessage(player, message); - Sends a game message to the specified player

api.sendConsoleMessage(player, message); - Sends a console message to the specified player

api.getName(player); - Returns the display name of the specified player

api.openCentralWidget(player, widgetID, alwaysOpen); - Opens the specifed widget in the central widget slot

api.openWidget(player, parentID, parentSlot, alwaysOpen); - Opens the specified widget in the specified slot

api.closeCentralWidgets(player); - Closes all widgets that the player has open, except those which are specified as "alwaysOpen".

api.addCarriedItem(player, itemID, amount); - Adds the specified item to the player's backpack (or coin pouch, if money).

api.delCarriedItem(player, itemID, amount); - Removes the specified item from the player's backpack.

api.delCarriedItem(player, itemID, amount, slot); - Removes the specified item from the player's backpack from the specified prefered slot.

api.carriedItemTotal(player, itemID); - Returns the number of the specified items that the player is carrying

api.runAnimation(entity, animation); - Runs the specified animation for the entity. 

api.stopAnimation(entity); - Clears the animation that is currently running.

api.setSpotAnim(entity, slot, id); - Queues the specified spot (graphics) for the entity. The "slot" should be between 0 and 4.
```

**NOTE:** In some older servers, "varp" was known as "config", "varbit" was known as "configByFile", and "varc" was known as "globalConfig".

```
api.runClientScript(player, scriptID, params); - Runs the specified script on the player's client.

api.getVarp(player, varpID); - Returns the value of the specified player variable (varp).

api.setVarp(player, varpID, value); - Sets the value of the specified player variable (varp).

api.incrementVarp(player, varpID, amount); - Increases the value of the specified varp by the 
amount specified. Providing a negative amount will decrease the value.

api.getVarBit(player, varBitID); - Returns the value of the specified varBit.

api.setVarBit(player, varBitID, value);  - Sets the value of the specified varBit.

api.incrementVarBit(player, varBitID, amount); - Increases the value of the specified varBit by the amount specified. Providing a negative amount will decrease the value.

api.setVarc(player, varcID, value); - Sets the value of the specified client variable (varc). Note that this method accepts either a number or a string as the "value".

api.getVarClanSetting(player, id); - Returns the value of the specified clan setting variable, or -1 if the variable does not exits.

api.getCurrentLevel(player, skill); - Returns the player's current level in the specified skill. This is the level that can be lowered/raised with skill boosts.

api.getBaseLevel(player, skill); - Returns the player's base level in the specified skill. This level cannot be boosted, and is based on the player's current experience in the skill.

api.addExperience(player, skill, xp, boostable); - Adds xp in the specified skill. If boostable is true, bonus xp will be added if available (should be "true" for most activities). If false, only the amount specified will be added without boosts (eg for xp lamps, quest rewards, etc).
```
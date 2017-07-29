* ~Messages/chat module - for sending broadcasts, game messages, etc~
* ~Check & fix pathfinder~
* Check animation system - it could be delaying players longer than it should. Also check the "walkable" logic
* ~Fix ` Tried to load var_player 3484 which does not exist!` errors on login~
* Rewrite `toolbelt.js` to avoid long functions
* Migrate bank functionality into the script system
* Migrate some hard-coded equipment functionality into the script system
* Investigate using commonjs to "require" engine APIs
* ~Use Javascript promises to simplify the dialog system~
* ~Add non-engine method to set & get variables (e.g. A module which exports only one function to get/set a var)~
* Remove `CombatMode` Java enum & replace with checks on the combat mode varbit
* Move some engine logic into scripts (e.g. dialogs, overlay widgets, givexp, etc)
* Separate ScriptAPI into different APIs
* Caching for tiles/coords (eg `CoordGrid.create()` which only instantiates a new CoordGrid if one doesn't already exist)
* Remove the old `TemporaryLocations` code
* Add support for different movement speeds (crawl, run) for NPCs
* Fix diagonal clipping (often, players & NPCs can walk diagonally through the edges of walls)
* ~Stop cascading map loads (after fixing the movement & clipping system, it looks like cascading map loads has popped up again...)~
* Allow parsing of object spawns
* Support for NPCs with larger roam ranges (e.g. penguins, implings)
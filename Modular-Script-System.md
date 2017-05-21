The new modular script system uses CommonJS to explicitly require other scripts, rather than depending on shared global variables (which could be accidentally overwritten in other scripts).

## Modules
A module is a set of related scripts which are contained within the same folder (and possibly its subfolders). All modules are defined in the `global-bootstrap.js` file in the top `scripts` directory, which the game engine uses to determine which scripts to load/reload. 

### Creating new modules
To create a new module, you need to make an `index.js` file in a folder which contains an `init` method (see any existing module for an example of how to do this). You then need to register the module by adding its folder name to the `getAllModules()` function in `global-bootstrap.js`.

### Loading & reloading modules
Modules are automatically loaded when the server starts, as long as they have been registered in the `getAllModules()` function. You can use the `scripts` command in-game (so long as you have an admin account) to refresh all scripts without needing to restart the server. Alternatively, you can use `reload <module_name>` (e.g. `reload skill/herblore`) to reload a particular module only.

# Core modules
Rather than interacting directly with the game engine, there are a series of "core" modules which provide a wrapper around common engine functionality. This is done so we can change the game engine without having any impact on existing scripts and so we can add hooks into particular commands if desired (e.g. the `giveXp` command). These are the main core modules & their purpose:

* `/core/widget` - Functions for opening, closing, and modifying widgets (e.g. setting text, hiding components, etc)
* `/core/config` - Functions for retrieving configuration (enums, structs, object names, etc)
* `/core/anim` - Functions for running animations and setting entity spots
* `/core/dialog` - Functions relating to dialogs (multi-choice, confirmation, info boxes, input handlers, etc)
* `/core/inv` - Inventory-related functions. In particular, the ability to give & take items from a player or to find out how many of an item the player holds
* `/skill/logic/stat` - Functions relating to stats/skills (finding out a player's level and giving them xp)
* `/core/util` - Miscellaneous functions which don't fit into any other category
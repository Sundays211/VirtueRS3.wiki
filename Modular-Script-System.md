The new modular script system uses CommonJS to explicitly require other scripts, rather than depending on shared global variables (which could be accidentally overwritten in other scripts).

## Modules
A module is a set of related scripts which are contained within the same folder (and possibly its subfolders). All modules are defined in the `global-bootstrap.js` file in the top `scripts` directory, and the game engine uses this list to determine which scripts to load/reload. 

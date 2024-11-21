Basic usage of the OctoberPeaks client (updated for `OctoberPeaks-1.0-pre4` but should apply to other versions, just with a different name).

## Usage

* Single-player:  `java -jar OctoberPeaks-1.0-pre4.jar --single`
  * Client can be found here:  https://github.com/jmdisher/OctoberPeaks/releases/tag/v1.0-pre4
  * NOTE:  Even single-player is technically running a multi-player server (which others can join) on port 5678
* Multi-player:  `java -jar OctoberPeaks-1.0-pre4.jar --multi USER_NAME HOSTNAME PORT`
  * `USER_NAME` can be anything, but must be unique in a single server instance (this allows you to reconnect as the same user)
  * `HOSTNAME` can be a name or IP while `PORT` is just the port number
  * Server can be found here:  https://github.com/jmdisher/OctoberProject/releases/tag/v1.1

## Controls

* look around using mouse
* arrow keys or WASD to move around (W forward, etc, as is common in games)
* space to jump (note that you can only jump if already on the ground)
* `I` to open/close inventory and crafting options
  * note that crafting options (top-left) are intentionally time-delayed but are faster in more sophisticated crafting stations
  * player inventory is top-right
  * the inventory on the ground is at the bottom
  * left-click on a crafting option to craft it once (shift-left-click to craft it continuously)
  * right-click on inventory item to transfer one of that item (shift-left-click to transfer as many as possible)
* `Esc` will close any open windows or release mouse if none open (`Esc` again to re-capture the mouse)
* left-click to break block (hold down to finish breaking)
* left-click on another entity (player or creature) to attack it
* right-click in empty space to place selected block
* right-click on a crafting station to open its inventory and crafting interface
  * if the block requires fuel (like a furnace), press `F` to toggle between the inventory and fuel inventory
* right-click on a creature to use the item on it (currently only works with wheat used on cows to put them into "love mode")
* right-click on a block to use the selected item on it, where applicable (bucket on water, full bucket on air, fertilizer on crops, etc)
* numbers `1` through `9` to select hotbar slot
  * when in inventory screen, click on an inventory item to select it in that hotbar slot


## Server Commands

Note that both the server and the stand-alone client running in single-player mode both listen to the [common server commands](https://github.com/jmdisher/OctoberProject/wiki/Server-Commands) in the console where they were launched.
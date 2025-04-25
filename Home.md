Basic usage of the OctoberPeaks client (updated for `OctoberPeaks-1.3` but should apply to other versions, just with a different name).

## Double-click Usage

When launching the client by double-clicking on its executable or jar, directly, this will start up into a mode where you can set preferences, key bindings, and decide which world or server to use.

In this mode, **create a new single-player world** by clicking in the box next to "Create New", typing the world name, then clicking the button.  In the future, this world will show up in the list on this page and clicking on it will join the world.

When **connecting to a multi-player server**, the process is similar:  Click the box next to "Connect" and type in the IP or hostname and its port delimited by colon (like `127.0.0.1:9999`).  Then, clicking the button will begin the connection to this server.  In the future, this server will show up in the list of this page and clicking it will join the server.

Note that you will want to set the "Client Name" (defaults to `PLACEHOLDER`) in the "Game Options" screen before connecting to a multi-player server.


## Command-line Usage

* Single-player:  `java -jar OctoberPeaks-1.3.jar --single`
  * Client can be found here:  https://github.com/jmdisher/OctoberPeaks/releases/tag/v1.3
  * NOTE:  Even single-player is technically running a multi-player server (which others can join) on port 5678
* Multi-player:  `java -jar OctoberPeaks-1.3.jar --multi USER_NAME HOSTNAME PORT`
  * `USER_NAME` can be anything, but must be unique in a single server instance (this allows you to reconnect as the same user)
  * `HOSTNAME` can be a name or IP while `PORT` is just the port number
  * Server can be found here:  https://github.com/jmdisher/OctoberProject/releases/tag/v1.5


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
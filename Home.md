Basic usage of the OctoberPeaks client (updated for [OctoberPeaks-1.14.1](https://github.com/jmdisher/OctoberPeaks/releases/tag/v1.14.1) but should apply to other versions).

<img width="1269" height="956" alt="image" src="https://github.com/user-attachments/assets/5cc24a1f-9a8c-42e1-af19-9249480cf063" />

A new world in OctoberPeaks.


## Using the client

<img width="721" height="769" alt="image" src="https://github.com/user-attachments/assets/ff84cb0e-f4a9-4b2b-9492-9bfa96912712" />

Double-clicking the native launcher or JAR will be up this splash screen.  From here, navigation is pretty obvious but there are some details worth highlighting.


## Creating a new single player world

<img width="793" height="501" alt="image" src="https://github.com/user-attachments/assets/aedb598d-799a-4026-aa80-326fea4043ec" />

Navigating through `Single Player` and then `Create New World` will bring up this screen.  The only thing strictly required here is a world name.  Option details:

* `World Generator` - `Basic` is the default world generator used for standard survival games.  `Flat` generates a fully contrived flat world which is only useful for testing.  This cannot be changed once set.
* `Player Mode` - `Survival` means that the player needs to worry about food, breath, health, and actually collecting real items for crafting and usage.  `Creative` means that the player has whatever items they want (infinite inventory) and they don't need to worry about food, breath, or health.  Additionally, `creative` mode players are the only ones who are allowed to enable flight mode.  This can be changed, per-user, using the `SET_MODE` operator console option.
* `Difficulty` - `Hostile` means that hostile creatures will be able to spawn in the world.  `Peaceful` will prevent hostile mobs from spawning and will despawn any which currently exist.  This can be changed, for the world, using the `SET_DIFFICULTY` operator console option.
* `Seed  Override` - This can be given text to set the seed used for the world's random generation.  If a 32-bit signed integer is given, it will be directly taken, whereas anything else will be hashed into said number.
* `World Name` - Is self-explanatory but there are some character restrictions.


## Creating a new server entry

<img width="793" height="501" alt="image" src="https://github.com/user-attachments/assets/d89bfc5e-1571-431f-8111-38a1de93198c" />

Navigating through `Multi-Player` and then `Add New Server` will bring up this screen.  The server IP and port must be specified in the form `IP:port` as shown in this example.  After that, click `Test Connection`.  If the box which appears above turns green, then you can click `Save Tested Connection` to add this server to your server list.


## Game Options

<img width="793" height="458" alt="image" src="https://github.com/user-attachments/assets/a851d8b1-9f06-4585-bb24-eba4aace8487" />

The games options menu includes these options:

* `Toggle Display` - This allows switching between windowed and full screen mode.
* `View Distance` - Pressing the `-` or `+` buttons will change this distance.  This applies in all directions as the OctoberProject world has no height limit.  A single cuboid is a 32x32x32 cube of blocks.  Note that these only respond if currently loaded into a world.
* `Screen Brightness` - Will increase brightness but can cause the colours to lose subtler shading.
* `Multiplayer Name` - The name you will use when connecting to multi-player servers.  Note that this should be changed if using multi-player since this name identifies your user and a server cannot have duplicates.


## Server Commands

Note that both the server and the stand-alone client running in single-player mode both listen to the [common server commands](https://github.com/jmdisher/OctoberProject/wiki/Server-Commands) in the console where they were launched.
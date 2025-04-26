After the main work under the [OctoberProject roadmap](https://github.com/jmdisher/OctoberProject/wiki/Roadmap) concluded with OctoberPeaks 1.0, future plans make more sense being driven from here.

The 1.x OctoberPeaks releases exist as a way to de-scope [OctoberPeaks 2.0](https://github.com/jmdisher/OctoberPeaks/wiki/Roadmap-(2.0)).  This means that this roadmap will be updated as plans are made to peal away requirements for 2.0.


### OctoberPeaks 1.4

This will be based on OctoberProject 1.6.  Key changes:

* sky light multiplier should consider more than just 1 block, making the appearance softer
* additional logic block types and more fleshed out logic mechanics (likely a diode, transistor, and some kind of "inventory sensor" - probably hopper control, too)
* improve client-side management interfaces (delete worlds/servers, better feedback on UI meaning)
* introduce a hoe and require plants to be on tilled ground (potentially creating more interesting hydration and fertilization mechanics).  The only reason this wasn't part of the original game is because it didn't fit into OctoberPlains' UI.
* improve entity movement so things like falling don't feel so glitchy while also adding running/sneaking modes


### OctoberPeaks 1.3

Release:  https://github.com/jmdisher/OctoberPeaks/releases/tag/v1.3

This will be based on OctoberProject 1.5.  Key changes:

* client-side preferences
* interactive interface for world and multi-player selection (not just command-line)
* allow for other client-side view volumes above 3x3x3
* improvements to client-side lighting performance


### OctoberPeaks 1.2

Release:  https://github.com/jmdisher/OctoberPeaks/releases/tag/v1.2

This will be based on OctoberProject 1.4.  Key changes:

* lava should damage entities and destroy items
* world-gen changes:  basic caves, grass
* fire (should damage entities, destroy items, and spread)
* connected "multi-block" items such as double-doors
* fix liquid rendering at cuboid boundaries
* fix lighting in flowing lava blocks
* liquids should break certain blocks (drop as items)


### OctoberPeaks 1.1

Release:  https://github.com/jmdisher/OctoberPeaks/releases/tag/v1.1

This will be based on OctoberProject 1.3.  Key changes:

* lava and basalt (also in worldgen)
* AI tracking improvements and refactoring
* liquid flow rate
* liquid interactions
* declarative liquids and creatures
* random block drop behaviour


### OctoberPeaks 1.0

Release:  https://github.com/jmdisher/OctoberPeaks/releases/tag/v1.0

For reference, this was based on OctoberProject 1.2.1.
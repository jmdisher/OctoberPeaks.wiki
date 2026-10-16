The enchanting/infusion mechanic doesn't currently have a UI to show what the options are so this page describes them.

The content on this page was last updated for OctoberPeaks release [v1.14.1](https://github.com/jmdisher/OctoberPeaks/releases/tag/v1.14.1).


## Arrangement

<img width="1269" height="958" alt="image" src="https://github.com/user-attachments/assets/77f503a8-18ac-438f-a327-dbf73bf62527" />

The enchanting/infusion setup is a multi-block structure which must be arranged in a specific way:  Place the enchanting table in the centre and 4 pedestals around it, each 2 blocks away in each cardinal direction.

<img width="1266" height="952" alt="image" src="https://github.com/user-attachments/assets/5afa2b8f-23da-4dbe-9fcf-f6c896935e09" />

For enchanting or infusing, put the consumed items on the pedestals first, only putting the central item on the table last.  In all cases, if the operation is in progress, it will create particles around the table and pedestals.  This will continue until the craft completes, consuming all items, and dropping the output item on top of the table.


## Enchanting

Enchanting applies an enchantment property to a tool or weapon.  An enchantment can be applied multiple times to increase the enchantment level.

There are currently 3 enchantments defined (in `enchanting.tablist`):

* durability:  A higher level reduces the likelihood that a tool takes damage when being used
* weapon melee:  A higher level increases the damage a melee weapon does
* tool efficiency:  A higher level means that a tool does more damage to a block when harvesting it, meaning it harvests more quickly


### Enchanting Recipes

In all cases, place the tool on the enchanting table and the input items on the pedestals:

* durability:  2 stone, 2 iron ingot
* weapon melee:  1 diamond, 1 copper ingot, 2 iron ingot
* tool efficiency:  2 copper ingot, 2 iron ingot


## Infusion

Infusion works the same way as enchanting but is a crafting mechanic to create new items, as opposed to adding enchantment properties to existing ones.

There are currently 2 infusions defined (in `infusions.tablist`).


### Infusion Recipes

Each infusion recipe has a central item, a list of consumed items, and an output item.  The central item must be put on the enchantment table and the consumed items on the pedestals.

* Convert stone to portal stone:  consumes 2 stone, 2 iron ingot
* Convert diamond to portal orb:  consumes 2 copper ingot, 2 iron ingot

Prehistoric Spawns uses an advanced json spawn config that allows spawns to be added for virtually any biome, modded or vanilla.  It operates using a series of json entries that can be dynamically configured to add or alter spawns on a per creature basis.  Please note that due to the way 1.12 water mob spawning works, it is likely that sea creatures will not spawn correctly with this mod.

Every creature has an entry in the main list, containing an array of spawn packages that each define the following series of values:
* What weight this entry should have (determines how likely this creature is to spawn vs others)
* Minimum and maximum pack sizes for this entry
* What biomes this entry should be applied to
These spawn packages are defined in more detail in the following section...

## Spawn Packages
The following spawn package includes some of the default values generated for the allosaurus when the mod runs for the first time with Biomes O'Plenty installed.
```
{
    "biomes": [
          "minecraft:plains",
          "minecraft:mutated_plains",
          "minecraft:savanna",
          "minecraft:mutated_savanna",
          "minecraft:redwood_taiga",
          "biomesoplenty:brushland",
          "biomesoplenty:chaparral",
          "biomesoplenty:grassland",
          "biomesoplenty:grove",
          "biomesoplenty:lush_desert",
          "biomesoplenty:pasture",
          "biomesoplenty:prairie",
          "biomesoplenty:shrubland",
          "biomesoplenty:woodland"
     ],
     "spawnWeight": 6,
     "packMin": 1,
     "packMax": 3
}
```
This package adds allosaurus spawns to all listed biomes, with a spawn weight of 6, a minimum pack size of 1, and a maximum pack size of 3.
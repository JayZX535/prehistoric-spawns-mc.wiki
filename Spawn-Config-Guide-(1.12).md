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
This package adds allosaurus spawns to all listed biomes, with a spawn weight of 6, a minimum pack size of 1, and a maximum pack size of 3.  The spawn weight, pack minimum, and pack maximum are applied to _all_ biomes in the list-- so, adding new biomes in the same format to this list will apply the same values to them as well.  If you wish to apply a different weight, pack minimum, and/or pack maximum, however, you will need to create a different spawn package.
```
{
     "biomes": [
          "minecraft:taiga",
          "minecraft:savanna_rock",
          "minecraft:river",
          "biomesoplenty:lush_desert",
          "biomesoplenty:orchard",
          "biomesoplenty:outback"
     ],
     "spawnWeight": 2,
     "packMin": 1,
     "packMax": 2
}
```
This entry is also included in the default allosaurus spawn sets.  As you can see, it contains a different set of biomes, allowing allosaurus to spawn with a weight of 2, a minimum pack size of 1, and a maximum pack size of 2.  This means that allosaurus will spawn less frequently and in smaller packs in the biomes listed here than they will in the first entry.

In order to make sure your spawn entries are valid, please ensure that packMax is never less than packMin.

## Creature Spawn Sets
You can add as many entries to a creature as you like, and as many biomes to one entry as you prefer too, so long as they use proper json formatting.  The default allosaurus entry contains both of the above entries, giving it the following default creature entry.
```
"allosaurus": [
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
      },
      {
        "biomes": [
          "minecraft:taiga",
          "minecraft:savanna_rock",
          "minecraft:river",
          "biomesoplenty:lush_desert",
          "biomesoplenty:orchard",
          "biomesoplenty:outback"
        ],
        "spawnWeight": 2,
        "packMin": 1,
        "packMax": 2
      }
]
```
Creatures can also have only one entry, as the default ceratosaurus demonstrates.
```
"ceratosaurus": [
      {
        "biomes": [
          "minecraft:swampland",
          "minecraft:mutated_swampland",
          "minecraft:river",
          "biomesoplenty:bog",
          "biomesoplenty:land_of_lakes",
          "biomesoplenty:marsh",
          "biomesoplenty:quagmire",
          "biomesoplenty:sacred_springs",
          "biomesoplenty:wetland"
        ],
        "spawnWeight": 6,
        "packMin": 1,
        "packMax": 3
      }
]
```
Removing all entries from a creature's listing will prevent them from spawning entirely.  So, to prevent new platybelodon from spawning into your world, you could set their entry to the following:
```
"platybelodon": []
```
With this method, you can add prehistoric spawns to any biome, modded or vanilla, so long as you know its resource location ("modid:biome_name").  Remember that these spawn settings apply to newly generated chunks (and Minecraft's rare passive spawns feature)-- so if you have an existing world, most likely no dinosaurs will spawn into it unless you explore beyond where you've ventured before.  That is a function of Minecraft's spawn system, and not Prehistoric Spawns (as is the sea creature spawn bug, unfortunately).

Thank you so much for using Prehistoric Spawns!  I hope you enjoy your adventure back to the days of the dinosaurs-- have fun, stay safe, and most importantly, don't get eaten! :)
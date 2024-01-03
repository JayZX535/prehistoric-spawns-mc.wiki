# Frequently Asked Questions
## Where can I find the mod?
Prehistoric spawns is available via [Curseforge](https://www.curseforge.com/minecraft/mc-mods/prehistoric-spawns-a-fossils-and-archeology) and [Modrinth](https://modrinth.com/mod/prehistoric-spawns).

Distribution outside of the official download links is not allowed.  In order to use this mod in a pack, you will need to download it from the official Curseforge or Modrinth pages.  Curseforge and Modrinth are the _only_ legitimate places to download Prehistoric Spawns.  Any other sites claiming to host the mod are hosting an unofficial and illegal version of the mod that could contain malware or other dangerous content.

## Is this mod compatible with Aternos?
At this time Aternos does not appear to allow mod jars to be uploaded directly, therefore it is not compatible with Prehistoric Spawns.  This is something that must be changed on Aternos's end, not mine.

## Why aren't the dinosaurs spawning?
If you have edited "prehistoric-spawns.json" file, please try moving or deleting it.  The mod will regenerate default spawns that are known to produce visible results.  That will allow you to determine if the issue was with your spawn configuration or if it was caused by something else.

If you are using a preexisting world or map, dinosaurs most likely will not spawn.  Most passive mobs are generated at worldgen, so if you are in chunks that were generated before you added the mod, dinosaurs probably won't appear in them.  Venturing outside the area you have already generated should allow dinosaurs to spawn in new chunks.  If you're using a downloaded map, dinosaurs most likely won't spawn at all.  Unfortunately that's not an issue I can fix.

If you're entering new chunks and dinosaurs still aren't spawning, please make sure you don't have a mod installed that changes the way spawning works.  Custom Mob Spawner _will_ mess up Prehistoric Spawns spawns (and by extension, Mo'Creatures is likely incompatible).

## What about aquatic mobs?
Aquatic mobs are pretty broken in 1.12, and unfortunately I'm not aware of much on my end that I can do about it.  In a nutshell, aquatic mobs require code on the entity's side for when they generate.  F&A didn't include that code because their dinosaurs weren't designed to generate naturally, and as far as I'm aware, I can't do much about that without trying to directly modify their code, which I don't want to do.  Aquatic mob spawning in future Minecraft versions is a lot better, so I'm hoping this problem fixes itself when F&A updates.

## What about 1.16/future versions?
F&A has announced a planned update for 1.16.  As of writing this, that update isn't out yet, but when it is, I will look into updating Prehistoric Spawns as well (provided no internal spawn system is provided).

Similarly, if F&A updates to 1.18, I will consider another update.

## What about other dinosaur mods?
Possibly, especially pending 1.16.  Probably not for 1.12.
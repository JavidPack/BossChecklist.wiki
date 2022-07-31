For full explanation on adding your boss, refer to the [[1.4] Boss Log Entry Mod Call](https://github.com/JavidPack/BossChecklist/wiki/%5B1.4%5D-Boss-Log-Entry-Mod-Call) guide.

# FAQs for Mod Developers

### I'm trying to add loot to another mod's boss, but it's not showing up
> Make sure you are using the mod's internal name and internal NPC name. You can check a mods internal mod/NPC name by using the `Show Internal Names` DEBUG config for the boss log.

### My modded fragment isn't showing up on the map
> They way fragments are checked is that the item must be part of the AnyFragment recipe group. You can learn how to add items to recipe groups using [this linked guide](https://github.com/tModLoader/tModLoader/wiki/Intermediate-Recipes).

### My event NPCs aren't being displayed on my entry page
> NPCs are displayed with their respective banner. You can add a banner using ExampleMod's [npc](https://github.com/tModLoader/tModLoader/blob/4bb65940e7928af8b6bf8fee30f935d37683505c/ExampleMod/NPCs/Octopus.cs#L41), [banner item](https://github.com/tModLoader/tModLoader/blob/4bb65940e7928af8b6bf8fee30f935d37683505c/ExampleMod/Items/Banners/OctopusBanner.cs), and [banner tile](https://github.com/tModLoader/tModLoader/blob/4bb65940e7928af8b6bf8fee30f935d37683505c/ExampleMod/Tiles/MonsterBanner.cs) examples.

### How do I get my collectibles to be detected for the preview?
> Boss Checklist only displays Trophies, Masks, and Music Boxes. 

> **Trophies**: Your tile must be a ["TileObjectData.Style3x3Wall"] tile type. ([Example](https://github.com/tModLoader/tModLoader/blob/73958b1caf52f8be818baadf242f93e30c553276/ExampleMod/Tiles/BossTrophy.cs#L17))

> **Masks**: Your mask must be a VANITY helmet slot item.

> **Music Boxes**: Your music box and song must be properly registered, which you can look at [ExampleMod](https://github.com/tModLoader/tModLoader/blob/73958b1caf52f8be818baadf242f93e30c553276/ExampleMod/ExampleMod.cs#L79) to learn more about (be sure to check the entire mod class for references).
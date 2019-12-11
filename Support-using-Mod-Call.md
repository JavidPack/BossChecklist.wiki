If your mod has a boss, miniboss, or event that you would like to add to Boss Checklist's boss log, please use the appropriate mod call. There are a total of 14 arguments, some of them being optional. This guide will go through each argument needed in detail.

## 1.) Entry Type
The first argument needed is what type of entry you are submitting.
For bosses use **AddBoss** or **AddBossWithInfo**,
for mini-bosses use **AddMiniBoss** or **AddMiniBossWithInfo**, and
for events use **AddEvent** or **AddEventWithInfo**.

## 2.) Progression
Next, determine how what part of the game you boss should be fought at and how difficult is it to fight. Is it pre-hardmode? Post-Plantera? You can use these numbers as reference to vanilla boss progression:
```
KingSlime = 1f;
EyeOfCthulhu = 2f;
EaterOfWorlds = 3f;
QueenBee = 4f;
Skeletron = 5f;
WallOfFlesh = 6f;
TheTwins = 7f;
TheDestroyer = 8f;
SkeletronPrime = 9f;
Plantera = 10f;
Golem = 11f;
DukeFishron = 12f;
LunaticCultist = 13f;
Moonlord = 14f;
```

## 3.) Boss ID / List of IDs
Your boss's ID number(s) is needed. Use `ModContent.NPCType<>()` to submit your ID. If a boss has multiple segments, multiple transformations (into other NPCs), or you are submitting an event, use a List of integers.
```
List<int> IDList = new List<int>(){
	ModContent.NPCType<NPCs.ZombieWerewolf>(),
	ModContent.NPCType<NPCs.ZombieVampire>()
}
```

## 4.) Mod Instance
Fairly straight-forward. Since PostSetupContent is within the Mod Class, just use `this` for the argument.

## 5.) Boss Name / Translation
This will determine what your boss's name will be displayed as. If you have a translation key, submit it so your names will appear in the appropriate language.

## 6.) Downed Boolean
All bosses should have a downed boolean within you ModWorld class. This argument should be cast as a Func<bool> `(Func<bool>)(() => ModdedWorld.downedWolfBoss)` as this would need to be constantly checked, not just on submission.

## 7.) Spawn Items
Any items that spawn your boss will go into this next argument. Similar to Boss IDs, you can pass a single integer, or pass in a list of integers if your mod contains multiple spawning items.

## 8.) Collection
A list of items will be represented as collectibles. Examples include Trophies, Masks, and Music Boxes. Feel free to add any special item that all your bosses have their own version of.

## 9.) Loot
A list of items will be represented as loot. Anything that can be dropped from your boss should be included in this list. DO NOT include any items from the collection.

## 10.) Boss Log Display Texture _(optional)_
An image of your boss is automatically detected for the boss log. However, if the auto-generated image looks funny, is too big for the page, or just doesn't work at all, you may want to considering passing in your own png file. A string of the namespace path must be passed in. Ex. `"YOURMODNAME/NPCs/WolfBossLogReplacement"`.

## 11.) Spawn Info _(optional)_
You may want to provide additional info to how your boss naturally spawns or the conditions that have to be met in order to fight it. Don't be afraid to make it long and descriptive.

## 12.) Despawn Message _(optional)_
For even more feature support, consider making a despawn message for your boss when it defeats all players! This message only appears once a boss leaves after its killed all players.

## 13.) Availability _(optional)_
If you don't want to show a boss for whatever reason, make a Func<bool> of the conditions need to be met for this boss to be available.

## 14.) Head Texture Icon _(optional)_
Boss Checklist attempts to find your boss's head texture. Although this argument is mostly used for event icons, as events do not have "head" textures, you can also use this argument to change a bosses head to an alternate phase/transformation or adjust it if need be.

Here is a completed example of how to get your boss in the boss log:
```
bossTracker.AddBoss(
	"AddBoss",
	1.5f,
	ModContent.NPCType<NPCs.WolfBoss>(),
	this, // Mod
	"Big Bad Wolf",
	(Func<bool>)(() => ModdedWorld.downedWolfBoss),
	ModContent.NPCType<Items.WolfSpawner>(),
	new List<int> {ModContent.NPCType<Items.WolfTrophy>(), ModContent.NPCType<Items.WolfMask>()},
	new List<int> {ModContent.NPCType<Items.WolfItem>(), ModContent.NPCType<Items.WolfItem2>()},
	"ShepherdMod/NPCs/Bosses/WolfBoss/WolfBossTexture",
	"Sometimes spawns at midnight",
	"Big Bad Wolf has tainted the heros",
	(Func<bool>)(() => WorldGen.crimson),
	"ShepherdMod/NPCs/Bosses/WolfBoss/WolfBossHeadAlt"
}
```

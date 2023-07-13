DifficultRaids allows you to fully customize Raid waves using Datapacks.
This includes what raiders can spawn, what wave they spawn on, how many spawn per wave, and how many waves are in a Raid based on the Level difficulty.

Before jumping into the configuration options:
If you're unfamiliar with the basics of datapacks, please check out the [guide on the Minecraft wiki](https://minecraft.fandom.com/wiki/Tutorials/Creating_a_data_pack).
The rest of this page will focus on the DifficultRaids-specific JSON files, and assumes you know how to create and load datapacks into a Minecraft world already.

## Overall JSON Organization

Datapacks must be in a directory following this format: `data/id/raids/`, where `id` can be your datapack's ID, a mod ID, or `difficultraids`.
Creating datapacks in the `data/difficultraids/raids` folder vs some other path has a special meaning, which will be touched on later.

The names of the individual JSON files can be whatever you want. Ideally, you'd include the name of your mod/datapack and the Raid Difficulty, to make it easier for others to understand what each file contains, and for debugging, but it's entirely up to you.

Note: If multiple datapacks are loaded, and some files share the same path and JSON name, they will be merged on launch. Merging will cause the file loaded later to overwrite previously-loaded files. This can cause unexpected behavior, so unless you are intending to overwrite another datapack/mod's JSON file, please try to use a unique path for your JSON files.

Example: Say I'm creating a Datapack called "Better Difficult Raids". I would store my JSON edit files in `data/betterdifficultraids/raids/`. An example path for one JSON file could be `data/betterdifficultraids/raids/bdr_hero.json`.

## Creating a JSON

Here's an example of a JSON file:

```json
{
  "difficulty": "HERO",
  "values": [
    {
      "raider_type": "VINDICATOR",
      "wave_counts": [0, 2, 1, 1, 2, 3, 1, 2]
    },
    {
      "raider_type": "PILLAGER",
      "wave_counts": [0, 4, 3, 3, 4, 5, 5, 3]
    }
  ]
}
```
Let's go through each field and what's going on.

First, the `difficulty` field sets the target Raid Difficulty for any edits you make in this file. In the example above, the changes are targeting **Hero** Raids. Valid values are `HERO`, `LEGEND`, `MASTER` and `GRANDMASTER`, for each of the Raid Difficulties.

Next up is the `values` field. This is a list of *raider entry* objects, containing all the raider types you'd like to make changes for.
Each individual *raider entry* looks like this:
```json
{
      "raider_type": "PILLAGER",
      "wave_counts": [0, 4, 3, 3, 4, 5, 5, 3]
}
```
The `raider_type` field is the **Raider ID** that a raider is registered as. Be careful, this is **NOT THE REGISTRY ID**! As shown above, the correct entry for the field is `"PILLAGER"`, NOT `"minecraft:pillager"`.
A list of the raider types DifficultRaids has added implicitly [can be found here](https://github.com/Calculus-Master/DifficultRaids/blob/master/src/main/java/com/calculusmaster/difficultraids/raids/RaidEnemyRegistry.java).
For modders, this is the ID (the first parameter) you use when adding your mobs to Raids. The line of code looks similar to:
```java
Raid.RaiderType.create("PILLAGER", EntityType.PILLAGER, new int[]{0, 4, 3, 3, 4, 5, 5, 3});
```
For datapack/modpack authors, feel free to check out the DifficultRaids registry class linked above if the raider you're editing has been implicitly added, or look for the above line of code in the mod's GitHub source. If the mod is not open source, then you'll have to contact the mod author for this information.

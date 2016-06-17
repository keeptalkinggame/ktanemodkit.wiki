## Mods are not being loaded
During this early stage of mod support development, you will need to be using the `modsupport` branch on Steam.

## My modded objects aren't showing up in game
Check to see that your objects are being properly include in the `mod.bundle` AssetBundle. You need to tag each Prefab with the `mod.bundle` tag in order for it to be included. The console output of the asset bundling process will list which objects have been included and should warn you if any Prefabs outside the Examples folder do not have a tag set.
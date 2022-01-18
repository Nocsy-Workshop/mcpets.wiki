Here you can find a list of the common mistakes and how to fix them.

## Requirements not satisfied

Please make sure your server has ModelEngine r2.2.0 at least installed and a MythicMobs version that is compatible with ModelEngine.
That is the cause of several tickets, so please check this first.
If you want to use the custom flags, make sure you have WorldGuard and WorldEdit installed.

## My pet is removed instantly on spawn

This can be caused by several plugins or world configuration : 
- Make sure your world isn't on peaceful mode, as some pets are using agressive anchors.
- Make sure the region in which you spawn the pet allows animals/agressive mob spawning.

If the issue persists, try first to spawn the pet from MythicMobs by giving you an egg (/mm e get <mythicMobInternalName>).
If the pet doesn't spawn, then it's an issue with MythicMobs. So make sure to have a look at their wiki/support.

## My pet doesn't have its model applied

This is issue comes from ModelEngine. Usually it's because you're using the free demo version which only allows a limited amount of models : 
- Buy the premium version of ModelEngine if you're in that case

## My pet can't be named

Since ModelEngine r2.3.0, name tag can only be showed through "name tag bones".
Have a look at [their wiki](https://github.com/Ticxo/Model-Engine-Wiki/wiki/Making-your-first-model#name-tags) to know how to set them up on your models.
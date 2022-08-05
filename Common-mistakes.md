Here you can find a list of the common mistakes and how to fix them.

## Requirements not satisfied

Please make sure your server has ModelEngine r2.2.0 at least installed and a MythicMobs 5.0.0+ version that is compatible with ModelEngine.
That is the cause of several tickets, so please check this first.
If you want to use the custom flags, make sure you have WorldGuard and WorldEdit installed.

## My pet is removed instantly on spawn

This can be caused by several plugins or world configuration : 
- Make sure your world isn't on peaceful mode, as some pets are using agressive anchors.
- Make sure the region in which you spawn the pet allows animals/agressive mob spawning.
- Try first to spawn the pet from MythicMobs by giving you an egg (/mm e get <mythicMobInternalName>).
  - If the pet doesn't spawn still, get into "./plugins/MCPets/Pets/" and find the YAML config of your pet. Open it, and make sure the "MythicMobs" field corresponds to the MythicMob you're trying to invoke.

If the pet still doesn't spawn after this, then it's most likely an issue with MythicMobs. So make sure to have a look at their wiki/support.

## My pet looks like floating horse armors

You have to apply the Model Engine resource pack to your client. 

Fetch the resource pack into "./plugins/ModelEngine/", there is a "resource pack.zip". Take that file, put it into your "resource pack" folder in Minecraft (Escape menu, video settings, resource pack, then open resource pack folder).

## My pet has purple/black weird textures

This is an issue with your Model Engine resource pack. The textures are either missing or not where they are supposed to be.

Reload ModelEngine with "/meg reload". Fetch the resource pack into "./plugins/ModelEngine/", there is a "resource pack.zip". Take that file, put it into your "resource pack" folder in Minecraft (Escape menu, video settings, resource pack, then open resource pack folder).

## My pet looks like a normal minecraft mob without its model

You are most likely using a free demo version of ModelEngine.

The free demo version which only allows a limited amount of models : 
- **If you want to keep using the demo version :** remove some models that are working on your server in "./plugins/ModelEngine/blueprints" until you have less than 6 models in that folder.
- **Recommended solution :** buy the premium version of Model Engine.

## I am using ItemsAdder or another plugins to manage textures on my server, and I can't see the pet

Most likely you didn't import the file from Model Engine into your ItemsAdder resource pack, or partially or not correctly.

An easy fix is to take the folder "assets" into "./plugins/ModelEngine/resource pack/" and drop it where your "assets" folder is located in ItemsAdder or the other resource pack manager you use. Merge the two "assets" folder (the one from ModelEngine with ItemsAdder).

In case there is any conflict, overwrite the files from ItemsAdder if you want to prioritize the models. However conflicts indicate that "leather_horse_armor.json" is most likely already used by ItemsAdder for another item model, so I would suggest you to change that in your Items Adder resource pack.

## My pet can't be named

Since ModelEngine r2.3.0, name tag can only be showed through "name tag bones".
Have a look at [their wiki](https://github.com/Ticxo/Model-Engine-Wiki/wiki/Making-your-first-model#name-tags) to know how to set them up on your models.

## My pet can't be mounted

Several mistakes can be causing this issue:
- Make sure the "model" mechanic of the pet enables driving. Get into "./plugins/MythicMobs/" and locate the mob config file, then open it. Within the various "Skills" of the mob, you should find one called "model". Make sure it has the argument "drive=true" enabled. Refer to [Model Engine Wiki](https://github.com/Ticxo/Model-Engine-Wiki/wiki/Mechanics) if you can't find it.
- Make sure the model has a "mount" bone. Open the model of the pet in Blockbench, and make sure it has a bone called "mount".
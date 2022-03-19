# Install the mob files

Before you get to add the pet to MCPets, you have to make sure it is already working from both MythicMobs and ModelEngine perspective.

First, **setup the model in ModelEngine** : 
- drop the .bbmodel file of your model inside the "ModelEngine/blueprints" folder
- reload ModelEngine with /meg reload
- a new resource pack as been generate by ModelEngine in "ModelEngine/resource pack" folder, so get the files within the folder, zip them and put the zip in your Minecraft resource pack folder

Second, **prepare the MythicMobs pet** : 
- if you bought a pack on the internet, follow the instruction given by your vendor on how to setup the mob in MythicMobs.
- if you're a creator, create the mythicmobs corresponding to the pet, with the skills you want and place the files in your MythicMobs folder at the respective places for your skills and mobs.

At this step, you should be able to spawn the MythicMob corresponding to the pet only using MythicMobs. For instance, give yourself an egg spawner using /mm e get <mobInternalName> and spawn it.
The MythicMob have to be working properly and the model should be working as well.
If not, please contact the vendor of the pet pack or have a look at the [common mistakes here](https://github.com/MC-Models/mcpets/wiki/Common-mistakes).

# Installing/Creating the pet files for MCPets

## Installing files or following the basics 

After you checked the mob installation was working properly, it is now time to implement it into MCPets !

If you bought a pack from some vendor, just follow the instructions given by the vendor to install the pet file into the "MCPets/Pets" folder.
If you're a creator, head in the "MCPets/Pets" folder and create a new <yourpetname>.yml file.

Copy the template inside the file available on this Git [here](https://github.com/AlexandreChaussard/MCPets-Wiki/blob/master/pet_config_template.yml).

All features are commented to you know what it is used for and how it works.
Some are optional, which means that you can remove them if you don't need it.

## Adding a name tag to my pet (ModelEngine r2.3.0+)

Since ModelEngine r2.3.0, you have to setup your own bone for name tag.
So, to simply the creation process, the bone used for naming pet is preset has **tag_name**.
What it means is that you just have to add a bone named **tag_name** for the pet's name to show up. Also, remember center its pivot point wherever you want, linking it to another bone if you want, animate it, etc...

Here is a picture example for the Pikachu :
![pikachu name tag positioning](https://i.postimg.cc/wBKkGrGQ/Screenshot-1.png)

## Learn how to use signals

MCPets allows you to send orders to your pet.
This is achieved through the [Signal Mechanic of MythicMobs](https://www.mythicmobs.net/manual/doku.php/skills/mechanics/signal).

Basically, prepare the order in your MythicMob mob file using the trigger ~onSignal:YOUR_SIGNAL_TAG.

When it's done, add "YOUR_SIGNAL_TAG" in the list of Signals values in the MCPets file of your pet ([look at the end of the template if you don't know how to do it](https://github.com/AlexandreChaussard/MCPets-Wiki/blob/master/pet_config_template.yml)).

If you have several orders to give, just add them to the list.
Refer to [The Signal stick](https://github.com/MC-Models/mcpets/wiki/The-Signal-stick) to know how you can navigate through orders in game and cast them.

# Testing the pet functionnalities

Now that everything is ready, you can safely reload MCPets using /mcpets reload.
Open the GUI from /mcpets, and summon your new favorite pet.

Depending on how you made it, you should see it follows you when you're being too far.
Also try all the options you've enabled like renaming, mounting, and casting orders with the signal stick.

## Legend ##
⏳ In progress
✅ Done
🧪 To test
❌ Abandonned
❓ To discuss

## ⏳ Small changes & new features ##
- ✅ Possibility to hide the "Signal stick" even when the pet has signals available
  - ✅ Change the way signal sticks are currently handle to refer to a type of pet
  - ✅ Command to give oneself the signal stick (/mcpets signalsticks <player> <pet>)
  - ✅ Command to turn the player in hand item into a signal stick for a specific pet (/mcpets signalsticks <pet>)
  - ✅ Option to enable the "Signal Stick from the Menu" in the config 
- ❓ Show skill on cooldown
  - Requires a skill to be triggered from MM coz of possible delays and cancel etc...
  - So it requires vendors to edit all their products to adapt it to the new system, or it won't show any cooldown
- ✅ Create pet categories to show up in a menu when doing /mcpets, then it opens category menus (it'll help for selecting "living" from "cosmetic" pets)
  - ✅ Added a custom metadata (960) to the pager system
- ✅ Possibility to change all the icons in the interaction menu
  - ✅ Add the icons to the "itemsList.yml"
- ✅ Disable pets in worlds
  - ✅ Add a world blacklist
- 🧪 Add a mechanic to set a certain Mythic Mobs as a Pet (so you can summon pets not only through the menu, but other processes eventually)
- Add a flat SQL support
- Add multi-server support to keep pets spawned between servers
- ✅ Add an option to prevent the player to open the interaction menu when holding a signal stick
- ✅ Option to disable MySQL from config
- ✅ Add a silent check to the pet command (/pets spawn <id> <player> true -s / (-s) being the optional silent argument)
- 🧪 Add mechanic to switch the pet behavior (passive, waiting, attack) - Turn OFF the following AI
- ✅ Turn off/on the prefix in the language.yml file (just put "" if you want no prefix)
- ✅ Turn off default name to keep MM naming system

## ⏳ Inventory system ##
- ✅ Possibility to store items in the pet inventory if enabled
  - ✅ Define default inventory size for each pet
    - ⏳ make it work with the evolving system in which a pet can eventually add up space in this inventory
  - 🧪 Stock inventory into the DB
  - ✅ Icon in the pet menu interaction

## ⏳ Skins system ##
- In the pet interaction menu, you can select a skin (if enabled)  
  - Define a list of skins (models) for a specific pet (in the pet file)
    - Permission for each skin
  - Create an in game menu to show the available skins
  - Define the "Active skin"
  - ❓ Create a mechanic in MM to apply a skin on spawn (that would replace the "model" mechanic not to conflict with it. Maybe I'd give it a test with the two enabled, see what happens)
  - ❓ Simply use the swap model mechanic offered by Tixco on spawn, which means no change to be made on Vendors side, that's good (gotta try that eventually)

## Taming system ##
- Define Foods in a specific file (Food file)
  - command to give oneself food
  - command to add an item to the food list
- Taming the pet with a list of different foods
  - Taming progress bar
  - Taming causes the mob to naturaly follow the owner if set enabled
     - create a follow up mechanic in MM (pretty much like the usual integration for MCPets)
	 - create an event ~onTame (triggered when interacted with the right food item)
	 - create trigger skill when fully tamed ?

## Capture system ##
- Possibility to capture the pet into a certain item and stock it for later to be spawn
  - Define a list of Capture Items
    - In game command to give a capture item
    - In game command to stock a capture item
  - Define to what Capture Items the pet is affected by
  - Define chances of capture
    - Depending on taming/health ?
  - Play MM skill on capture ? (I'm thinking of Pokeball animation eventually, I'll leave that to the vendors)
  - Capturing a pet stocks it has "living pet" for the player
  - ❓ There can not be multiple capture of the same pet at once
    - technical aspect : becomes more complicated and doesn't suit the old system
	- logical aspect : what is the fundamental interest of having the same pet multiple times
	- logical aspect of MCPets : makes it look like "collectioning pets", feels better to me

## Living pets system ##
- Define a pet as "living" or "cosmetic"
  - In game command to add/remove a pet from the "living" or "cosmetic" group
  - Cosmetic is the current system (pet is invincible, following owner, TP, etc...)
  - Living system makes the pet vulnerable, adds a respawn cooldown, adds a revoke cooldown, adds regeneration items, adds experience...
    - Stock pet's health 
       - can not summon a dead pet
         - Possibility to lose the pet permanently on death
       - Stock last summon from player
	 - Define a delay before the pet is available after death
	 - Define amount of HP when it's available again
       - Stock last revoke from player
	 - Define delay before resummoning the pet
       - Define Food Items that are capable of regenerating the pet
	 - Define regeneration amount
       - Define pet's experience
	 - Set calculation (linear, power, exponential)
	 - Define experience gained when owner kills an entity
	 - Define experience gained when pet kills an entity
	 - Define MM skill to give experience to the pet (so it can be given by any other specific event in MM)
       - Define progression stats (Levels, Health, Attack, Power -to use in skills like healing for instance-, Inventory Size)
	 - Define MM skill on level up (animations, particles, etc...)
       - Define evolving into another pet triggered at a certain level (swapping permissions, reseting stats)
	    - ❓ Can not evolve if there is already the evolved version within the owner's pet inventory, coz of what was explained in "capture system"
  - Show all the previous bullet points in the MCPets Menu when hovering the pet, in its description
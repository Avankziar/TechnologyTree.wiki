Technology is a collection of information. These determine, for example, what is displayed in a GUI, what advantages/disadvantages you get, etc. The technology is subordinate to a [[SubCategory||ENG-SubCategory]].<br>
Technologies are created using Yaml file format.

# File information
The following values are considered the basic information of a technology:
* Internal name => This is the file name itself (so no path within the file!). Without space!
* **'Displayname'** => Is the path to display name. This is used as a value for commands or chat.
* **'MaximalTechnologyLevelToResearch'** => Is the maximum level of the technology.
* **'PlayerAssociatedType'** => The [[PlayerAssociatedType|ENG-How-to-PlayerAssociatedType]] determines which technology tree the technology belongs to.
* **'GuiSlot'** => Determines where the representative item is in the Gui. (There can of course be 1 Technology per slot in the same SubCategory. This means that if two or more technologies take up this space, they will overwrite each other.)
* **'IfBoosterDurationUntilExpiration'** => A time format (**'Xd-XH-Xm-Xs'**, where technologytype]] a BOOSTER is how long it lasts until it expires.  
* **'OverlyingSubCategory'** => Determines the technology's overlying [[SubCategory|ENG-SubCategory]].

# Global Technology
A special area of technology is the path **'OnlyForGlobal'**, or **'ForUninvolvedPollParticipants'**. These paths only have to do with the [[GLOBAL|ENG-How-to-PlayerAssociatedType]] technology tree. These values are used for the [[survey system|ENG-Globalpoll]].
It should also be mentioned here that if the technology is not GLOBAL, this area can be completely ignored or deleted.

# TechnologyType
The TechnoloyType is declared under the path **'TechnologyType'**.<br>
This declaration has internal reasons. They help the plugin to take shortcuts in certain processes, for example: It must be checked whether the player can/is allowed to unlock another level of technology. Or they also help for background tasks when you need to screen out expired technologies.<br>
There are the following values:
* **SIMPLE** => For permanent technologies, which maximum level is 1. Meaning this type of technology can only be unlocked once without ever expiring again.
* **MULTIPLE** => For permanent technologies, which maximum level is unlimited. This means this type of technology can have multiple levels, each of which can only be unlocked once.
* **BOOSTER** => For temporary technologies, which maximum level is 1. Means this type of technology can only be unlocked once, until it expires and can be unlocked again. Annotation! This TechnologyType has nothing to do with the [[External Booster|ENG-Extern-Booster]]. The TechnologyType is just a name declaration, while the external boosters have an advantage/disadvantage as a permanent or temporary effect on activity rewards.
Annotation! At this point, there is no TechnologyType that has temporary and unlimited levels.

# EntryQueryStatus
In order to understand the following areas of the **RequirementToSee** or the **RequirementToResearch**, a brief explanation of what means what.<br>
When it comes to technologies there is a value called EntryQueryStatus. This is mainly used in the database.<br>
It is used so that the plugin knows which player has already seen, can research or has researched which category or technology. This value also has a major influence on the fact that shortcuts can be taken in the logic so that more complex processes do not have to run over and over again when the GUI is called.<br>
This has the following values:
* CANNOT_SEE_IT => The player has not met the ConditionQuery to be able to see the category/technology..
* CAN_SEE_IT => The player has met the requirements to be able to see the category/technology, but has not met the requirements to be able to research/unlock it.
* CAN_RESEARCH_IT => The player has fulfilled the requirement to be able to research/unlock the technology. Just didn't do this.
* HAVE_RESEARCHED_IT => The player has researched/unlocked the technology.

From these values you can now deduce which of the following sections you are in.

# RequirementToSee
The part with the path **'RequirementToSee'** is one of the provisions that is taken if the player has not researched the current technology level. This should now determine whether the technology in the GUI can even be seen by the player.<br>
The following paths belong to the general part in this part:
* **'ShowDifferentItemIfYouNormallyDontSeeIt'** => A Boolean value (**true/false**) that determines whether if the player **can't** see the technology, they will be shown another item instead should.
* **'[[ConditionQuery|ENG-How-to-ConditionQuery]]'** => Is the instruction in text form that determines whether the player can see this technology in the GUI.

##NotSee 
This part belongs to the area that is only shown to the player when he cannot actually see it, but instead another item is shown to him as information in the GUI.<br>
The following paths included in the file with the path **'ItemIfYouCannotSee'** determine what the item looks like. These settings can be found [[here|ENG-How-to-Items]].

## To See
This part still belongs to the same area where the plugin determines whether the player can see the technology. However, the point here is that the player can see the technology, but cannot research it.
The following paths included in the file with the path **'ItemIfYouCanSee'** determine what the item looks like. These settings can be found [[here|ENG-How-to-Items]].

# RequirementToResearch
This area applies to whether the player can research/unlock the technology.
* **'[[ConditionQuery|ENG-How-to-ConditionQuery]]'** => Here we now have to determine whether the player who can already see the technology could also unlock it.

## Cost
Since it is now a question of the player potentially being able to unlock technologies, costs for the activation can now also be determined.
* **'Costs.TTExp'** => Are the costs as a formula or floating point number (e.g. 15.68), which stand for the costs of the TTExp. TTExp are the internal exp for the TT plugin.
* **'Costs.VanillaExp'** => Are the costs as a formula or integer (e.g. 15), which represent the costs of the Vanilla Exp. This refers to the Minecraft vanilla Exp. Which you get, for example, by killing mobs etc.
* **'Costs.Money'** => Are the costs as a formula or floating point number (e.g. 15.68), which represent the costs in a currency.
* **'Costs.Material'** => Are the costs as a formula or integer with the respective material. The formula or integer appears after the ';' written.
It should be noted that the costs must be stated per level. An example would be:
```
Costs:
   TTExp:
     1: '100 * techlev + 50 * techacq + 25 * solo_researched_totaltech' #For unlocking level 1
     2: '100 * techlev + 50 * techacq + 25 * solo_researched_totaltech' #For unlocking level 2
```
Of course you can always specify the same thing for all levels. Simply numbers are also perfectly fine, but these numbers must be in the file as text. Means, for example:
```
Costs:
   TTExp:
     1: '12500.0' #Here at TTExp a decimal number
   VanillaExp:
     2: '12500' #Here at VanillaExp an integer
```
The difference why you have to specify an integer in VanillaExp is Minecraft itself. Because Minecraft handles this exp as an integer. As with materials, it should be clear that you cannot hand in “half” items.
All formulas given here can contain the following replacers:
* techlev => Technology level you want to unlock
* techacq => Technology level that you have already unlocked
* solo_researched_totaltech => Number of all unlocked SOLO technologies
* group_researched_totaltech => Number of all unlocked GROUP technologies (If you are not in a group, it is 0)
* global_researched_totaltech => Number of all activated GLOBAL technologies
* group_level => group level of the associated group (if you are not in a group, it is equal to 0)
* group_memberamount => Current number of players in the associated group (if you are not in a group, it is 0)
* group_membertotalamount => Maximum possible number of players in the associated group (If you are not in a group, it is 0)

##ToResearch
The area with the path **'RequirementToResearch'** is responsible for researching/unlocking.<br>
Under **'IfYouCanResearchIt'** **per level to be researched** is defined** what the GUI item should look like. For example, if **'IfYouCanResearchIt.1'** is there as a path, this is the item for the first level of the technology. How to set items can be found [[here|ENG-How-to-Items]].

##Researched
Under the same path **'RequirementToResearch'**, but the different underlying path **'ItemIfYouHaveResearchedIt'** everything is declared what the item should look like when the player has researched all levels in the technology.

***

# Rewards
Rewards mean two things. Once the rewards that are given out once during research/unlocking and the rewards are distributed per activity. Everything is specified under the path **'Rewards'**.

## One-time reward
One-time rewards are the rewards that arise when the technology is unlocked. This includes the following:

###Recipes
Recipes are the normal Minecraft recipes that are used, for example, when crafting or burning in ovens.<br>
The plugin handles the recipes (default setting) as if the player didn't know a single recipe. And it also actively prevents the player from being able to apply recipes if they don't know(From the plugin perspective).<br>
The following recipe types are available:
* SHAPED => Belongs to the crafting recipes in a 2*2 or 3*3 grid, where the position of all educt materials is fixed here. Pickaxe
* SHAPELESS => Belongs to the crafting recipes in a 2*2 or 3*3 grid, although the position of all starting materials is **not** fixed here. Example: lighter
* CAMPFIRE => Belongs to the cooking recipes where you cook the items in a campfire.
* FURNACE => Belongs to the cooking recipes where you cook/melt items etc. in a normal oven.
* SMOKING => Belongs to the cooking recipes where you cook the items in a smoker.
* BLASTING => Belongs to the cooking recipes where you melt the items in a furnace.
* SMITHING => Belongs to the blacksmithing recipes where you forge items at a blacksmithing table.
* STONECUTTING => Belongs to the stone sawing recipes.
* ANVIL => Belongs to the anvil recipes.
* BREWING => Belongs to the brewing recipes.
* ENCHANTING => Belongs to the enchantment recipes.
* GRINDING => Belongs to the grindstone recipes.

Now, not all recipes are the same. Minecraft has **actual** recipes as code. These recipes include:
* BLASTING
* CAMPFIRE
*FURNACE
*SHAPED
* SHAPELESS
* SMITHING
* TUXEDO
* STONE CUTTING
All of these recipes actually exist and can be found in the plugin folder **'Recipes'**. And if the path **'IsModified'** is set to **'true'** in the respective file, changes to Minecraft recipes made by the administrator will also be accepted. This means that with the TT plugin you can modify existing Minecraft recipes **AND** create new recipes. Only the **SMITHING** recipes cannot be changed nor can new ones be created! (Minecraft has changed this so that config-based access and modification, other temporary forging recipes would no longer work.) You can also find out what these recipes are called in the recipe list file.<br>
What should also be mentioned is that please **NOT** use the prefix **'minecraft-'** for new recipes. But a separate declaration, which is separated from the actual recipe name with a hyphen!<br>
To create recipes, simply create a new file in the respective recipe folder and adopt the structure from other recipes. Then change it to your own preferences.
Another thing to note is the notation of how “real” Minecraft recipes are to be written in the files:
```
Rewards:
   UnlockableRecipe:
     '1':
     - BLASTING:minecraft-emerald_from_blasting_emerald_ore
     - CAMPFIRE:minecraft-baked_potato_from_campfire_cooking
     - FURNACE:minecraft-baked_potato
     - SHAPED:minecraft bow
     - SHAPELESS:minecraft-bone_meal
     - SMITHING:minecraft-netherite_hoe_smithing
     - SMOKING:minecraft-baked_potato_from_smoking
     - STONECUTTING:minecraft-quartz_stairs_from_quartz_block_stonecutting
```
It is always declared per level. What is also noticeable is that after the **:** for example `FURNACE:minecraft-baked_potato`, the file name of the respective recipe is noted. This tells the plugin that it has to take a recipe from FURNACE with the file name **minecraft-baked_potato**. File names of the real recipes must be written in lower case! By the way, you could leave out the **'minecraft'** (only applies to Minecraft native recipes). It is automatically added in the code.

In addition to these "real" recipes, there are also recipes that are not labeled as such in Minecraft, but in the plugin.
* ANVIL
*BREWING
* ENCHANTING
* GRINDING
In addition to the difference that these "recipes" don't actually exist in Minecraft as such, they are always used. The plugin has now introduced a different spelling so that you can access these recipes.
```
Rewards:
   UnlockableRecipe:
     '1':
     - ANVIL:NETHERITE_HOE
     - BREWING:NETHER_WART
     - ENCHANTING:NETHERITE_HOE
     - GRINDING:NETHERITE_HOE
```
You can see that instead of the **lowercase** recipe, there are **capitalized** material names listed there (and always without the addition of 'minecraft-'). And that's exactly the point. Unlike the real recipes, the material expected here is what comes out as a result (ANVIL & ENCHANTING) or what is added as a single educt (BREWING & GRINDING). 

Lastly, it should be mentioned that there are also recipes (in jargon these are CraftComplexRecipe) that can never be touched because they come with certain functions:
* suspicious_stew
* firework_star
* firework_star_fade
* firework_rocket
* book_cloning
* banner_duplicate
* shield_decoration
* tipped_arrow
* armor_dye
* map_cloning
* decorated_pot
* repair_item
* shulker_box_coloring
In addition to these individual recipes, all recipes that are for modifying armor pieces on smithing tables (IM Jargon SmithingTrimRecipe) are also not modifiable or touchable. Basically just vanilla.

### EnchantmentOffers
EnchantmentOffers is the number of possible enchantment offers at an enchantment table, up to a maximum of 3.<br>
This means that if the player has not yet received an EnchantmentOffer as a reward, regardless of whether they can interact with the enchantment table, they will not be able to select an enchantment because there will be no offer. If, on the other hand, he has an EnchantmentOffer, for example, the top enchantment offer is “unlocked” or offered. E.g.:
```
Rewards:
   UnlockableEnchantmentOffers:
     '1':
     - '1'
```

### Enchantments
Enchantments are the enchantments that are placed on armor and/or tools etc.<br>
This means that it is determined here which enchantment can be placed on the item to be enchanted using the enchantment table. As long as you can interact with the enchantment table and have at least one enchantment offer.
```
Rewards:
   UnlockableEnchantments:
     '1':
     - WOODEN_AXE:efficiency
     - WOODEN_HOE:efficiency
     - WOODEN_SHOVEL:efficiency
     - WOODEN_PICKAXE:efficiency
     '2':
     - STONE_AXE:efficiency
     - STONE_HOE:efficiency
     - STONE_SHOVEL:efficiency
     - STONE_PICKAXE:efficiency
```
Again, a distinction is made per technology level. A distinction is also made here as to which tool/weapon/armor (material) etc. can receive which enchantment. What doesn't matter is what level the enchantment is afterwards.

If you cannot yet place an enchantment on an item, the **Curse of Disappearance** will automatically be specified.<br>
When enchanting is then carried out, all enchantments that should theoretically be placed are checked to see whether the player can also receive them. If not, these will be removed.

###Command
Command is an instruction as to which commands should be executed when unlocking the technologies. Again separated by technology level.
```
Rewards:
   Command:
   '1':
    - spigot:int:warp %player% %value%
    - bungee:double:warp %player% %value%
```
The following meanings exist:
* Line 1 suggests that it is a command for the spigot layer. The `int` indicates that an integer should be used for the replacer %value%. It always descends to the lower next integer. For example, 15,889 becomes 15.
* Line 2 suggests that it is a bungee level command. The `double` indicates that a floating point number is expected for the replacer %value%. E.g. 15,889 etc.
It should be noted that it is **always** a console command. Otherwise every player could always do it.

###Item
For the item, the declared item file is simply searched for in the item folder, calculated with the number and given to the player. If the player has a full inventory, the rest will simply be dropped.
```
Rewards:
    Item:
      1:
      - sword_y:64
```
This means that the file with the name **'sword_y'**.yml is searched for and given to the player with a number of 64 times. Only the MaxStack material should be used. Aka for eggs no more than 16 pieces or soil no more than 64 pieces.

### Modifiers
_Explanation follows..._

### ValueEntry
_Explanation follows..._

## Activity Reward
Activity Rewards are rewards that are given for carrying out activities with special tools on a special block/mob.

### Interactions
Interactions are actually the largest part of these activity rewards. They determine how much TTExp, VanillaExp, money and executed commands are carried out for which activity, with which material/mob and with which tool. When we talk about tools in the course of this and the following explanations, we mean the [[ToolType|ENG-How-to-ToolType]].<br>
The following declaration form must be adhered to. Each section is separated by a **:** (colon). The first three values are **not optional** and **must be written in this exact order**:
* [[EventType|ENG-How-to-EventType]] => The activity itself. Or to put it another way, what is being done?
* Block material => Which block material is meant for the activity. **If it is a mob**, this part is declared as **null** (the word, not the number).
* EntityType => Which mob is meant for the activity. **If it is a block**, this part is declared as **null** (the word, not the number).
After these three values, all subsequent values are **optional**. The order doesn't matter either:
* [[ToolType|ENG-How-to-ToolType]] => Which tool is included in this activity. If the item that is meant does not appear in the ToolType list, **HAND** is always meant.
* CanAccess => Describes the truth value for access. This value only becomes important if it is negated. Otherwise, even if it is not written down, it is always **true**. (Of course you can also write it down for clarity)
* TTExp => The TTExp to receive upon successful execution. It is noted that for TTExp, VanillaExp, Money and Orders all values behave with other rewards of exactly the same type Additional. Aka if these exact values occur again in another technology, both will be counted together as a reward.
* VanillaExp => Written as **vaexp**. The Vanilla Exp to be obtained upon successful execution.
* Money => A distinction is made here between currencies. The term **'vault'** is used for a Vault Economy plugin. For an IFH Economy plugin, you can use **'dollar'** or something similar. Aka what the internal name of the currency is. If **'default'** is used, the default currency in the IFH system will be used.
* Commands => Here you not only declare which command it is, but also whether it is for spigot or bungee cord and how much the total value is.
Here is an example with all possible information:
```
Rewards:
   UnlockableInteractions:
     1:
     - BREAKING:DIRT:null:tool=HAND:canAccess=true:ttexp=0.5:vaexp=20:vault=1.0:cmd=spigot,int,give %player% DIAMOND %value%=1.0
     - KILLING:null:COW:tool=WOODEN_SWORD:canAccess=true:ttexp=1.23:vaexp=1:default=1.0
     - INTERACT:CRAFTING_TABLE:null
```
* In line 1 you should break down (BREAKING) earth (DIRT) with your hand (HAND). You get 0.5 TTExp, 20 VanillaExp, 1 money in the Vault currency system and a /give Avankziar DIAMOND 1 should be listed for Spigot. The **int** indicates an integer.
* In line 2 you should kill cows (COW) (KILLING) with one and only one wooden sword (WOODEN_SWORD). There are 1.23 TTExp, 1 Vanilla Exp and IFH standard currency of 1.0 money.
* A general access permission is declared in line 3. This means that you can now interact with this block. (Also available for mobs). But you don't get any money or anything else here. (Which would work).

### DropChance
In other words, DropChance is the probability with which items will drop, for which activity and with which tool. Because of the default settings, no vanilla drops drop. This means that if you mine wooden boards with your hand or something else, for example, they will only drop if it was declared here and you have this technology.<br>
They are declared as follows:
```
Rewards:
   Drop chance:
     '1':
     - BREAKING:HAND:OAK_LOG:null:mat=OAK_LOG:1:1.0
     - BREAKING:HAND:OAK_LOG:null:mat=OAK_LOG:2:0.5
```
The values given mean the following:
* [[EventType|ENG-How-to-EventType]] => The event type at which something should drop.
* [[ToolType|ENG-How-to-ToolType]] => Which tool should something drop.
* From which block material or then from which mob something should drop. These are mutually exclusive. If one is declared, the other automatically becomes **null**
* Which material (**mat=**) or item (**item=**, from the items folder) should drop.
* How much should drop.
* What is the probability of something dropping. (1.0 equals 100%, see [[here|ENG-Technology#dropchance-formula]])
This ensures that you have complete freedom to set what should drop, when and where.<br>
By the way, you don't need to start with the quantity 1. But you have to keep in mind that if the player doesn't get the current probability, he gets the number from the previous one (if there was one).

### SilkTouch DropChance
The SilkTouch DropChance is ultimately like the normal DropChance. With the only difference that only these are issued here, the player should have carried out the activity with a tool that has **'caution'**.<br>
The path is **'SilkTouchDropChance'**. Everything else behaves like with DropChance.

#### DropChance Formula
When it comes to drop chances, various factors are used to calculate whether the player has passed the probability.<br>
The process is as follows:<br>
* First, a distinction is made as to whether the tool that was used has caution. (If you have used one). The two drop chances are immediately separated, but the rest of the process remains the same. In the end you just access other items/materials to drop.
* Afterwards the player's luck effect is controlled. The luck effect can only be obtained via a command or a potion, which itself only exists in the creative.
* External boosters are then recorded.
* Now the Plunder(Weapons)/Luck(Tools)/Luck of the Sea(Angel) enchantments are determined. Depending on what has just happened. This is what we call happiness enchantment here.

If the luck effect (Ef) and the luck enchantment(Vz) are present, aka above 0 (effect level min. 1 and enchantment level min. 1), the following is applied:<br>
BaseChance = probability specified in the file<br>
ExternBooster = external boosters, which are assigned through commands<br>
![DropChance Formula All](https://github.com/Avankziar/TechnologyTree/assets/48923414/ebd1539f-dfa6-4be3-97cc-adacdfa30eac)

Should only be luck enchantment above 0:<br>
![DropChance Formula Enchantment](https://github.com/Avankziar/TechnologyTree/assets/48923414/ed61687a-bbe7-4649-9b6b-4afff6f4661a)

And for just luck effects:<br>
![DropChance Formula Only PotionEffect](https://github.com/Avankziar/TechnologyTree/assets/48923414/8f2b6699-f42b-47e4-b91d-90b4928e8476)
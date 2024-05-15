Elements are defined in many files, but you can always use the following:
(Keep in mind that most items have some sort of parent path)
```
Blubb:
  Material: 'PLAYER_HEAD'
  HeadTexture: 'http://textures.minecraft.net/texture/9ae85f74f8e2c054b781a29fa9b25934ba63bb79f1de8a95b436d9bfdcaf4cd'
  #HeadTexture can only work when Material is equal to PLAYER_HEAD.
  #To now select a texture, go to the website https://minecraft-heads.com/custom-heads/head/90891-question-mark-grey
  #Pick a head there and go down to URL, this URL will be given at the URL given above after the last /
  amount: 1
  Display name: '&3Super duper Item' #Can accept PlaceHolerAPI Replacement as well as color in normal and in hex.
  CustomModelData: 5
  ItemFlag: #https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/ItemFlag.html
  - 'HIDE_ENCHANTS'
  - 'HIDE_ATTRIBUTES'
  Enchantment: #https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/enchantments/Enchantment.html
  - BANE_OF_ARTHROPODS;5
  - Looting;2
  Lore: #Can Can accept PlaceHolerAPI replacers and internal replacers as well as color in normal and in hex.
  - '&#559931There could be a great description here.'
  - '&6And is is the second line'!
  Durability: '20' #The durability here is actually the maximum durability minus the value specified here.
  ArmorMeta: #Only possible for armor
    TrimMaterial: 'COPPER' #https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/meta/trim/TrimMaterial.html
    TrimPattern: 'DUNE' #https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/meta/trim/TrimPattern.html
  AxolotlBucket: 'BLUE' #https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/Axolotl.Variant.html Only possible for an AxolotleBucket
  Banner: 'BLACK;BORDER'
    #https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/DyeColor.html
    #https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/block/banner/PatternType.html
    #Only possible for banners
  Book: #Only for described books
    Author: 'Avankziar'
    Generation: 'COPY_OF_ORIGINAL' #https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/meta/BookMeta.Generation.html
    Title: 'How to write a Wiki'
  LeatherArmor:
    Color: #RGB must be specified here as numbers.
      Red: 150
      Green: 25
      Blue: 0
  Potion: #Attention! Since 1.20.4, creating potions has been bugged!
    PotionEffectType:
    Duration: 1200
    Amplifier: 1
    Color: #RGB must be specified here as numbers.
      Red: 100
      Green: 55
      Blue: 10
  Repairable: 5 #Only possible if the item can be repaired.
  TropicalFishBucket:
    BodyColor: 'BLACK' #https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/DyeColor.html
    Pattern: 'BETTY' #https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/TropicalFish.Pattern.html
    PatternColor 'WHITE' #https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/DyeColor.html
```

# Replacer
As already written, [PlacerHolderAPI](https://github.com/PlaceholderAPI) replacers are possible. But internal replacers are also possible, here is a list:
* %techexist% => Number of **all** technologies that exist. The number of levels per technology is counted.
* %solotechexist% => Number of **SOLO** technologies that exist. The number of levels per technology is counted.
* %grouptechexist% => Number of **GROUP** technologies that exist. The number of levels per technology is counted.
* %globaltechexist% => Number of **GLOBAL** technologies that exist. The number of levels per technology is counted.
* %techhave% => Number of **all** technologies the player has unlocked at the time. The number of levels per technology that have already been activated are counted.
* %solotechhave% => Number of S**OLO** technologies the player has currently unlocked. The number of levels per technology that have already been activated are counted.
* %grouptechhave% => Number of **GROUP** technologies that the player has currently unlocked. The number of levels per technology that have already been activated are counted.
* %globaltechhave% => Number of **GLOBAL** technologies the player has unlocked at the time. The number of levels per technology that have already been activated are counted.
* %player% => player name
* %syncmsg% => Boolean value for the player's sync message. Green tick when active, big red X when inactive.
* %rewardmsg% => Boolean value for reward message. Green tick when active, big red X when inactive.
* %freettexp% => The player's currently unassigned TTExp.
* %allocatedttexp% => The player's total TTExp currently allocated.
* %brewing_standhas% => Number of [[registered blocks|GER-Registered-Blocks]] Type brewing stand that the player has already registered.
* %brewing_standmax% => Number of registered blocks type brewing stand that the player can still register.
* %campfirehas% => Number of [[registered blocks|GER-Registered-Blocks]] Type campfire that the player has already registered.
* %campfiremax% => Number of registered blocks of campfire type that the player can still register.
* %furnacehas% => Number of [[registered blocks|GER-Registered-Blocks]] Type of furnace that the player has already registered.
* %furnacemax% => Number of registered blocks Type Furnace that the player can still register.
* %blast_furnacehas% => Number of [[registered blocks|GER-Registered-Blocks]] Type furnace that the player has already registered.
* %blast_furnacemax% => Number of registered blocks of furnace type that the player can still register.
* %smokerhas% => Number of [[registered blocks|GER-Registered-Blocks]] Type smoker that the player has already registered.
* %smokermax% => Number of registered blocks Type smoker that the player can still register.
* %intern_name% => Internal name of the [[Main|GER-MainCategory]], [[Subcategory|GER-SubCategory]] or the [[Technology|GER-Technology]].
* %display_name% => Display name for chat etc. for the main category, subcategory or technology.
* %player_associated_type% => [[PlayerAssociatedType|GER-How-to-PlayerAssociatedType]] of the main category, subcategory or technology.
* %overlying_category% => Internal name for the main category from the subcategory perspective.
* %overlying_category_displayname% => Display name for the main category from the subcategory perspective.
* %technologytype% => [[TechnologyType|GER-Technology#technologytype]] of a technology.
* %maxtechlev% => Maximum level of technology.
* %acquiredtechlev% => Current unlocked level of technology.
* %rawcostttexp% => Raw TTExp cost of the next unlockable level of technology.
* %costttexp% => Formatted TTExp cost of the next unlockable level of technology. Format Example: '50 TTExp'
* %rawcostvanillaexp% => Raw VanillaExp cost of the next unlockable level of technology.
* %costvanillaexp% => Formatted VanillaExp cost of the next unlockable level of technology. Format Example: '50 VanillaExp'
* %rawcostmoney% => Raw money cost of the next unlockable level of technology.
* %costmoney% => Formatted money costs of the next unlockable level of technology.
* * For Vault: '50.0 Dollars'
* * For IFH: (Whatever format was set in the currency file)
* %rawcostmaterial% => Raw material costs of the next unlockable level of technology.
* %costmaterial% => Formatted VanillaExp costs of the next unlockable level
Technology. Format Example: '1x oak tree trunk' (new line) '5x iron pickaxes' etc.
* %account_name% => Main default account name of the player. (Only for IFH)
* %account_id% => Main default accountid of the player. (Only for IFH)
* %account_owner% => Main default account owner name of the player. (Only for IFH)
* %account_category% => Main default account category of the player. (Only for IFH)
* %account_balance% => Main default player account balance. (Only for IFH)
* %account_balance_formated% => Main default account balance as formatted text of the player. (Only for IFH)
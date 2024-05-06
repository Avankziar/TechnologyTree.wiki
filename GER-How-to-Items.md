Items werden in vielen Dateien definiert, dabei kann man immer folgendes nutzen:
(Bedenke, dass die meisten Item haben irgendein übergeordneten Pfad)
```
Blubb:
  Material: 'PLAYER_HEAD'
  HeadTexture: 'http://textures.minecraft.net/texture/9ae85f74f8e2c054b781a29fa9b25934ba63bb79f1de8a95b436d9bfdcaf4cd'
  #HeadTexture kann nur funktionieren, wenn Material gleich PLAYER_HEAD ist. 
  #Um nun eine Texture auszuwählen, geht man auf die Webseite https://minecraft-heads.com/custom-heads/head/90891-question-mark-grey 
  #Sucht sich dort einen Kopf aus und geht hinunter zu URL, diese URL wird an der Oben angegebenen URL angegeben nach dem letzten /
  Amount: 1
  Displayname: '&3Super duper Item' #Kann PlaceHolerAPI Replacer annehmen sowie Farbe in normal und in Hex.
  CustomModelData: 5
  ItemFlag: #https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/ItemFlag.html
  - 'HIDE_ENCHANTS'
  - 'HIDE_ATTRIBUTES'
  Enchantment: #https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/enchantments/Enchantment.html
  - BANE_OF_ARTHROPODS;5
  - LOOTING;2
  Lore: #Kann Kann PlaceHolerAPI Replacer sowie interne Replacer annehmen sowie Farbe in normal und in Hex.
  - '&#559931Hier kann ne tolle Beschreibung stehen.'
  - '&6Und ist ist die zweite Zeile'!
  Durability: '20' #Die Haltbarkeit hier ist eigentlich die max. Haltbarkeit minus der hier angegebene Wert.
  ArmorMeta: #Nur möglich für Rüstungen
    TrimMaterial: 'COPPER' #https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/meta/trim/TrimMaterial.html
    TrimPattern: 'DUNE' #https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/meta/trim/TrimPattern.html
  AxolotlBucket: 'BLUE' #https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/Axolotl.Variant.html Nur möglich für ein AxolotleEimer
  Banner: 'BLACK;BORDER'
    #https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/DyeColor.html
    #https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/block/banner/PatternType.html
    #Nur für Banner mögliche
  Book: #Nur für Beschriebene Bücher
    Author: 'Avankziar'
    Generation: 'COPY_OF_ORIGINAL' #https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/meta/BookMeta.Generation.html
    Title: 'How to write a Wiki'
  LeatherArmor:
    Color: #Hier sind RGB als Zahlen anzugeben.
      Red: 150
      Green: 25
      Blue: 0
  Potion: #Achtung! Seit der 1.20.4 ist das erstellen von Tränken verbuggt!
    PotionEffectType:
    Duration: 1200
    Amplifier: 1
    Color: #Hier sind RGB als Zahlen anzugeben.
      Red: 100
      Green: 55
      Blue: 10
  Repairable: 5 #Nur möglich wenn sich das Item Reparieren lässt.
  TropicalFishBucket:
    BodyColor: 'BLACK' #https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/DyeColor.html
    Pattern: 'BETTY' #https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/TropicalFish.Pattern.html
    PatternColor 'WHITE' #https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/DyeColor.html
```

# Replacer
Wie schon geschrieben sind PlacerHolderAPI Replacer möglich. Aber auch interne Replacer sind möglich, hier folgt eine Auflistung:
* %techexist% => 
* %solotechexist% => 
* %grouptechexist% => 
* %globaltechexist% => 
* %techhave% => 
* %solotechhave% => 
* %grouptechhave% => 
* %globaltechhave% => 
* %player% => 
* %syncmsg% => 
* %rewardmsg% => 
* %freettexp% => 
* %allocatedttexp% => 
* %brewing_standhas% => 
* %brewing_standmax% => 
* %campfirehas% => 
* %campfiremax% => 
* %furnacehas% => 
* %furnacemax% => 
* %blast_furnacehas% => 
* %blast_furnacemax% => 
* %smokerhas% => 
* %smokermax% => 
* %intern_name% => 
* %display_name% => 
* %player_associated_type% => 
* %overlying_category% => 
* %overlying_category_displayname% => 
* %intern_name% => 
* %display_name% => 
* %technologytype% => 
* %maxtechlev% => 
* %player_associated_type% => 
* %acquiredtechlev% => 
* %rawcostttexp% => 
* %costttexp% => 
* %rawcostvanillaexp% => 
* %costvanillaexp% => 
* %rawcostmoney% => 
* %costmoney% => 
* %rawcostmaterial% => 
* %costmaterial% => 
* %account_name% => 
* %account_id% => 
* %account_owner% => 
* %account_category% => 
* %account_balance% => 
* %account_balance_formated% => 
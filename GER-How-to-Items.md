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
Wie schon geschrieben sind [PlacerHolderAPI](https://github.com/PlaceholderAPI) Replacer möglich. Aber auch interne Replacer sind möglich, hier folgt eine Auflistung:
* %techexist% => Anzahl an **allen** Technologien, die existieren. Dabei werden die Anzahl der Level pro Technologie mitgezählt.
* %solotechexist% => Anzahl an **SOLO** Technologien, die existieren. Dabei werden die Anzahl der Level pro Technologie mitgezählt.
* %grouptechexist% => Anzahl an **GROUP** Technologien, die existieren. Dabei werden die Anzahl der Level pro Technologie mitgezählt.
* %globaltechexist% => Anzahl an **GLOBAL** Technologien, die existieren. Dabei werden die Anzahl der Level pro Technologie mitgezählt.
* %techhave% => Anzahl an **allen** Technologien, die der Spieler zum Zeitpunkt freigeschaltet hat. Dabei werden die Anzahl der Level pro Technologie mitgezählt, welche schon freigeschaltet worden sind.
* %solotechhave% => Anzahl an S**OLO** Technologien, die der Spieler zum Zeitpunkt freigeschaltet hat. Dabei werden die Anzahl der Level pro Technologie mitgezählt, welche schon freigeschaltet worden sind.
* %grouptechhave% => Anzahl an **GROUP** Technologien, die der Spieler zum Zeitpunkt freigeschaltet hat. Dabei werden die Anzahl der Level pro Technologie mitgezählt, welche schon freigeschaltet worden sind.
* %globaltechhave% => Anzahl an **GLOBAL** Technologien, die der Spieler zum Zeitpunkt freigeschaltet hat. Dabei werden die Anzahl der Level pro Technologie mitgezählt, welche schon freigeschaltet worden sind.
* %player% => Spielername
* %syncmsg% => Boolischer Wert für die Synchronisationsnachricht des Spielers. Grüner Hacken wenn aktiv, großes rotes X wenn inaktiv.
* %rewardmsg% => Boolischer Wert für Belohnungsnachricht. Grüner Hacken wenn aktiv, großes rotes X wenn inaktiv.
* %freettexp% => Die zurzeit nicht vergebenen TTExp des Spielers.
* %allocatedttexp% => Die zurzeit schon insgesamt vergebenen TTExp des Spielers.
* %brewing_standhas% => Anzahl an [[registrierten Blöcken|GER-Registered-Blocks]] Type Braustand, welcher der Spieler schon registriert hat.
* %brewing_standmax% => Anzahl an registrierten Blöcken Type Braustand, welcher der Spieler noch registrieren kann.
* %campfirehas% => Anzahl an [[registrierten Blöcken|GER-Registered-Blocks]] Type Lagerfeuer, welcher der Spieler schon registriert hat.
* %campfiremax% => Anzahl an registrierten Blöcken Type Lagerfeuer, welcher der Spieler noch registrieren kann.
* %furnacehas% => Anzahl an [[registrierten Blöcken|GER-Registered-Blocks]] Type Ofen, welcher der Spieler schon registriert hat.
* %furnacemax% => Anzahl an registrierten Blöcken Type Ofen, welcher der Spieler noch registrieren kann.
* %blast_furnacehas% => Anzahl an [[registrierten Blöcken|GER-Registered-Blocks]] Type Schmelzofen, welcher der Spieler schon registriert hat.
* %blast_furnacemax% => Anzahl an registrierten Blöcken Type Schmelzofen, welcher der Spieler noch registrieren kann.
* %smokerhas% => Anzahl an [[registrierten Blöcken|GER-Registered-Blocks]] Type Räucherofen, welcher der Spieler schon registriert hat.
* %smokermax% => Anzahl an registrierten Blöcken Type Räucherofen, welcher der Spieler noch registrieren kann.
* %intern_name% => Interner Name der [[Haupt-|GER-MainCategory]], [[Unterkategorie|GER-SubCategory]] oder der [[Technologie|GER-Technology]].
* %display_name% => Anzeigename für Chat etc. für die Haupt-, Unterkategorie oder der Technologie.
* %player_associated_type% => [[PlayerAssociatedType|GER-How-to-PlayerAssociatedType]] der Haupt-, Unterkategorie oder der Technologie.
* %overlying_category% => Interner Name für die Hauptkategorie aus der Sicht der Unterkategorie.
* %overlying_category_displayname% => Anzeigename für die Hauptkategorie aus der Sicht der Unterkategorie.
* %technologytype% => [[TechnologyType|GER-Technology#technologytype]] einer Technologie.
* %maxtechlev% => Maximales Level der Technologie.
* %acquiredtechlev% => Derzeitiges freigeschaltetes Level der Technologie.
* %rawcostttexp% => Unformatierte TTExp Kosten des nächstmöglich freischaltbaren Level der Technologie.
* %costttexp% => Formatierte TTExp Kosten des nächstmöglich freischaltbaren Level der Technologie. Format Bsp.: '50 TTExp'
* %rawcostvanillaexp% => Unformatierte VanillaExp Kosten des nächstmöglich freischaltbaren Level der Technologie.
* %costvanillaexp% => Formatierte VanillaExp Kosten des nächstmöglich freischaltbaren Level der Technologie. Format Bsp.: '50 VanillaExp'
* %rawcostmoney% => Unformatierte Geld Kosten des nächstmöglich freischaltbaren Level der Technologie.
* %costmoney% => Formatierte Geld Kosten des nächstmöglich freischaltbaren Level der Technologie. 
* * Für Vault: '50.0 Dollars'
* * Für IFH: (Was auch immer in der Währungsdatei eingestellt wurde für das Format)
* %rawcostmaterial% => Unformatierte Material Kosten des nächstmöglich freischaltbaren Level der Technologie.
* %costmaterial% => Formatierte VanillaExp Kosten des nächstmöglich freischaltbaren Level der Technologie. Format Bsp.: '1x Eichenholzbaumstamm' (Neue Zeile) '5x Eisenspitzhacken' etc.
* %account_name% => Main default Accountname der Spielers. (Nur für IFH)
* %account_id% => Main default Accountid der Spielers. (Nur für IFH)
* %account_owner% => Main default Accounteigentümername der Spielers. (Nur für IFH)
* %account_category% => Main default Accountcategory der Spielers. (Nur für IFH)
* %account_balance% => Main default Accountkontostand der Spielers. (Nur für IFH)
* %account_balance_formated% => Main default Accountkontostand als formatierten Text der Spielers. (Nur für IFH)
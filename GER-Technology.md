Technology (dt. Technologie) ist eine Sammlung an Informationen. Diese bestimmen bspw. was in einer GUI angezeigt wird, welche Vor-/Nachteile man erhält etc. Die Technology ist einer [[SubCategory|GER-SubCategory]] untergeordnet.<br>
Technologien werden per Yaml-Datei-Format erstellt.

# Datei-Informationen
## Base
Als Basisinformation einer Technology gelten folgende Werte:
* Interner Name => Dies ist der Dateiname an sich(Also kein Pfad innerhalb der Datei!). Ohne Leerzeichen!
* **'Displayname'** => Ist der Pfad zu Anzeigename. Dieser wird als Wert für Befehle oder Chat benutzt.
* **'MaximalTechnologyLevelToResearch'** => Ist das maximale Level der Technology.
* **'PlayerAssociatedType'** => Der [[PlayerAssociatedType|GER-How-to-PlayerAssociatedType]] bestimmt, zu welchem Technologiebaum die Technologie gehört.
* **'GuiSlot'** => Bestimmt, auf welchem Platz das repräsentative Item in der Gui ist. (In der Gleichen SubCategory kann pro Slot natürlich 1 Technology sein. Bedeutet, sollte zwei oder mehrere Technologien diesen Platz beanspruchen, überschreiben sie sich einander.)
* **'IfBoosterDurationUntilExpiration'** => Ein Zeitformat (**'Xd-XH-Xm-Xs'**, dabei kann X jede Ganzzahl sein.) welche bestimmt, wenn die Technology als [[TechnologyType|GER-Technology#technologytype]] ein BOOSTER ist, wielange dieser hält bis er abläuft.  
* **'OverlyingSubCategory'** => Determiniert der Technology übergeordnete [[SubCategory|GER-SubCategory]].

## Global Technology
Ein spezieller Bereich der Technology ist der Pfad **'OnlyForGlobal'**, bzw. **'ForUninvolvedPollParticipants'**. Diese Pfade haben nur mit dem [[GLOBAL|GER-How-to-PlayerAssociatedType]] Technologiebaum zu tun. Bzw. diese Werte Werte werden für das [[Umfragesystem|GER-Globalpoll]] benutzt.
Hier sei noch erwähnt, dass wenn die Technology als nicht GLOBAL ist, kann dieser Bereich komplett ignoriert bzw. gelöscht werden.

## TechnologyType
Der TechnoloyType wird unter dem Pfad **'TechnologyType'** deklariert.<br>
Diese Deklarierung hat interne Gründe. Sie helfen dem Plugin bei bestimmten Vorgängen, Abkürzungen zu nehmen, wenn bsp. gecheckt werden muss, ob der Spieler ein weiteres Level einer Technology freischalten kann/darf. Oder sie helfen auch für Hintergrundtask, wenn sie abgelaufende Technologien aussieben müssen.<br>
Es gibt die folgenden Werte:
* **SIMPLE** => Für permanente Technologien, welches maximales Level 1 ist. Bedeutet, diese Art von Technologie kann nur einmal freigeschaltet werden ohne dass sie jemals wieder ablaufen können.
* **MULTIPLE** => Für permanente Technologien, welches maximales Level unbegrenzt ist. Bedeutet, diese Art von Technologie können mehrere Level haben, welche jeweils nur einmal freigeschaltet werden können.
* **BOOSTER** => Für temporäre Technologien, welches maximales Level 1 ist. Bedeutet, diese Art von Technologie kann nur einmal freigeschaltet werden, bis zu dem Zeitpunkt wo sie abläuft und wieder freigeschaltet werden kann. Anmerkung! Dieser TechnologyType hat nichts mit den [[Externen Booster|GER-Extern-Booster]] zu tun. Der TechnologyType ist nur eine Namesdeklaration, während die Extenern Booster einen Vor-/Nachteil als permanenten oder temporären Effekt auf Tätigkeitsbelohnungen haben.
Anmerkung! Zu diesem Zeitpunkt gibt es keinen TechnologyType, welcher temporär und unbegrenzte Level hat.

## EntryQueryStatus
Um die nachfolgenden Bereiche des **RequirementToSee** oder des **RequirementToResearch** zu verstehen, kurz die Erklärung was was bedeutet.<br>
Bei den Technologien gibt es einen Wert welcher sich EntryQueryStatus nennt. Dieser wird hauptsächlich in der Datenbank genutzt.<br>
Er wird genutzt, damit das Plugin weiß, welcher Spieler schonmal welche Kategorie oder Technologie gesehen, erforschen kann oder erforscht hat. Dieser Wert hat auch großen Einfluss darauf, dass Abkürzungen in der Logik genommen werden kann, damit aufwendigere Prozesse nicht wieder und wieder laufen müssen wenn die GUI aufgerufen wird.<br>
Dieser hat folgende Werte:
* CANNOT_SEE_IT => Der Spieler hat die Anforderungen(ConditionQuery) nicht erfüllt um die Kategorie/Technologie sehen zu können..
* CAN_SEE_IT => Der Spieler hat die Anforderungen erfüllt um die Katergorie/Technologie sehen zu können, aber er hat die Anforderungen nicht erfüllt um diese erforschen/freischalten zu können.
* CAN_RESEARCH_IT => Der Spieler hat die Anforderung erfüllt um die Technologie erforschen/freischalten zu können. Hat dies nur nicht getan.
* HAVE_RESEARCHED_IT => Der Spieler hat die Technologie erforscht/freigeschaltet.

Aus diesen Werten kann man nun ableiten, in welchen der nachfolgenden Abschnitte man sich befindet.

## RequirementToSee
Der Part mit dem Pfad **'RequirementToSee'** gehört zu den Bestimmungen, welche genommen wird, wenn der Spieler das aktuelle Technology Level nicht erforscht hat. Diese soll nun determinieren, ob die Technology im GUI überhaupt vom Spieler gesehen werden kann.<br>
Folgende Pfade gehören in diesem Part zum allgemeinen Teil:
* **'ShowDifferentItemIfYouNormallyDontSeeIt'** => Ein Boolischer Wert (**true/false**), welcher bestimmt, ob der Spieler, falls er die Technology **nicht** sehen kann, dass ihm stattdessen ein andere Item angezeigt werden soll.
* **'[[ConditionQuery|GER-How-to-ConditionQuery]]'** => Ist die Anweisung in Textform, welche determiniert ob der Spieler diese Technology in der GUI sehen kann.

### NotSee 
Dieser Teil gehört zu dem Bereich, welcher dem Spieler nur angezeigt wird, wenn er es eigentlich es nicht sehen kann, ihm stattdessen aber ein anderes Item als Info in der GUI angezeigt wird.<br>
Die folgenden Pfade in der Datei mit dem Pfad **'ItemIfYouCannotSee'** inbegriffen, determinieren, wie das Item aussieht. Diese Einstellungen sind [[hier|GER-How-to-Items]] nachzulesen.

### To See
Dieser Teil gehört immer noch zum gleichen Bereich, wo das Plugin determiniert ob der Spieler, die Technology sehen kann. Jedoch geht es hier darum, dass der Spieler schon die Technology sehen kann, aber nicht erforschen kann.
Die folgenden Pfade in der Datei mit dem Pfad **'ItemIfYouCanSee'** inbegriffen, determineieren, wie das Item aussieht. Diese Einstellungen sind [[hier|GER-How-to-Items]] nachzulesen.

## RequirementToResearch
Dieser Bereich gilt dem, ob der Spieler die Technology erforschen/freischalten kann.
* **'[[ConditionQuery|GER-How-to-ConditionQuery]]'** => Ist hier nun zu Bestimmung, ob der Spieler, welcher zwar die Technology schon sehen kann, auch diese freischalten könnte.

### Kosten
Da es nun darum geht, dass der Spieler möglicherweise Technologien freischalten könnte, können auch nun Kosten für die Freischaltung determiniert werden.
* **'Costs.TTExp'** => Sind die Kosten als Formel oder Gleitkommazahl(Bspw. 15.68), welche für die Kosten der TTExp stehen. Dabei sind TTExp die internen Exp für das TT Plugin.
* **'Costs.VanillaExp'** => Sind die Kosten als Formel oder Ganzzahl(Bspw. 15), welche für die Kosten der Vanilla Exp stehen. Gemeint sind die Minecraft vanilla Exp. Welche man bspw. durch das Töten von Mobs bekommt etc.
* **'Costs.Money'** => Sind die Kosten als Formel oder Gleitkommazahl(BSpw. 15.68), welche für der Kosten in einer Währung stehen.
* **'Costs.Material'** => Sind die Kosten als Formel oder Ganzzahl mit dem jeweiligen Material. Die Formel oder Ganzzahl wird nach dem ';' geschrieben.
Anzumerken ist, dass die Kosten pro Level anzugeben sind. Ein Beispiel wäre:
```
Costs:
  TTExp:
    1: '100 * techlev + 50 * techacq + 25 * solo_researched_totaltech' #Für die Freischaltung von Level 1
    2: '100 * techlev + 50 * techacq + 25 * solo_researched_totaltech' #Für die Freischaltung von Level 2
```
Auch kann man natürlich für alle Level immer das gleiche angeben. Auch sind einfach nur Zahlen auch vollkommen in Ordnung, nur müssen diese Zahlen als Text in der Datei stehen. Bedeutet bspw.:
```
Costs:
  TTExp:
    1: '12500.0' #Hier bei TTExp eine Kommazahl
  VanillaExp:
    2: '12500' #Hier bei VanillaExp eine Ganzzahl
```
Der Unterschied, warum bei VanillaExp eine Ganzzahl anzugeben ist, ist Minecraft an sich. Denn Minecraft handhabt diese Exp als Ganzzahl. Sowie bei Materialien soll es klar sein, dass man nicht "halbe" Items abgeben kann.
Alle hier angegeben Formel können folgende Replacer beinhalten:
* techlev => Technologielevel, welches man freischalten möchte
* techacq => Technologielevel, welches man schon freigeschaltet hat
* solo_researched_totaltech => Anzahl aller freigeschalteten SOLO Technologien
* group_researched_totaltech => Anzahl aller freigeschalteten GROUP Technologien(Wenn man in keiner Gruppe ist, ist es gleich 0)
* global_researched_totaltech => Anzahl aller freigeschalteten GLOBAL Technologien
* group_level => Gruppenlevel der zugehörigen Gruppe(Wenn man in keiner Gruppe ist, ist es gleich 0)
* group_memberamount => Momentane Anzahl an Spieler in der zugehörigen Gruppe(Wenn man in keiner Gruppe ist, ist es gleich 0)
* group_membertotalamount => Maximale mögliche Anzahl an Spieler in der zugehörigen Gruppe(Wenn man in keiner Gruppe ist, ist es gleich 0)

### To Research
Der Bereich mit dem Pfad **'RequirementToResearch'** ist für das erforschen/freischalten zuständig.<br>
Dabei wird unter **'IfYouCanResearchIt'** pro zu erforschendem Level definiert, wie das GUI-Item aussehen soll. Bedeutet wenn bspw. **'IfYouCanResearchIt.1'** dort als Pfad steht, ist dies das Item für das erste Level der Technologie. Wie Items einzustellen sind kann [[hier|GER-How-to-Items]] nachgelesen werden.

### Researched
Unter dem gleiche Pfad **'RequirementToResearch'**, aber dem anderen unterliegenden Pfad **'ItemIfYouHaveResearchedIt'** wird alles deklariert, wie das Item aussehen soll, wenn der Spieler alle Level in der Technologie erforscht hat.

***

## Reward
Unter Belohnungen versteht man zwei Dinge. Einmal die Belohnungen welche bei der Erforschung/Freischaltung einmal ausgegeben werden und die Belohnung per Tätigkeit verteilt werden. Alles wird unter dem Pfad **'Rewards'** angegeben.

### Onetime Reward
Unter den einmaligen Belohnungen, sind die Belohnungen zu verstehen, die alleine beim Freischalten der Technologie aufkommen. Darunter zählt folgendes:

#### Recipes
Recipes (dt. Rezepte) sind die normalen Minecraft Rezepte, welche bspw. beim Crafting oder Brennen in Öfen Verwendung finden.<br>
Das Plugin handelt die Rezepte so (Standarteinstellung), als würde der Spieler kein einziges Rezept kennen. Und es verhindert auch aktiv, dass der Spieler Rezepte anwenden kann, wenn er nicht kennt(Vom Plugin aus gesehen).<br<
Folgende Rezepttypen gibt es:
* SHAPED => Gehört zu den Craftingrezepten in einem 2*2 oder 3*3 Raster, wobei hier die Position aller Eduktmaterialien festgeschrieben sind. Spitzhacke
* SHAPELESS => Gehört zu den Craftingrezepten in einem 2*2 oder 3*3 Raster, wobei hier die Position aller Eduktmaterialien **nicht** festgeschrieben sind. Bsp.: Feuerzeug
* CAMPFIRE => Gehört zu den Kochrezepten, wo man ein einem Lagerfeuer die Items kocht.
* FURNACE => Gehört zu den Kochrezepten, wo man in einem normalen Ofen die Items kocht/schmelzt etc.
* SMOKING => Gehört zu den Kochrezepten, wo man in einem Räucherofen die Items kocht.
* BLASTING => Gehört zu den Kochrezepten, wo man in einem Schmelzofen die Items schmilzt.
* SMITHING => Gehört zu den Schmiederezepten, wo man an einem Schmiedetisch die Item schmiedet.
* STONECUTTING => Gehört zu den Steinsägerezepten.
* ANVIL => Gehört zu den Ambossrezepten.
* BREWING => Gehört zu den Braurezepten.
* ENCHANTING => Gehört zu den Verzauberungrezpten.
* GRINDING => Gehört zu den Schleifsteinrezepten.

Nun ist Rezept nicht gleich Rezept. In Minecraft gibt es als Code **tatsächliche** Rezepte. Zu diesen Rezepten gehören:
* BLASTING
* CAMPFIRE
* FURNACE
* SHAPED
* SHAPELESS
* SMITHING
* SMOKING
* STONECUTTING
Alle diese Rezepte sind defakto tatsächlich vorhanden, und können im PluginOrdner **'Recipes'** nachvollzogen werden. Und wenn in der jeweiligen Datei der Pfad **'IsModified'** auf **'true'** steht, werden auch vom Administrator vollzogene Änderungen an Minecraft Rezepten akzeptiert. Dies bedeutet, dass man mit dem Plugin TT, vorhandene Minecraft Rezepte modifizieren kann **UND** neue Rezepte erstellen kann. Einzig alleine die Rezepte des **SMITHING** können weder geändert werden noch neue hinzuerstellt werden! Wie diese Rezepte heißen kann man ebenfalls in der Rezeptlisten-Datei finden.<br>
Zum erstellen von Rezepten, einfach in den jeweiligen Ordner der Rezepte eine neue Datei anlegen und von anderen Rezepten die Struktur übernehmen. Danach es zu den eigenen Vorlieben ändern.
Noch anzumerken ist die Schreibweise, wie "reale" Minecraftrezepte in den Datein zu schreiben sind:
```
Rewards:
  UnlockableRecipe:
    '1':
    - BLASTING:emerald_from_blasting_emerald_ore
    - CAMPFIRE:baked_potato_from_campfire_cooking
    - FURNACE:baked_potato
    - SHAPED:bow
    - SHAPELESS:bone_meal
    - SMITHING:netherite_hoe_smithing
    - SMOKING:baked_potato_from_smoking
    - STONECUTTING:quartz_stairs_from_quartz_block_stonecutting
```
Es wird immer pro Level deklariert. Was auch auffällt ist, dass nach dem **:** bei bspw. `FURNACE:baked_potato`, der Dateiname des jeweiligen Rezeptes vermerkt ist. Somit gibt es dem Plugin die Info, dass es ein Rezept aus dem FURNACE nehmen muss mit dem Dateiname **baked_potato**. Dateinamen der realen Rezepte sind klein zu schreiben!

Neben diesen "realen" Rezepten gibt es noch Rezepte, welche nicht als solchen in Minecraft bezeichnet werden.
* ANVIL
* BREWING
* ENCHANTING
* GRINDING
Neben dem Unterschied dass es diese "Rezepte" in Minecraft als solches eigentlich nicht gibt, so werden sie doch immer angewandt. Das Plugin hat dazu nun eine andere Schreibweise eingeführt, damit man auf diese Rezepte auch zugreifen kann.
```
Rewards:
  UnlockableRecipe:
    '1':
    - ANVIL:NETHERITE_HOE
    - BREWING:NETHER_WART
    - ENCHANTING:NETHERITE_HOE
    - GRINDING:NETHERITE_HOE
```
Es ist zu sehen, dass anstelle des **kleingeschriebenen** Rezeptes, dort **großgeschriebene** Materialsnamen verzeichnet sind. Und genau das ist der Punkt. Anderes wie bei den realen Rezepten, wie hier das Material erwartet, was als Ergebnis danach herauskommt (ANVIL & ENCHANTING) oder, welches als einzelnes Edukt hineingegeben wird(BREWING & GRINDING). 

Als letztes sei zu erwähnen, dass es auch Rezept gibt (Im Jargon sind das CraftComplexRecipe), die niemals angerührt werden können, da sie mit bestimmten Funktionen einher kommen:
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
Zusätzlich zu diesen einzelnen Rezepten, sind auch alle Rezepte, die für das Modifizieren von Rüstungsteilen auf Schmiedetischen sind(IM Jargon SmithingTrimRecipe), auch nicht modifizierbar oder berührbar. Quasi nur Vanilla. 

#### EnchantmentOffers
EnchantmentOffers (dt. Verzauberungsangebote) ist die Anzahl an möglichen Verzauberungsangebote an einem Verzauberungstisch bis zu einem Maximum von 3.<br>
Bedeutet, wenn der Spieler noch keine EnchantmentOffer als Belohnung bekommen hat, kann er ungeachtet dessen, ob der mit dem Verzauberungstisch interagieren kann, keine Verzauberung auswählen, weil keine Angeboten wird. Hat er dagegen bspw. ein EnchantmentOffer, wird das oberste Verzauberungsangebot "freigeschaltet" bzw. angeboten. Bspw.:
```
Rewards:
  UnlockableEnchantmentOffers:
    '1':
    - '1'
```

#### Enchantments
Enchantments (dt. Verzauberung) sind die Verzauberung, welche auf die Rüstungen und/oder Werkzeuge etc. platziert werden.<br>
Bedeutet, hier wird determiniert, welche Verzauberung per Verzauberungstisch auf dem zu verzauberten Item platziert werden kann. Sofern man mit dem Verzauberungstisch interagieren kann und mindestens ein Verzauberungsangebot besitzt.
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
Wieder wird pro Technologielevel unterschieden. Auch wird hier unterschieden, welches Werkzeug/Waffe/Rüstung etc. welche Verzauberung erhalten kann. Was keine Rolle spielt ist, ist welches Level die Verzauberung hinterher hat.

#### Command
#### Item
#### Modifier
#### ValueEntry

### Activity Reward
 
# Database Stuff
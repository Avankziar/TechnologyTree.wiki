Technology (dt. Technologie) ist eine Sammlung an Informationen. Diese bestimmen bspw. was in einer GUI angezeigt wird, welche Vor-/Nachteile man erhält etc. Die Technology ist einer [[SubCategory|GER-SubCategory]] untergeordnet.<br>
Technologien werden per Yaml-Datei-Format erstellt.

# Datei-Informationen
Als Basisinformation einer Technology gelten folgende Werte:
* Interner Name => Dies ist der Dateiname an sich(Also kein Pfad innerhalb der Datei!). Ohne Leerzeichen!
* **'Displayname'** => Ist der Pfad zu Anzeigename. Dieser wird als Wert für Befehle oder Chat benutzt.
* **'MaximalTechnologyLevelToResearch'** => Ist das maximale Level der Technology.
* **'PlayerAssociatedType'** => Der [[PlayerAssociatedType|GER-How-to-PlayerAssociatedType]] bestimmt, zu welchem Technologiebaum die Technologie gehört.
* **'GuiSlot'** => Bestimmt, auf welchem Platz das repräsentative Item in der Gui ist. (In der Gleichen SubCategory kann pro Slot natürlich 1 Technology sein. Bedeutet, sollte zwei oder mehrere Technologien diesen Platz beanspruchen, überschreiben sie sich einander.)
* **'IfBoosterDurationUntilExpiration'** => Ein Zeitformat (**'Xd-XH-Xm-Xs'**, dabei kann X jede Ganzzahl sein.) welche bestimmt, wenn die Technology als [[TechnologyType|GER-Technology#technologytype]] ein BOOSTER ist, wielange dieser hält bis er abläuft.  
* **'OverlyingSubCategory'** => Determiniert der Technology übergeordnete [[SubCategory|GER-SubCategory]].

# Global Technology
Ein spezieller Bereich der Technology ist der Pfad **'OnlyForGlobal'**, bzw. **'ForUninvolvedPollParticipants'**. Diese Pfade haben nur mit dem [[GLOBAL|GER-How-to-PlayerAssociatedType]] Technologiebaum zu tun. Bzw. diese Werte Werte werden für das [[Umfragesystem|GER-Globalpoll]] benutzt.
Hier sei noch erwähnt, dass wenn die Technology als nicht GLOBAL ist, kann dieser Bereich komplett ignoriert bzw. gelöscht werden.

# TechnologyType
Der TechnoloyType wird unter dem Pfad **'TechnologyType'** deklariert.<br>
Diese Deklarierung hat interne Gründe. Sie helfen dem Plugin bei bestimmten Vorgängen, Abkürzungen zu nehmen, wenn bsp. gecheckt werden muss, ob der Spieler ein weiteres Level einer Technology freischalten kann/darf. Oder sie helfen auch für Hintergrundtask, wenn sie abgelaufende Technologien aussieben müssen.<br>
Es gibt die folgenden Werte:
* **SIMPLE** => Für permanente Technologien, welches maximales Level 1 ist. Bedeutet, diese Art von Technologie kann nur einmal freigeschaltet werden ohne dass sie jemals wieder ablaufen können.
* **MULTIPLE** => Für permanente Technologien, welches maximales Level unbegrenzt ist. Bedeutet, diese Art von Technologie können mehrere Level haben, welche jeweils nur einmal freigeschaltet werden können.
* **BOOSTER** => Für temporäre Technologien, welches maximales Level 1 ist. Bedeutet, diese Art von Technologie kann nur einmal freigeschaltet werden, bis zu dem Zeitpunkt wo sie abläuft und wieder freigeschaltet werden kann. Anmerkung! Dieser TechnologyType hat nichts mit den [[Externen Booster|GER-Extern-Booster]] zu tun. Der TechnologyType ist nur eine Namesdeklaration, während die Extenern Booster einen Vor-/Nachteil als permanenten oder temporären Effekt auf Tätigkeitsbelohnungen haben.
Anmerkung! Zu diesem Zeitpunkt gibt es keinen TechnologyType, welcher temporär und unbegrenzte Level hat.

# EntryQueryStatus
Um die nachfolgenden Bereiche des **RequirementToSee** oder des **RequirementToResearch** zu verstehen, kurz die Erklärung was was bedeutet.<br>
Bei den Technologien gibt es einen Wert welcher sich EntryQueryStatus nennt. Dieser wird hauptsächlich in der Datenbank genutzt.<br>
Er wird genutzt, damit das Plugin weiß, welcher Spieler schonmal welche Kategorie oder Technologie gesehen, erforschen kann oder erforscht hat. Dieser Wert hat auch großen Einfluss darauf, dass Abkürzungen in der Logik genommen werden kann, damit aufwendigere Prozesse nicht wieder und wieder laufen müssen wenn die GUI aufgerufen wird.<br>
Dieser hat folgende Werte:
* CANNOT_SEE_IT => Der Spieler hat die Anforderungen(ConditionQuery) nicht erfüllt um die Kategorie/Technologie sehen zu können..
* CAN_SEE_IT => Der Spieler hat die Anforderungen erfüllt um die Katergorie/Technologie sehen zu können, aber er hat die Anforderungen nicht erfüllt um diese erforschen/freischalten zu können.
* CAN_RESEARCH_IT => Der Spieler hat die Anforderung erfüllt um die Technologie erforschen/freischalten zu können. Hat dies nur nicht getan.
* HAVE_RESEARCHED_IT => Der Spieler hat die Technologie erforscht/freigeschaltet.

Aus diesen Werten kann man nun ableiten, in welchen der nachfolgenden Abschnitte man sich befindet.

# RequirementToSee
Der Part mit dem Pfad **'RequirementToSee'** gehört zu den Bestimmungen, welche genommen wird, wenn der Spieler das aktuelle Technology Level nicht erforscht hat. Diese soll nun determinieren, ob die Technology im GUI überhaupt vom Spieler gesehen werden kann.<br>
Folgende Pfade gehören in diesem Part zum allgemeinen Teil:
* **'ShowDifferentItemIfYouNormallyDontSeeIt'** => Ein Boolischer Wert (**true/false**), welcher bestimmt, ob der Spieler, falls er die Technology **nicht** sehen kann, dass ihm stattdessen ein andere Item angezeigt werden soll.
* **'[[ConditionQuery|GER-How-to-ConditionQuery]]'** => Ist die Anweisung in Textform, welche determiniert ob der Spieler diese Technology in der GUI sehen kann.

## NotSee 
Dieser Teil gehört zu dem Bereich, welcher dem Spieler nur angezeigt wird, wenn er es eigentlich es nicht sehen kann, ihm stattdessen aber ein anderes Item als Info in der GUI angezeigt wird.<br>
Die folgenden Pfade in der Datei mit dem Pfad **'ItemIfYouCannotSee'** inbegriffen, determinieren, wie das Item aussieht. Diese Einstellungen sind [[hier|GER-How-to-Items]] nachzulesen.

## To See
Dieser Teil gehört immer noch zum gleichen Bereich, wo das Plugin determiniert ob der Spieler, die Technology sehen kann. Jedoch geht es hier darum, dass der Spieler schon die Technology sehen kann, aber nicht erforschen kann.
Die folgenden Pfade in der Datei mit dem Pfad **'ItemIfYouCanSee'** inbegriffen, determineieren, wie das Item aussieht. Diese Einstellungen sind [[hier|GER-How-to-Items]] nachzulesen.

# RequirementToResearch
Dieser Bereich gilt dem, ob der Spieler die Technology erforschen/freischalten kann.
* **'[[ConditionQuery|GER-How-to-ConditionQuery]]'** => Ist hier nun zu Bestimmung, ob der Spieler, welcher zwar die Technology schon sehen kann, auch diese freischalten könnte.

## Kosten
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

## To Research
Der Bereich mit dem Pfad **'RequirementToResearch'** ist für das erforschen/freischalten zuständig.<br>
Dabei wird unter **'IfYouCanResearchIt'** **pro zu erforschendem Level definiert**, wie das GUI-Item aussehen soll. Bedeutet wenn bspw. **'IfYouCanResearchIt.1'** dort als Pfad steht, ist dies das Item für das erste Level der Technologie. Wie Items einzustellen sind kann [[hier|GER-How-to-Items]] nachgelesen werden.

## Researched
Unter dem gleiche Pfad **'RequirementToResearch'**, aber dem anderen unterliegenden Pfad **'ItemIfYouHaveResearchedIt'** wird alles deklariert, wie das Item aussehen soll, wenn der Spieler alle Level in der Technologie erforscht hat.

***

# Reward
Unter Belohnungen versteht man zwei Dinge. Einmal die Belohnungen welche bei der Erforschung/Freischaltung einmal ausgegeben werden und die Belohnung per Tätigkeit verteilt werden. Alles wird unter dem Pfad **'Rewards'** angegeben.

## Onetime Reward
Unter den einmaligen Belohnungen, sind die Belohnungen zu verstehen, die alleine beim Freischalten der Technologie aufkommen. Darunter zählt folgendes:

### Recipes
Recipes (dt. Rezepte) sind die normalen Minecraft Rezepte, welche bspw. beim Crafting oder Brennen in Öfen Verwendung finden.<br>
Das Plugin handelt die Rezepte so (Standarteinstellung), als würde der Spieler kein einziges Rezept kennen. Und es verhindert auch aktiv, dass der Spieler Rezepte anwenden kann, wenn er nicht kennt(Vom Plugin aus gesehen).<br>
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
Alle diese Rezepte sind defakto tatsächlich vorhanden, und können im PluginOrdner **'Recipes'** nachvollzogen werden. Und wenn in der jeweiligen Datei der Pfad **'IsModified'** auf **'true'** steht, werden auch vom Administrator vollzogene Änderungen an Minecraft Rezepten akzeptiert. Dies bedeutet, dass man mit dem Plugin TT, vorhandene Minecraft Rezepte modifizieren kann **UND** neue Rezepte erstellen kann. Einzig alleine die Rezepte des **SMITHING** können weder geändert werden noch neue hinzuerstellt werden! (Minecraft hat die so umgeändert, dass eine Configbasierender Zugriff und Änderung, andere temporäre Schmiederezepte nicht mehr funktionieren würden.) Wie diese Rezepte heißen kann man ebenfalls in der Rezeptlisten-Datei finden.<br>
Was auch zu erwähnen ist, ist dass man bitte für neue Rezept **NICHT** den Vorlaut **'minecraft-'** nutzt. Sondern ein eigene Deklarierung, welche mit dem eigenlichen Rezeptnamen mit einem Bindestrich getrennt ist!<br>
Zum erstellen von Rezepten, einfach in den jeweiligen Ordner der Rezepte eine neue Datei anlegen und von anderen Rezepten die Struktur übernehmen. Danach es zu den eigenen Vorlieben ändern.
Noch anzumerken ist die Schreibweise, wie "reale" Minecraftrezepte in den Dateien zu schreiben sind:
```
Rewards:
  UnlockableRecipe:
    '1':
    - BLASTING:minecraft-emerald_from_blasting_emerald_ore
    - CAMPFIRE:minecraft-baked_potato_from_campfire_cooking
    - FURNACE:minecraft-baked_potato
    - SHAPED:minecraft-bow
    - SHAPELESS:minecraft-bone_meal
    - SMITHING:minecraft-netherite_hoe_smithing
    - SMOKING:minecraft-baked_potato_from_smoking
    - STONECUTTING:minecraft-quartz_stairs_from_quartz_block_stonecutting
```
Es wird immer pro Level deklariert. Was auch auffällt ist, dass nach dem **:** bei bspw. `FURNACE:minecraft-baked_potato`, der Dateiname des jeweiligen Rezeptes vermerkt ist. Somit gibt es dem Plugin die Info, dass es ein Rezept aus dem FURNACE nehmen muss mit dem Dateiname **minecraft-baked_potato**. Dateinamen der realen Rezepte sind klein zu schreiben! Das **'minecraft-'** könnte ihr übrigens weglassen (Gilt nur für Minecraft native Rezepte). Es wird im Code automatisch hinzugefügt.

Neben diesen "realen" Rezepten gibt es noch Rezepte, welche nicht als solchen in Minecraft, aber im Plugin, bezeichnet werden.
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
Es ist zu sehen, dass anstelle des **kleingeschriebenen** Rezeptes, dort **großgeschriebene** Materialsnamen verzeichnet sind(Und auch immer ohne den Zusatzt 'minecraft-'). Und genau das ist der Punkt. Anderes wie bei den realen Rezepten, wird hier das Material erwartet, was als Ergebnis danach herauskommt (ANVIL & ENCHANTING) oder welches als einzelnes Edukt hineingegeben wird (BREWING & GRINDING). 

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

### EnchantmentOffers
EnchantmentOffers (dt. Verzauberungsangebote) ist die Anzahl an möglichen Verzauberungsangebote an einem Verzauberungstisch bis zu einem Maximum von 3.<br>
Bedeutet, wenn der Spieler noch keine EnchantmentOffer als Belohnung bekommen hat, kann er ungeachtet dessen, ob der mit dem Verzauberungstisch interagieren kann, keine Verzauberung auswählen, weil keine Angeboten wird. Hat er dagegen bspw. ein EnchantmentOffer, wird das oberste Verzauberungsangebot "freigeschaltet" bzw. angeboten. Bspw.:
```
Rewards:
  UnlockableEnchantmentOffers:
    '1':
    - '1'
```

### Enchantments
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
Wieder wird pro Technologielevel unterschieden. Auch wird hier unterschieden, welches Werkzeug/Waffe/Rüstung (Material) etc. welche Verzauberung erhalten kann. Was keine Rolle spielt ist, ist welches Level die Verzauberung hinterher hat.

Sollte man noch **keine** Verzauberung auf Item platzieren können, so wird automatisch der **Fluch des Verschwindens** angegeben.<br>
Wenn dann verzaubert wird, werden alle Verzauberungen, welche theoretisch platziert werden sollen, gecheckt, ob der Spieler diese auch erhalten kann. Wenn nicht, werden diese entfernt.

### Command
Command (dt. Befehl) ist eine Anweisung, welche Befehle beim Freischalten der Technologien ausgeführt werden sollen. Auch wieder per Technologielevel aufgetrennt.
```
Rewards:
  Command:
  '1':
   - spigot:int:warp %player% %value%
   - bungee:double:warp %player% %value%
```
Folgende Bedeutungen existieren:
* Zeile 1 deutet darauf hin, dass es ein Befehl für die Spigot Ebene ist. Dazu das `int` weißt darauf hin, dass für den Replacer %value% eine Ganzzahl zu nutzen ist. Es wird dabei immer abgrunden auf die untere nächste Ganzzahl. Aus bspw. 15.889 wird 15.
* Zeile 2 deutet darauf hin, dass es ein Befehl für die Bungee Ebene ist. Dazu das `double` weiß darauf hin, dass für den Replacer %value% eine Gleitkommazahl erwartet wird. Bspw. 15.889 etc.
Es ist anzumerken dass es **immer** ein Konsolenbefehl ist. Sonst könnte es ja jeder Spieler immer ausführen.

### Item
Beim Item wird einfach das deklarierte Item-Datei im Item-Ordner gesucht und mit der Anzahl verrechnet und dem Spieler gegeben. Sollte der Spieler ein volles Inventar haben, wird der Rest einfach gedroppt.
```
Rewards:
   Item:
     1:
     - sword_y:64
```
Bedeutet hier, die Datei mit dem Namen **'sword_y'**.yml wird gesucht und mit einer Anzahl von 64 mal dem Spieler gegeben. Es sollte nur mit dem Material MaxStack gearbeitet werden. Aka für Eier nicht mehr al 16 Stück oder Erde nicht mehr als 64 Stück.

### Modifier
_Erklärung folgt..._

### ValueEntry
_Erklärung folgt..._

## Activity Reward
Activity Reward (dt. Tätigkeitsbelohnungen) sind Belohnungen, welche für das Ausführen von Tätigkeiten mit speziellem Werkzeug auf einem speziellen Block/Mob ausgeführt werden.

### Interactions
Interactions (dt. Interaktionen) sind im eigentlichen Sinn der größte Teil dieser Tätigkeitsbelohnungen. Sie determinieren, wieviel TTExp, VanillaExp, Geld und ausgeführte Befehle für welche Tätigkeit mit welchen Material/Mob und mit welchem Werkzeug ausgeführt werden. Wenn im Zuge dieser und der nachfolgenden Erklärungen von Werkzeug gesprochen wird, meint man die [[ToolType|GER-How-to-ToolType]].<br>
Folgende Deklarierungsform muss eingehalten werden. Jeder Abschnitt wird durch ein **:** (Doppelpunkt) getrennt. Die ersten drei Werte sind **nicht optional** und **müssen in exakt dieser Reihenfolge** aufgeschrieben sein:
* [[EventType|GER-How-to-EventType]] => Die Tätigkeit an sich. Oder anderes gesagt, was wird gemacht.
* Blockmaterial => Welcher Blockmaterial für die Tätigkeit gemeint ist. **Falls es sich um ein Mob handelt**, wird dieser Teil als **null** (das Wort, nicht die Zahl) deklariert.
* EntityType => Welches Mob für die Tätigkeit gemeint ist. **Falls es sich um ein Block handelt**, wird dieser Teil als **null** (das Wort, nicht die Zahl) deklariert.
Nach diesen drei Werten sind alle nachfolgenden Wert **optional**. Die Reihenfolge ist ebenso egal:
* [[ToolType|GER-How-to-ToolType]] => Welches Werkzeug in dieser Tätigkeit mit inbegriffen ist. Falls das Item, was gemeint ist, nicht in der ToolType Liste aufkommt ist immer **HAND** gemeint.
* CanAccess => Beschreibt den Wahrheitswert für einen Zugriff. Dieser Wert wird nur bei einer Negation wichtig. Da er sonst, selber wenn er nicht aufgeschrieben ist immer **true** ist. (Man kann ihn aber natürlich zu Verdeutlichung auch aufschrieben)
* TTExp => Die zu erhalten TTExp bei einer erfolgreichen Ausführung. Man merkt an, dass für TTExp, VanillaExp, Geld und Befehle alle Werte sind mit anderen Belohnungen exakt gleichen Typus Additional verhalten. Aka wenn in einer anderen Technologie diese exakten Werte nochmal vorkommen, wird beide zusammen gezählt als Belohnung.
* VanillaExp => Geschrieben als **vaexp**. Die zu erhaltenen Vanilla Exp bei erfolgreicher Ausführung.
* Geld => Hier wird in Währungen unterschieden. Dabei wird der Term **'vault'** für eine Vault Economy Plugin benutzt. Für eine IFH Economy Plugin kann dann bspw. **'dollar'** oder ähnliches genommen werden. Aka wie der Interne Name der Währung ist. Wenn **'default'** genommen wird, wird die Standart Währung im IFH System genommen.
* Befehle => Hier wird nicht nur welcher Befehl es ist deklariert, sondern auch noch ob er für Spigot oder Bungeecord ist und wieviel der Wert ingesamt ist.
Hier folgt nun ein Beispiel mit allen möglichen Angaben:
```
Rewards:
  UnlockableInteractions:
    1:
    - BREAKING:DIRT:null:tool=HAND:canAccess=true:ttexp=0.5:vaexp=20:vault=1.0:cmd=spigot,int,give %player% DIAMOND %value%=1.0
    - KILLING:null:COW:tool=WOODEN_SWORD:canAccess=true:ttexp=1.23:vaexp=1:default=1.0
    - INTERACT:CRAFTING_TABLE:null
```
* In der Zeile 1 soll man Erde (DIRT) abbauen (BREAKING) mit der Hand (HAND). Man bekommt dafür 0.5 TTExp, 20 VanillaExp, 1 Geld im Vault Währungssystem sowie soll für Spigot ein /give Avankziar DIAMOND 1 aufgeführt werden. Das **int** weißt auf eine Ganzzahl hin.
* In der Zeile 2 soll man Kühe (COW) töten (KILLING) mit einem und nur einem Holzschwert (WOODEN_SWORD). Es gibt 1.23 TTExp, 1 Vanilla Exp und IFH Standart Währung von 1.0 Geld.
* In der Zeile 3 ist eine generelle Zugriffserlaubnis deklariert. Bedeutet, dass man dadurch nun mit diesem Block interagieren kann. (Gibt es auch für Mobs). Nur bekommt man hier kein Geld oder sonstiges. (Was auch gehen würde).

### DropChance
DropChance ist mit anderen Worten ausgedrückt, mit welcher Wahrscheinlichkeit, bei welcher Tätigkeit und mit welchem Werkzeug, Items droppen. Da von den Standarteinstellungen her, keine Vanilla Drops droppen. Bedeutet, wenn man mit der Hand oder anderem bspw. Holzbretter abbaut, droppen diese nur, wenn es hier deklariert wurde und man diese Technologie hat.<br>
Man deklariert sie folgendermaßen:
```
Rewards:
  DropChance:
    '1':
    - BREAKING:HAND:OAK_LOG:null:mat=OAK_LOG:1:1.0
    - BREAKING:HAND:OAK_LOG:null:mat=OAK_LOG:2:0.5
```
Die angegebene Werte bedeuten folgendes:
* [[EventType|GER-How-to-EventType]] => Der EventType bei was etwas droppen soll.
* [[ToolType|GER-How-to-ToolType]] => Bei welchem Werkzeug soll etwas droppen.
* Bei welchem Blockmaterial oder ein danach bei welchem Mob soll etwas droppen. Diese schließen sich jeweils aus. Ist das eine deklariert, wird das andere automatisch **null**
* Welches Material (**mat=**) oder Item (**item=**, aus dem Items Ordner) soll droppen.
* Wieviel soll droppen.
* Mit welcher Wahrscheinlichkeit soll etwas droppen. (1.0 gleich 100%, siehe [[hier|GER-Technology#dropchance-formula]])
Das sorgt dafür, dass man die komplette Freiheit hat, einzustellen, was wann und wo droppen soll.<br>
Im übrigen, braucht man auch nicht bei der Menge von 1 starten. Man muss aber bedenken, dass wenn der Spieler die jetztige Wahrscheinlichkeit nicht geschafft hat, bekommt er die Anzahl von der vorherigen (Falls eine vorhanden war).

### SilkTouch DropChance
Die SilkTouch DropChance ist im Endeffekt wie die normale DropChance. Mit dem einzigen Unterschied, dass hier nur diese ausgegeben werden, sollte der Spieler mit einem Werkzeug die Tätigkeit verrichtet haben, welche **'Behutsamkeit'** hat.<br>
Der Pfad ist **'SilkTouchDropChance'**. Alles andere verhält sich wie bei der DropChance.

#### DropChance Formula
Bei den DropChancen wird mit verschiedenen Faktoren kalkuliert, ob der Spieler die Wahrscheinlichkeit bestanden hat.<br>
Der Ablauf ist folgendermaßen:<br>
* Zuerst wird unterschieden, ob das Werkzeug, welches benutzt wurde, Behutsamkeit hat. (Falls man denn eines benutzt hat). Da wird sofort die beiden Dropchancen getrennt, jedoch der weitere Ablauf bleibt der gleiche. Man greift am ende nur auf andere Items/Materialien zum Droppen zu.
* Danach wird das Glückseffekt des Spielers kontrolliert. Der Glückseffekt kann man nur über einen Befehl oder einen Trank bekommen, welcher selbst nur im  Creative existiert.
* Danach werden Externe Booster mit aufgeschrieben.
* Nun wird die Verzauberungen Plünderung(Waffen)/Glück(Werkzeuge)/Glück des Meeres(Angel) bestimmt. Je nachdem was nun gerade gemacht hat. Das nennen wir hier mal GlücksVerzauberung.

Sollte nun der GlücksEffekt(Ef) und die GlücksVerzauberung(Vz vorhanden sein, aka über 0 (Effektstufe min. 1 und Verzauberungslevel min. 1), wird folgendes angewandt:<br>
BaseChance = in der Datei angegebene Wahrscheinlichkeit<br>
ExternBooster = externe Booster, welche durch Befehle vergeben werden<br>
![DropChance Formula All](https://github.com/Avankziar/TechnologyTree/assets/48923414/ebd1539f-dfa6-4be3-97cc-adacdfa30eac)

Sollte nur Glücksverzauberung über 0 sein:<br>
![DropChance Formula Enchantment](https://github.com/Avankziar/TechnologyTree/assets/48923414/ed61687a-bbe7-4649-9b6b-4afff6f4661a)

Und für nur Glückseffekte:<br>
![DropChance Formula Only PotionEffect](https://github.com/Avankziar/TechnologyTree/assets/48923414/8f2b6699-f42b-47e4-b91d-90b4928e8476)
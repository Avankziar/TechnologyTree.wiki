Technology (dt. Technologie) ist eine Sammlung an Informationen. Diese bestimmen bspw. was in einer GUI angezeigt wird, welche Vor-/Nachteile man erhält etc. Die Technology ist einer [[SubCategory|GER-SubCategory]] untergeordnet.<br>
Technologien werden per Yaml-Datei-Format erstellt.

* **''** => 

# Datei-Informationen
## Base
Als Basisinformation einer Technology gelten folgende Werte:
* Interner Name => Dies ist der Dateiname an sich. Ohne Leerzeichen!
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

## Not See

## To See

## To Research

## Researched

## Reward

## Database Stuff
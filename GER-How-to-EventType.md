Ein EventType ist die interne Bezeichnung für eine Tätigkeit. Die Liste aller [EventTypen](https://github.com/Avankziar/TechnologyTree/blob/main/src/main/java/me/avankziar/tt/spigot/objects/EventType.java) findet sich hier.

Stand 05.05.2024 ist die Liste wie folgend:
* BREAKING => Abbauen von Blöcken
* BREEDING => Das Paaren von Mobs. (Bei der Paarung sowie beim Füttern wird es vergütet. Intern sind es aber zwei verschiedene Events)
* BREWING => Brauen von Tränken.
* BUCKET_EMPTYING => Leeren von gefüllten Eimer.
* BUCKET_FILLING => Füllen von Eimer (Keine Milch).
* COLD_FORGING => Das Schmieden am Amboss. Bspw. Diamantspitzhacke mit einem Diamanten oder einen verzauberten Buch.
* COMPOSTING => Das einfüllen von Biomaterie in den Komposter.
* COOKING => Das Kochen an einem Lagerfeuer.
* CRAFTING => Das Herstellen von Items, per 2*2 oder 3*3 Herstellungsfeld.
* CREATE_PATH => Das Erstellen von Erdwegen.
* DEBARKING => Das Entrinden von Baumstämmen.
* DRYING => Das Aufsaugen von Wasser mit einem "noch" trockenen Schwamm.
* DYING => Das Sterben des Spielers.
* ENCHANTING => Das Verzaubern an einem Verzauberungstisch.
* EXPLODING => Das Explodieren von TNT.
* FERTILIZING => Das Anwenden von Knochenmehl auf Erde etc.
* FISHING => Fischen mit einer Angel. Sollte ein Fisch gefangen werden, muss hier das Entity berücksichtig werden. Sonst bei einem Schatz etc. das Item an sich.
* GRINDING => Die Nutzung des Schleifsteins.
* HARMING => Das Verletzten eines Mobs oder Spielers.
* HARVESTING => Das Einsammeln bei Süßbeeren.
* IGNITING => Das Zündeln mit einem Feuerzeug.
* ITEM_BREAKING => Das Brechen von einem Item mit einer Haltbarkeit.
* ITEM_CONSUME => Das Konsumieren von Essen.
* INTERACT => Das Interagieren mit Werkbänken, Amboss etc. Das Anklicken von Mobs/NPC/Spieler mit der leeren Hand.
* KILLING => Das Töten eines Mobs/Spieler.
* MELTING => Das Schmelzen/Kochen an einem Ofen.
* MILKING => Das Melken einer Kuh/Ziege/Pilzkuh.
* PLACING => Das Setzten von Blöcke.
* RENAMING => Das Umbenennen von Items am Amboss.
* SHEARING => Das Scheeren von Schafen.
* SHEEP_DYE => Das Einfärben von Schafen. Zählt nur, wenn eine andere Farbe genutzt wird, als das Schaf schon hat.
* SMELTING => Das Schmelzen an einem Schmelzofen.
* SMITHING => Das Schmieden am Schmiedetisch.
* SMOKING => Das Kochen an einem Räucherofen.
* STONECUTTING => Das Benutzen der Steinsäge.
* TAMING => Das Zähmen von Tieren.


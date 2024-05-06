Registered Blocks (dt. Registrierte Blöcke) ist eine Methode, um zu determinieren, welcher Spieler mit welchem Block etwas gemacht hat.<br>
Folgende Blöcke werden registriert:
* Braustand
* Lagerfeuer
* Öfen
* Schmelzöfen
* Räucheröfen

Durch jeweils eine Permission, welche in der commands.yml Datei verzeichnet ist, lässt sich bestimmen, wieviel Blöcke ein Spieler maximal registrieren darf. Sollte er das Limit erreicht haben und einen neuen Block anklicken um mit ihm zu interagieren, so wird der Zugriff verweigert.<br>
Sollte ein schon registrierter Block abgebaut werden (Wer was abbauen darf, check das Plugin NICHT!), wird der Eintrag entfernt und man kann einen neuen registrieren.

# Einstellungen
Durch die Config-Datei Pfad **'Gamerule.UseVanilla.AccessTo.XXX'** (XXX kann durch die registrierbaren Blöcke getauscht werden) lässt sich mit dem Wert **'true'** immer auf die Blöcke zugreifen, jedoch wird der Block NICHT registriert!<br>
**'Do.Block.OverrideAlreadyRegisteredBlocks'** mit dem Wert **'true'** lassen sich registrierte Blöcke von anderen Spieler überschreiben.
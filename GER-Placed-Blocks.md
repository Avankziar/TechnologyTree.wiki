Um zu verhindern, dass Spieler für das Abbauen eines von einem Spieler gesetzten Blockes, wieder vergütet werden, gibt es die Mechanik der **Placed Blocks** (dt. gesetzte Blöcke).<br>
Diese Mechanik läuft anderes als andere Mechaniken welche eine Datenbank benötigen nicht über die MySQL sondern über eine SQLite. SQLite ist eine Dateibasierende Datenbank. Dies sorgt dafür, dass auf jedem Server eine eigene Datei dafür erstellt wird. Es gibt eine Nachteile aber auch Vorteile, warum genau diese Speichermethode genau für **Placed Blocks** genommen wurde.<br>

# Nachteile
Ein theoretischer Nachteil wäre, dass dies nicht Serverübergreifend wäre. Da ja aber auf jedem Server eine Datei existiert, kann man das vernachlässigen.<br>.
Ein weiterer wäre, das SQLite Speicher, womit dieser umgehen kann, begrenzt ist. Faustregel sind etwa 64 mb. Dem entgegen ist die eingesetzte Tabelle mit wenigen, aber wichtigen Werten besetzt.

# Vorteile
Der ausschlaggebende Vorteil ist die Schnelligkeit, wie Daten abgefragt werden können. Dies sorgt dafür, dass auch bei jedem BlockBreakEvent und BlockPlaceEvent diese Daten abgefragt werden können. Anderes wäre auch somit diese Mechanik nicht umsetzbar gewesen, da MineCraft MetaDaten auf Blöcke nicht erlaubt. Nur auf Items.

# Einstellungen
Die Mechanik hat in der Config-Datei einige Einstellungsmöglichkeiten.<br>
Einmal der Zeitzyklus welcher mit dem Pfad **'Do.DeleteExpirePlacedBlocks.TaskRunInMinutes'** gesteuert werden kann, um veraltete gesetzte Blöcke wieder aus der Datenbank gelöscht werden können.<br>
Der Pfad **'Do.Reward.Placing.TrackPlacedBlock'** aktiviert oder deaktiviert die Mechanik. Somit kann auch die multiple Vergütung von Blöcken genutzt werden, wenn man dass dann möchte.<br>
Desweitern wird durch **'Do.Reward.Placing.PlacedBlockExpirationDate'** das Ablaufdatum errechnet. Standartgemäß ist ein Jahr eingestellt.<br>
Durch **'Do.Reward.Placing.IfBlockIsManuallyPlacedBefore_RewardItByBreaking'** kann man trotzdem die Spieler vergüten lassen, auch wenn es ein gesetzter Block war.
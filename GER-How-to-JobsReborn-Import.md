Das Plugin TT ist in der Lage, Erfahrungen von dem Plugin JobsReborn in TTExp zu importieren und umzuwandeln.<br>
Damit das geschehen kann, müssen die Daten von JobsReborn auf der gleichen MySQL Datenbank liegen, wie TT.<br>
Sowie muss in der Config zwei Dinge eingetragen werden:
* Der Pfad **'Do.Import.JobsReborn.Active'** muss auf **'true'** stehen. Damit der Import aktiv ist.
* Der Pfad **'Do.Import.JobsReborn.MaxJobsPerPlayer'** muss die korrekte Angabe enthalten, wieviele Jobs der Spieler vorher halten konnte. Dies ist für die Berechnung von JobsReborn wichtig.

Ein Backup der JobsReborn Daten nicht vergessen!
Wenn alles eingestellt ist, wird beim Joinen des Spielers nun nach dessen Infos im JobsReborn Plugin gesucht. Wenn der Spieler gefunden wird, werden die Erfahrungen aller jemals besessen Jobs ausgewertet und dem Spieler als TTExp gutgeschrieben. Danach wird der Spieler aus dem JobsReborn Daten gelöscht.
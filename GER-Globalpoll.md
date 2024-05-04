# Einführung
Der Globalpoll (dt. Globale Umfrage) ist eine Mechanik für den Globalen Technologiebaum.<br>
Anderes wie bei den [[PlayerAssociatedType|GER-How-to-PlayerAssociatedType]] **SOLO** oder **GROUP** muss es irgendein System geben wie alle Spieler miteinander entscheiden können, welche Technologie bei **GLOBAL** freigeschaltet wird.

Damit das klappt wird ein Umfragesystem genutzt. Der Gedanke ist aber, dass man nicht unbedingt mitentscheiden muss um bestimmte Vorteile zu bekommen. Denn solange ein Spieler für eine Technologie abstimmt, wird eine Technologie genommen.

# Ablauf
Die Umfrage sollte nur auf einem Server gesteuert und ausgewertet werden. Dazu kann man den Config-Boolean **'Do.TechnologyPoll.ProcessPollOnMainServer'** nutzen. Auf **'True'** wird der Server die Umfrage auswerten.

Spieler haben in bestimmten Zyklen Zeit ihre Stimme für eine Technologie in dem Globalen Technologiebaum abzugeben. Damit alles fair ist, müssen Kosten, die für die gewählte Technologie anfallen vollständig beim Wählen entrichtet werden.<br>
Sobald die Frist abgelaufen ist, werden die abgegeben Stimmen gezählt und die Technologie mit den meisten Stimmen wird genommen. Sollten zwei oder mehrere Technologien gleich viele Stimmen haben, so wird die Technologie genommen, welche zeitlich die erste Stimme bekommen hat.<br>
Nachdem die Technologie ausgewählt wurde, werden bei allen Teilnehmer die vorherigen Kosten der gewählten Technologie erstattet. Ist dies passiert, werden die Kosten der gewählten Technologie auf alle aufgeteilt.<br>
Bsp. Sollten 20 Spieler gewählt haben, zahlt jeder nur 1/20 des Preises.

Alle Teilnehmer erhalten nun die vollen Vorteile der ausgewählten Technologie.<br>
Für alle die nicht teilgenommen haben gibt einen Anteil an den Vorteile. Wie diese aussehen lässt sich in jeder Technologie Datei nachlesen unter dem Pfad **'OnlyForGlobal.ForUninvolvedPollParticipants'**.<br>
Alle nachfolgenden Werte determinieren in Prozent, wieviel die Nicht-Teilnehmer von den Vorteilen erhalten. Mehr dazu weiter unten.<br>
Nach dem alles abgelaufen ist, bekommen alle anwesenden Spieler eine Nachricht und es kann erneut gewählt werden.

# Vorteile für Nicht-Teilnehmer
Bitte folgt der Verlinkung um zu erfahren was mit den [[Vergütungen|GER-Technology#Vergütung]] auf sich hat.<br>
Sollte einer der Werte nicht in der Technologie-Datei stehen, wird immer 100.0 Prozent angenommen.<br>
Folgende Werte sind einstellbar:
* RewardUnlockableInteractionsInPercent => Für die UnlockableInteraction. Trifft auf alle dort getroffenen Vergütungen zu. Möglich von **0.0 bis 100.0 Prozent**.
* RewardRecipesInPercent => Für die Rezepte. Da man Rezepte nur freischalten oder nicht freischalten kann geht nur **0.0 oder 100.0 Prozent**.
* RewardDropChancesInPercent => Für die normale DropChance. Dabei wird aber nur die Wahrscheinlichkeit modifiziert nicht die Anzahl. Bspw. wenn nur 20.0 % eingestellt sind und es wurden aber eine Wahrscheinlichkeit von 80% angegeben, wird es 0.2*0.8 = 0.16 aka 16% Wahrscheinlichkeit. Möglich von **0.0 bis 100.0 Prozent**.
* RewardSilkTouchDropChancesInPercent => Für die Behutsamkeit DropChance. Siehe normale DropChance.
* RewardEnchantmentOffersInPercent => Für die Verzauberungsangebote. Da es nur ganze Zahlen erlaubt ist nur möglich **0.0 oder 100.0 Prozent**.
* RewardEnchantmentsInPercent => Für das Level der möglichen Verzauberungen. Da es nur ganze Zahlen erlaubt ist nur möglich **0.0 oder 100.0 Prozent**.
* RewardCommandsInPercent => Für alle Werte in Belohnungsbefehlen. Beachte diese werden direkt beim freischalten getriggert. Oder falls Spieler offline sind, das nächste Mal wenn Sie online kommen. (Achtung! Sollte die Globale Technologie als Temporäre Technologie geschrieben sein, wird der Spieler keine Belohnungen bekommen, sollte er erst nach dem Auslaufen online kommen!) Möglich von **0.0 bis 100.0 Prozent**.
* RewardItemsInPercent => Für alle Werte in Belohnungsitems. Beachte diese werden direkt beim freischalten getriggert. Oder falls Spieler offline sind, das nächste Mal wenn Sie online kommen. (Achtung! Sollte die Globale Technologie als Temporäre Technologie geschrieben sein, wird der Spieler keine Belohnungen bekommen, sollte er erst nach dem Auslaufen online kommen!) Möglich von **0.0 bis 100.0 Prozent**.
* RewardModifiersInPercent => Für alle Werte der Modifier. Beachte diese werden direkt beim freischalten getriggert. Oder falls Spieler offline sind, das nächste Mal wenn Sie online kommen. (Achtung! Sollte die Globale Technologie als Temporäre Technologie geschrieben sein, wird der Spieler keine Belohnungen bekommen, sollte er erst nach dem Auslaufen online kommen!) Möglich von **0.0 bis 100.0 Prozent**.
* RewardValueEntryInPercent => Für alle Werte in ValueEntry. Beachte diese werden direkt beim freischalten getriggert. Oder falls Spieler offline sind, das nächste Mal wenn Sie online kommen. (Achtung! Sollte die Globale Technologie als Temporäre Technologie geschrieben sein, wird der Spieler keine Belohnungen bekommen, sollte er erst nach dem Auslaufen online kommen!) Möglich von **0.0 bis 100.0 Prozent**.

# Auswertungszyklus
Die Auswertung der Umfrage kann sehr speziell gesteuert werden.<br>
In der Config-Datei ist der Pfad **'Do.TechnologyPoll.DaysOfTheMonth_ToProcessThePoll'** dazu gedacht.<br>
Im Endeffekt kann man dort zwei Formate angeben:
1. **'Uhrzeit':'Tag der Woche in Großbuchstaben und in Englisch':'Woche im Monat'**<br>
Bsp.: **'20-00:SUNDAY:FIRST'** beschreibt, dass es um 20:00 am ersten Sonntag des Monats ausgeführt werden soll. Dabei ist 'SUNDAY' mit jedem Wochentag ersetztbar sowie 'FIRST' kann 'SECOND', 'THIRD', 'FOURTH' und 'FIFTH' werden, da man im Monat nicht 28 Tage (oder 4 Wochen) sondern 30,4 Tage (oder 4,34 Wochen) im Durchschnitt hat.
2. **'Uhrzeit':'Tag im Monat'**<br>
Bsp.: **'20-00:1'** beschreibt, dass es um 20:00 am ersten Tag im Monat ausgeführt werden soll. Egal was für ein Wochentag das ist.
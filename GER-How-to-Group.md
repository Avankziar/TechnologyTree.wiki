# Einführung
Gruppen sind in TT ein nicht zeitlich limitierter Verband aus Spieler.<br>
Gruppen kann von jedem Spieler gegründet werden, welcher die Erstellungspermission und die nötigen Kosten aufbringen kann. (Die Kosten können verändert werden)<br>
Jede Gruppe hat nach ihrer Erstellung direkt Zugriff auf den Technologiebaum des [[PlayerAssociatedType|GER-How-to-PlayerAssociatedType]] GROUP.

# Einstellungen
In der Config-Datei lassen sich ein einige Werte nach dem Einstellers Wünschen ändern.<br>
* **'Group.Creation.Cost.TTExp'** beherbergt die Formel zu Kostendeterminieren zum erstellen einer Gruppe.
* **'Group.Level.MaximumAchievableLevel'** welche das maximale erreichbare Level einer Gruppe darstellt. [[Siehe weiter unten|GER-How-to-Group#level]]
* **'Group.DailyUpkeep.Active'** determiniert mit einem boolischen Wert, ob der tägliche Wissensunterhalt für Gruppen vollzogen wird. Sollte wenn nur auf einem Server durchgeführt werden. [[Siehe weiter unten|GER-How-to-Group#upkeep]]
* **'Group.DailyUpkeep.Time'** ist ein Zeitformat, welches determiniert, um wieviel Uhr der tägliche Wissensunterhalt vollzogen wird.
* **'Group.DailyUpkeep.ActiveFromLevel'** ist eine Angabe, ab welchem Level, Gruppen für den täglichen Wissensunterhalt zu Kassen gebeten werden.
* **'Group.DailyUpkeep.CounterFailedUpkeepToReduceGroupLevel'** determiniert, wie viele Tage Gruppen, über die den täglichen Wissensunterhalt bezahlen müssen, diesen nicht vollständig zahlen können. An dem jeweiligen angegeben Tag, sowie wiederholter Zahlungsunfähigkeit, wird das Gruppenlevel um eins reduziert und der Zähler zurückgesetzt.
* **'Group.DailyUpkeep.Fromula'** setzt die Formel fest, nachdem pro Gruppe der tägliche Wissensunterhalt berechnet wird.
* **'Group.DailyUpkeep.Default.XXX'** determiniert der Standart TTExp Abgabe des Spielers mit diesem Rang innerhalb der Gruppe. XXX steht sinnbildlich für den Rang. Anmerkung, innerhalb der Gruppe können Standart TTExp Abgaben sowie spielerspezifische TTExp Abgaben selbst eingestellt werden.
* **'Group.Level.CostsForIncreasingLevel"'** setzt die Formel fest, wie viel es kosten würde, das Gruppenlevel um eins zu erhöhen.
* **'Group.Member.TotalAmountPerLevel.Player'** setzt die Formel fest, wie viele Spieler in eine Gruppe können. Anmerkungen, die Formel erlaubt eine dynamische Änderung, welche die erforschten Technologien und das Gruppenlevel nachfollziehen.
* **'Group.Member.TotalAmountPerLevel.XXX'** determiniert die Formeln, welche die maximale Spieleranzahl pro Rang festlegt.

# Rank
Für Gruppen gibt es Ränge. Diese sind wie folgt:<br>
* MASTER(0) => Der Meister, streng genommen der zweithöchste Rang. Aber der höchste zu vergebende Rang.
* VICE(1) => Der Stellvertreter.
* COUNCILMEMBER(2) => Das Ratsmitglied.
* MEMBER(3) => Das normale Gruppenmitglied.
* ADEPT(4) => Der Anwärter/Anhänger der Gruppe. Der streng genommen unterste Rang innerhalb einer Gruppe. Die Anzahl an möglichen Adepten innerhalb einer Gruppe ist nur die die maximale Anzahl an Spieler in der Gruppe begrenzt.
* INVITEE(5) => Technisch gesehen ein Gruppenrang. Jedoch ist er nur dafür da zu determinieren, dass ein gewisser Spieler explizit zur Gruppe eingeladen worden ist.
* APPLICANT(6) =>  Technisch gesehen ein Gruppenrang. Jedoch ist er nur dafür da zu determinieren, dass sich ein gewisser Spieler bei einer Gruppe beworben hat.

Die Zahl hinter den Rängen hat mehrere Bedeutungen.<br>
Zu einem haben die einen kausalen Zusammenhang mit den [[Gruppenprivilegien|GER-How-to-Group#privilege]], mehr dazu dann weiter unten. Zum anderen zeigt es die direkte Rangfolge von den Rängen. Umso kleiner die Zahl, umso höher ist der Rang.<br>
Jedoch ist schon beschrieben, jeder Spieler mit einer Rangzahl höher oder gleich **INVITEE(5)** kein Mitglied in der Gruppe. Somit bekommt man keinen Zugriff auf die Vorteile schon freigeschalteter Technologien, man ist aber auch keinen Abgaben unterlegen.

Neben all dem gibt es noch den theoretischen Rang des Großmeisters. Dieser ist in den meisten Fällen der Gründer der Gruppe. Dieser besitzt alle Privilegien und kann auch alle Privilegien an andere Gruppenmitglieder vergeben. Der Großmeister hat **IMMER** den Rang eines **MASTER** in sich und kann nicht degradiert oder logischerweise nicht befördert werden.

# Privilege
Privileg oder ein Recht, welche Spieler innerhalb einer Gruppe besitzen.<br>
Folge Privilegien gibt es(Welche auch kausal mit den Rängen zusammenhängen):
* CAN_SETINDIVIDUAL_DAILY_UPKEEP(0) => Ermöglich den Spielerspezischen TTExp Wissensunterhalt/Abgaben einzustellen.
* CAN_KICK(0) => Ermöglicht Spieler aus der Gruppe zu kicken.
* CAN_SETDEFAULT_DAILY_UPKEEP(0) => Ermöglicht den Standart TTExp Wissenunterhalt pro Rang einzustellen.
* CAN_PROMOTE(1) => Kann andere Gruppenmitglieder befördern. (Aber nicht sich selbst)
* CAN_DEMOTE(1) => Kann andere Gruppenmitglieder degradieren. (Aber nicht sich selbst)
* CAN_INCREASE_LEVEL(1) => Kann das Gruppenlevel erhöhen. Die Kosten kommen vom Gruppenkonto.
* CAN_RESEARCH(2) => Kann Technologien im GROUP Technologiebaum freischalten.
* CAN_SENDINVITE(2) => Kann Spieler außerhalb der Gruppe, in die Gruppe einladen.
* CAN_ACCEPT_APPLICATION(2) => Kann Bewerbungen andere Spieler, welche in keine Gruppe sind, akzeptieren.

Nun ist kausaler Rang nicht gleich Privileg.<br>
Denn sobald man der Gruppe beitritt, ist man ein Adept ohne Rechte.<br>
Nehmen wir für ein Beispiel an, dass Spieler A vom Großmeister zum Rang VICE und Spieler B zum Rang COUNCILMEMBER befördert.<br>
Diese Beförderung hat erstmal **KEINEN** Einfluss auf den Besitzt der Privilegien, denn Privilegien müssen extra vergeben werden!<br>
Nehmen wir weiterhin an dass NUR die kausalen Rechte an die jeweiligen Spieler vergeben werden.<br>
Fall 1:<br>
Spieler B versucht nun das Privileg **CAN_RESEARCH** an Spieler A zu vergeben. Das wird nicht zugelassen, denn obwohl Spieler B den kausalen Rang für dieses Privileg erreicht hat, so hat Spieler A einen generell höheren Rang. Und das modifizieren von Privilegien von Gruppenmitglieder eines höheren Ranges ist nicht erlaubt. Gleichzeitig kann Spieler A sich das Recht nicht selbst vergeben, auch wenn der kausale Rang erreicht ist (oder sogar übertroffen). Denn man kann sich selber ein Privileg nur entziehen, aber nicht vergeben.
Fall 2:<br>
Nun versucht Spieler A das Privileg **'CAN_PROMOTE'** Spieler B zu vergeben. Da Spieler A das Privileg selber hat UND im Rang höher steht als Spieler B, kann Spieler A das Privileg vergeben, obwohl der Spieler B den kausalen Rang dafür nicht hat.<br>
Bedeutung die kausale Rang ist dafür da, dass man das Recht, sofern man es selber hat, auch an andere Spieler vergeben kann. Damit kann man Gruppenmitglieder eines niedrigen Rang ein Privileg vergeben, welches sie aber nicht selbst weitergeben können.

Kurze Anmerkung für das Befördern und Degradieren von Gruppenmitglieder.<br>
Vorrausgesetzt man das Privileg dafür, kann man Spieler welchen über einem im Rang stehen weder befördern noch degradieren.<br>
Spieler welche befördern/degradieren können, können andere Gruppenmitglieder, welche im Rang unter ihnen stehen, nur bis zu ihrem eigenem Rang befördern.
Heißt ein COUNCILMEMBER kann einen ADEPT oder MEMBER auch nur maximal zu einem COUNCILMEMBER befördern.

# Upkeep

# Level
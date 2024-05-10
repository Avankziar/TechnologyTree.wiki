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
Der Upkeep (dt. Unterhalt, auch genannt Wissensunterhalt) ist in zwei Dingen aufgeteilt.

Beim Mitgliederunterhalt geht es darum, dass Mitglieder einer Gruppe, der Gruppe an sich TTExp täglich zahlen. Dieser Mitgliederunterhalt kann man auf zwei Arten steuern. Einmal durch den Ranggebundenen Mitgliederunterhalt, auch Standartunterhalt genannt. Dieser Unterhalt trifft immer dann zu, wenn Spieler innerhalb der Gruppe befördert/degradiert werden. Sowie beim beitreten in die Gruppe.<br>
Die zweite Möglichkeit zum steuern ist durch den Spielergebundenen Mitgliederunterhalt. Dieser kann immer per Befehl auf jeden Spieler gesetzt werden. Bedenkt aber, wenn das bei zu vielen Mitglieder gemacht wird, kann es sein, dass man den Gruppenunterhalt nicht mehr halten kann.

Beim Gruppenunterhalt geht es darum, dass die Gruppe selbst eine Art Abgabe an den "Server" leistet. Diese Mechanik kann man sich als Wissensbetrag vorstellen, der benötigt wird, dass angehäufte Level an Wissen zu halten. (Damit sind die [[GruppenLevel|GER-How-to-Group#level]] gemeint).

Eine weitere Möglichkeit, TTExp in die Gruppe zu bekommen, ist es seine TTExp der Gruppe zu spenden. Dabei kann jeder Spieler jeder Gruppe, durch hinzufügen eines optionalen Gruppennamen am Ende des Befehls, seine TTExp spenden. Sollte ein Spieler in einer Gruppe sein sowie möchte er seine eigenen Gruppe spenden, so kann er den optionalen Gruppenname am Ende des Befehls sein lassen. 

Nun wofür ist der ganze Unterhalt denn so interessant. Nun, das Plugin ermittelt den Gruppenunterhalt per Formel. Diesen Unterhalt wird per Config nun jeden Tag abgezogen. Sollte der Unterhalt nicht am Tag selber mit den Einnahmen des Mitgliederunterhalt bzw. mit dem auf dem Wissenkonto gelagerten TTExp nicht beglichen werden, wird die Gruppe auf einem Zähler um ein nach oben verschoben.<br>
Sind dann eine X Anzahl an Tage auf diesem Zähler erreicht (Standart sind 7 Tage), verliert die Gruppe ein Gruppenlevel. Bedeutet, hatte die Gruppe das Level 5, hat sie danach nur noch 4. Der Zähler wird dann auf 0 zurück gesetzt.<br>
Sollte innerhalb der Zeit, aber die Gruppe doch dann alles begleichen können, wird der Zähler um eins herunter genommen, bis die 0 wieder erreicht wurde.

# Level
Die Level (dt. Stufe, Ebene) bezeichnet den Stand der Gruppe.<br>
Das Level einer Gruppe kann mehrere Dinge beeinflussen. Die Idee aber dahinter ist, dass dieser Wert als Zahl zu Formelberechnung bei den Anzahl der maximalen Spieler innerhalb der Gruppe, sowie der maximalen Anzahl der Spieler pro Rang herangenommen wird. Dazu kann er noch zu Kostenberechnung für das nächsthöhere Level, die Kosten zu Erforschung von Gruppentechnologien genommen werden sowie kann es für die Determinierung hinzugezogen werden, welche Technologien die Gruppe schon freischalten könnte.<br>
Man kann also das Gruppenlevel als eine Art Stufensystem für Gruppentechnologien verstehen. Bspw. wenn eine Gruppe das nächsthöhere Level erreicht hat, kann es auf einmal neue Dinge freischalten. Aber auch genauso anderes herum, dass wenn es eine Stufe verliert, siehe [[Unterhalt|GER-How-to-Group#upkeep]], dass man aus bestimmten Technologien wieder heraus genommen wird (Tipp! Wenn in Gruppentechnologien bspw. temporäre Technologien etc. verbaut sind, laufen diese Vorteile beim Verlust eines Level eventuell nicht mehr aus, sondern können dann auch nicht erneuert werden).
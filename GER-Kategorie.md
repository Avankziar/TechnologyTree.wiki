# MainCategory
MainCategory (dt. Hauptkategorie), kurz MCat, ist die erste Stufe des Technologiebaumes.<br>
Mcat werden durch Yaml-Datein erstellt. Dabei ist der Dateiname als Internname zu verstehen. Es ist quasi ein Querverweis für das Plugin in internen Abläufe.
Folgende Werte können definiert werden:
* Displayname: Ist als der Name, welcher in Guis etc. angezeigt wird (Jedoch nicht als Displayname von Items). Es kann mit Farbe geschrieben werden.
* PlayerAssociatedType: Mögliche Werte [SOLO/GROUP/GLOBAL]. Definiert, für welchen Technologiebaum diese Mcat ist.
* GuiSlot: Definiert auf welcher Stelle das Item, welches für das Mcat steht, im Gui angezeigt wird. Dabei ist 0, der erste Platz.
* RequiremenetToSee:
* * [[ConditionQuery|GER-How-to-ConditionQuery]]: Ein Liste von Anweisungen, welche definieren, welche Anforderungen Spieler brauchen um das Mcat sehen zu können und somit auch zu dessen SubCategory zu kommen. Es ist möglich diese Anweisungen zu entfernen, dadurch ist es immer für Spieler sichtbar.
* * ShowDiffrentItemIfYouNormallyDontSeeIt: Ein Boolean-Wert, welcher wenn auf 'True' steht, dem Spieler das Item bei 'ItemIfYouCannotSee' anzeigt, obwohl er die Anforderungen nicht hat.
* * ItemIfYouCannotSee: Die [[Itemdefinierung|GER-How-to-Items]] für das Gui, falls der Spieler die Mcat nicht sehen kann und 'ShowDiffrentItemIfYouNormallyDontSeeIt' auf 'True' steht.
* * ItemIfYouCanSee: Die [[Itemdefinierung|GER-How-to-Items]] für das Gui, falls der Spieler die Anforderungen der Mcat erfüllt hat.
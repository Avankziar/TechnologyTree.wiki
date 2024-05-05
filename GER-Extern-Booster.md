# Einführung
Externe Booster sind vom TT Plugin und per Befehl ausführbare Booster, welche auf die Tätigkeitsvergütung sich multiplikatorisch auswirken.<br>
Externe Booster sind untereinander, falls diese dann auf die gleiche Tätigkeit zielen, auch als Multiplikator zu sehen. Bedeutet bei einem Booster mit 150% (aka 1,5) und einem mit 120% (aka 1,2) ist das Ergebnis:<br>
1,5 * 1,2 = 1,8 oder anderes ausgedrückt 180%.

# Erstellung
Externe Booster werden durch einen Befehl erstellt. Dieser Befehl kann auch per Console ausgeführt werden.
Folgende Werte werden benötigt:
* Name des Boosters => Der Name des Boosters ist eine reine Information. Dieser muss nicht einzigartig sein, denn jeder Booster wird über die in der Datenbank vergeben ID identifiziert.
* [[EventType|GER-How-to-EventType]] => Tätigkeit, wo der Booster die Vergütung beeinflusst. (Alle Vergütungen sind gemeint, jedoch nicht die einmal Belohnungen). Mit dem [[SwitchMode|GER-SwitchMode]] lässt sich die Vergütung nochmals steuern.
* [[PlayerAssociatedType|GER-How-to-PlayerAssociatedType]] => Determiniert, für welche Spieler es später eingesetzt wird.
* Faktor => Hier wird eine Gleitkommazahl (Double) Wert erwartet, anderes ausgedrückt bspw. **0.2 oder 1,9** etc. Der Faktor muss immer eine positive Zahl sein!
* Zeitformat => Das Zeitformat kann entweder eine -1 für einen permanenten Booster sein oder man gibt das Format **'0d-0H-0m'** an. Die Zahl 0 kann gegen jede beliebige Ganzzahl ausgetauscht werden. Bspw. **11 oder 429**. Es wäre jedoch sinnig, wenn man sich bei der Stunde und Minute auf die jeweiligen geläufigen Grenzen von 24 Stunden und 60 Minuten begrenzt. Das Plugin kann auch größere Zahlen interpretieren, jedoch ist das für die Lesbarkeit ein Verlust.
* Spieler/Gruppe/Permission => Das Argument ist im eigentlichen Sinne optional und wird nur benötigt wenn vorangegangene Entscheidungen eine Angabe erzwingen.
* * Spieler => Der Spielername wird benötigt, wenn bei dem PlayerAssociatedType **SOLO** ausgewählt wurde. Denn nun erwartet das Plugin, welchem spezifischen Spieler nun der Booster zukommt.
* * Gruppe => Der Gruppenname wird benötigt, wenn bei dem PlayerAssocicatedType **GROUP** ausgewählt wurde. Denn nun erwartet das Plugin, welcher Gruppe von Spieler, dieser Booster zukommt.
* Verbundener Spieler
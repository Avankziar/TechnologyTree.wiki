# Einführung
Externe Booster sind vom TT Plugin und per Befehl ausführbare Booster, welche auf die Tätigkeitsvergütung sich multiplikatorisch auswirken.<br>
Externe Booster sind untereinander, falls diese dann auf die gleiche Tätigkeit und die gleiche Belohnung zielen, auch als Addition zu sehen. Bedeutet bei einem Booster mit 50% (aka 0,5) und einem mit 20% (aka 0,2) ist das Ergebnis:<br>
0,5 + 0,2 = 0,7 oder anderes ausgedrückt 70%. Das wäre in umgerechnet 70% mehr. In einer Formel wäre es: 5 * (1 + (0.5 + 0.2)) = 8.5

# Erstellung
Externe Booster werden durch einen Befehl erstellt. Dieser Befehl kann auch per Console ausgeführt werden.
Folgende Werte werden benötigt:
* Name des Boosters => Der Name des Boosters ist eine reine Information. Dieser muss nicht einzigartig sein, denn jeder Booster wird über die in der Datenbank vergeben ID identifiziert.
* [[EventType|GER-How-to-EventType]] => Tätigkeit, wo der Booster die Vergütung beeinflusst. (Alle Vergütungen sind gemeint, jedoch nicht die einmal Belohnungen). Mit dem [[SwitchMode|GER-SwitchMode]] lässt sich die Vergütung nochmals steuern. Man kann mit einem Komma(Ohne Leerzeichen danach zum nächsten EventType) mehrere hintereinander schreiben um so mehrere Tätigkeiten anzusprechen.
* [[PlayerAssociatedType|GER-How-to-PlayerAssociatedType]] => Determiniert, für welche Spieler es später eingesetzt wird.
* RewardType => Determiniert, welche Belohnung betroffen ist. Möglich sind **DROPS, TECHNOLOGYTREE_EXP, VANILLA_EXP, MONEY, COMMAND**. Man kann mit einem Komma(Ohne Leerzeichen danach zum nächsten RewardType) mehrere hintereinander schreiben um so mehrere Belohnungen anzusprechen. **Drops** sind für normale und silktouch Drops gedacht.
* Faktor => Hier wird eine Gleitkommazahl (Double) Wert erwartet, anderes ausgedrückt bspw. **0.2 oder 1,9** etc. Der Faktor muss immer eine positive Zahl sein!
* Zeitformat => Das Zeitformat kann entweder eine -1 für einen permanenten Booster sein oder man gibt das Format **'0d-0H-0m'** an. Die Zahl 0 kann gegen jede beliebige Ganzzahl ausgetauscht werden. Bspw. **11 oder 429**. Es wäre jedoch sinnig, wenn man sich bei der Stunde und Minute auf die jeweiligen geläufigen Grenzen von 24 Stunden und 60 Minuten begrenzt. Das Plugin kann auch größere Zahlen interpretieren, jedoch ist das für die Lesbarkeit ein Verlust.
* Spieler/Gruppe/Permission => Das Argument ist im eigentlichen Sinne optional und wird nur benötigt wenn vorangegangene Entscheidungen eine Angabe erzwingen.
* * Spieler => Der Spielername wird benötigt, wenn bei dem PlayerAssociatedType **SOLO** ausgewählt wurde. Denn nun erwartet das Plugin, welchem spezifischen Spieler nun der Booster zukommt.
* * Gruppe => Der Gruppenname wird benötigt, wenn bei dem PlayerAssocicatedType **GROUP** ausgewählt wurde. Denn nun erwartet das Plugin, welcher Gruppe von Spieler, dieser Booster zukommt.
* * Permission => Sollte bei dem PlayerAssociatedType **GLOBAL** ausgewählt worden sein, so kann eine Permission angegeben werden, muss aber nicht. Die Angabe einer Permission sorgt dafür, dass nur die Spieler diesen Booster bekommen, welche die Permission auch besitzen.
* Verbundener Spieler => Der Spieler der die Erstellung des Booster bewirkt hat. Dass kann ein Admin sein oder auch ein Spieler welcher bspw. durch einen Spielerfolg/Shopkauf etc. diesen ausgelöst hat. Aber achtung! Sollte es ein GLOBAL Externer Booster sein, so muss eine Platzhalter Permission trotzdem eingefügt werden! Wenn dennoch alle Spieler belohnt werden sollen durch den Booster, empfiehlt es sich eine Platzhalter Permission bei dem niedrigsten Permissionrang zu vergeben und diese dann zu nutzen.

Wurde alles eingeben, werden die begünstigten Spieler, welche auch Online sind, benachrichtigt.

# Entfernung von Externen Booster
Sollte man im Falle des Falles einen externen Booster löschen wollen, geht das per Befehl. Dazu gibt es einen Listenbefehl, welche auch ein Klickbefehl verbaut hat, was das löschen erleichtert.

Im Normalfall, werden externe Booster, sofern sie temporär sind, von einem im Hintergrund laufenden Task, nach ihrem Ablauf gelöscht. Dafür muss aber in der Config **'Do.DeleteExpireExternBooster.isMainServer'** auf **'True'** sein. Den Zyklus, wann überprüft werden soll, kann man auch per Config Pfad **'Do.DeleteExpireExternBooster.TaskRunInMinutes'** definierten. Standart sind 5 Minuten.<br>
Sollte nun ein Externe Booster gelöscht worden sein, egal ob Manuell oder per Task, so wird nun geschaut, welcher Spieler betroffen ist und entsprechend getaggt, dass die Vergütung re-kalibriert wird. (Das geschieht auch Serverübergreifend!)
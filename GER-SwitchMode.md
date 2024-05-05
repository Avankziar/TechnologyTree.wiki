# Einführung
Der SwitchMode ist eine zusätzliche Mechanik. Sie kann dazu eingesetzt werden die Vergütung, welche die Technologien vergeben (Nicht die einmal Belohnungen!), aufzuteilen, dass sich der Spieler entscheiden muss welche der vordefinierten SwitchMode er nehmen möchte um bestimmte Vergütungen bei Tätigkeiten zu erhalten.

# Einstellungen
Die Mechanik des SwitchMode kann man in der Config aktivieren oder deaktivieren. Dazu **'True'** im Pfad **'SwitchMode.isActive'**, falls es aktiviert sein soll.<br>
Der Pfad **'SwitchMode.ModeList'** gibt an wie die SwitchMode definiert werden.<br>
Grundlegend wird folgend definiert:<br>
**'Name des SwitchMode:Vergütungen getrennt durch ein Komma:Optionale Permission'**<br>
Bsp.:<br>
**'Money:ttexp,vanillaexp,money'**<br>
**'Vip:ttexp,vanillaexp,money,drops,cmd:here.your.permission**'

Der Name des SwitchMode darf dabei immer nur ein Wort sein. Es darf nicht durch ein ' ' (Leerzeichen) unterbrochen werden. Unterstriche sind erlaubt. Denn der Name wird beim wechseln zum SwitchMode als Angabe benötigt.<br>
Zu den möglichen Vergütungen gehören: **ttexp, vanillaexp, money, drops & cmd**.<br>
Dabei ist anzumerken, dass bei **'drops'** normale sowie Behutsamkeitsdrops dazu gehören.<br>
Die Permission kann jedwede Permission sein. Und nur wenn der Spieler diese Permission hat, kann dieser dann auch auf den SwitchMode per Befehl  zugreifen.

# Cooldown
Spieler können einen Cooldown auferlegt bekommen, nachdem sie ihren SwitchMode gewechselt haben, bis sie diesen wieder wechseln können.<br>
Dieserr Cooldown ist in der Config im Pfad **'SwitchMode.Cooldown.NormalPlayer'** hinterlegt.<br>
Das dortige Format **'0d-0H-0m-0s'** beschreibt die Tage, Stunden, Minuten und Sekunden des Cooldowns.<br>
Es gibt neben dem Cooldown für normale Spieler auch einen, welcher mit einer Permission erreicht wird für VIPs. Dieser ist in der Config unter dem Pfad **'SwitchMode.Cooldown.VIP'** deklariert sowie die Permission kann **'SwitchMode.Cooldown.VIPPermission'** hinterlegt werden.

# Spieler-Join
Wenn ein neuer Spieler nun joint, wird TT versuchen im einen SwitchMode zuzuweisen (Sofern SwitchMode Mechanik aktiviert ist). Dabei wird der erste SwitchMode genommen, welcher der Spieler theoretisch selber annehmen kann. Auch welche, die einer Permission versehen sind. Somit wäre es weiße, in der SwitchMode Liste in der Config den ersten oder die ersten SwitchMode so zu gestalten, welche für neue Spieler gewünscht wären.

Sollte ein Spieler nun wieder online kommen, aber die zum SwitchMode zugehörige Permission besitzt er nicht mehr, wird er genauso behandelt wie ein neuer Spieler. Nur wird ihm beim joinen noch eine Nachricht zugeschickt, dass sein SwitchMode sich geändert hat, wobei hier kein Cooldown gesetzt wird!

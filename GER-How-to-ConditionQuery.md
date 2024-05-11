ConditionQuery (dt. Bedingungsabfrage) sind in TT eine Reihe an Anweisung als Text weche Anforderungen definieren.<br>
Die Funktion geht auf das Plugin [ModifierAndValueEntyController (Mavec)](https://github.com/Avankziar/ModifierAndValueEntryController/wiki/GER-ConditionQueryParser) zurück, welche durch das Interface mit [InterfaceHub](https://github.com/Avankziar/InterfaceHub/wiki) kommuniziert. Beides ist somit absolut zu nutzten, oder falls vorhanden, eine Alternative zu Mavec zu finden.

# Vergleichoperatoren
Die normalen Operatoren, in anderen Worten, die (einfachen) Vergleichsmöglichkeiten werden als Text wie folgt geschrieben:
```
"Wert1:Vergleichoperation:Wert2"
```
Erklärungen zu Wert1 oder Wert2 siehe weiter [[unten|GER-How-to-ConditionQuery#variabeldeklaration]].
Mögliche Vergleichsoperatoren sind:
```
Für Boolische(true/false) gelten:
"==" für "gleich"
"!=" für "ungleich"
Beispiel: "true:==:false" gibt false(falsch) heraus.

Für Numerische Werte(10 oder 10.1)(integer, long, float und double) gelten:
"==" für gleich
"!=" für ungleich
">"  für Wert1 ist größer als Wert2
"<"  für Wert1 ist kleiner als Wert2
">=" für Wert1 ist größer oder gleich als Wert2
"<=" für Wert1 ist kleiner oder gleich als Wert2

Für Textwerte(Einzelne Zeichen, Wörter oder ganze Sätze) gelten:
"eq"(equals)                      für gleich
"neq"(not equals)                 für ungleich
"eqic"(equalsIgnoreCase)          für gleich ungeachtet der Groß- und Kleinschreibung
"neqic"(not equalsIgnoreCase)     für ungleich ungeachtet der Groß- und Kleinschreibung
"cont"(contains)                  für enhält
"ncont"(not contains)             für enthält nicht
"contic"(containsIgnoreCase)      für enthält ungeachtet der Groß und Kleinschreibung
"ncontic"(not containsIgnoreCase) für enthält nicht ungeachtet der Groß- und Kleinschreibung
```

# ConditionQuery
Eine normale ConditionQuery ist wie folgt:
```
a:true
b:true
if:(a):o_1
elseif:(!b):o_2
else:o_3
output:o_1:true
output:o_2:true
output:o_3:false
```
* Zeile 1: Es geht um eine Variabeldeklarierung. Man gibt an das **'a gleich true'** ist. Dabei ist **'true'** der Boolische Ausdruck für **'Wahr'**. Oder im Binären die 1.
* Zeile 2: Ebenfalls eine Variabledeklarierung. Anderes als Zeile 1 ist hier ebenfalls **'b gleich true'**.
* Zeile 3: Hier geht es um eine Abfragendeklaration. Man gibt an, dass **'Wenn(if) a gleich wahr(true) ist, dann geh weiter nach o_1'**.
* Zeile 4: Abfragendeklaration. Man gibt an, dass **'Oder wenn(elseif) b ungleich wahr(true) ist, dann geh weiter nach 0_2'**. Das ! vor dem b ist immer eine Negation des Wertes an sich.
* Zeile 5: Abschluss der Abfragendeklaration. Man gibt an **'Oder wenn nichts anderes zutrifft(else), dann gehe weiter nach o_3'**. Anmerkung! Man kann so viele **if(Wenn)** oder **elseif(Oder wenn)** Anweisungen geben wie man will, aber nur eine **else(Oder sonst)**!
* Zeile 6 bis 8: Ausgabe. Hier wird nun angegeben, was welche Ausgabe dem Programm zurückgibt. Hier werden jeweils nur boolische Werte ausgegeben. Dies ist für die Technologien, Main und SubCategories der Normale Fall, weil bei denen immer ein **Wahr** oder **Unwahr** erwartet wird.

# Variabeldeklaration
Folgendes ist für eine Variabeldeklaration möglich:
```a:true => Ein boolischen Wert
b:10:>:5 => Einen nummerischen Vergleich
c:Evan:eq:Todd => Einen Textvergleich
d:var1=sale-shop_creation_amount_:>:5 => Einen nummerischen Vergleich zwischen einer benutzerdefinierten externen Variabel und einer Zahl
e:var1=sale-shop_creation:==:true => Ein boolischer Vergleich zwischen einer benutzerdefinierten externen Variabel und einem boolischen Wert
f:hasresearchedtech,stone_I,1:==:true => Ein boolischer Vergleich zwischen einer benutzerdefinierten internen Variabel und einem boolischen Wert.
```

Das **'var1'** steht für den Benutzer der UUID 1. Oder anderes ausgedrückt, der zuerst angegebene Spieler. Meistens immer der Anwender selber.<br>
Alles was nach dem = steht ist eine einzigartige vergebene Variabel, hier vom Sale Plugin. Diese Variabel werde von den externen Plugins über Mavec registriert und angewendet, so dass TT darauf auch zugreifen kann.

Neben den externen benutzerdefinierten Variablen hat TT noch interne benutzerdefinierte Variablen. Hier wird kein Verweis auf den Anwender benötigt, weil davon direkt ausgegangen wird. In diesem Fall stellt TT intern die Frage ob der Spieler die Technologie **'stone_I' Level 1** erforscht hat. Hat er dies, so wandelt TT dies in ein **'true'** um, sodass danach folgendes stehen würde:<br>
`f:true:==:true`<br>
Was ganz einfach **'f ist gleich => true ist gleich true'** wäre. Und da wahr gleich wahr auch wahr ergibt, könnte man sich bildlich vorstellen, dass am Ende eigentlich folgendes steht:<br>
`f:true`

Weitere [[TT internen ConditionQuery Replacer|GER-How-to-ConditionQuery-Replacer]] (benutzerdefinierten Variabel) siehe hier.

Es können auch Replacer von der [PlaceHolderAPI](https://github.com/PlaceholderAPI/PlaceholderAPI) genommen werden. Bsp.:<br>
```
g:var1=%btm_home_amount%:>:5
```
Hier muss natürlich **immer** gewusst sein, welcher Wert (Boolean true/false, Zahl oder Text) raus kommt. Falls nicht gibt es einen Fehler.

Auch möglich ist es, dass nicht nur bei ersten Wert ein 'var1' plus Replacer zu schalten. Mann kann auf beiden Seiten einen Replacer angeben:
```
h:var1=%btm_home_amount%:>:var1=%btm_warp_amount%
```
Hier vergleicht man die Anzahl der Homes die der Spieler besitzt mit der Anzahl an Warp im Besitz des Spielers. [Plugin BungeeTeleportManager](https://github.com/Avankziar/BungeeTeleportManager/wiki)

Sollten simple mathematische Formel benötig werden um einen Vergleich zu machen, so kann man dies auch tun:
```
i:var1=%raw_user_total_alltime%:>:var1=math=1000*60*60*24*5
```
Hier bezieht es sich auf die gesamte Spielzeit des Plugins [AfkRecord](https://github.com/Avankziar/AfkRecord/wiki). Diese Zahl wird in Millisekunden als "raue" Zahl ohne Formatierungen angegeben. Nun kann man die mathematische Formelberechnung nutzten um das für den Einsteller simple zu gestallten. Hier vergleicht man dann mit 5 Tagen.

Was auch möglich ist, sind sogenannte Vanilla Werte des Spielers.<br>
Dabei handelt es sich um Zustände oder Werte, mit der Spieler in Minecraft daherkommt. Diese sind in der [Tabelle](https://github.com/Avankziar/ModifierAndValueEntryController/wiki/GER-ConditionQueryParser#conditionvariable) nachzulesen. Diese angegeben Begriffe sind auch reserviert, bedeutet diese können von keinem Plugin überschrieben werden. Bsp.:
```
j:var1=PlayerName:eq:Avankziar
```
Hier ein Textvergleich ob der Spielername gleich 'Avankziar' ist.
ConditionQuery (dt. Bedingungsabfrage) sind in TT eine Reihe an Anweisung als Text weche Anforderungen definieren.<br>
Die Funktion geht auf das Plugin [ModifierAndValueEntyController (Mavec)](https://github.com/Avankziar/ModifierAndValueEntryController/wiki/GER-ConditionQueryParser) zurück, welche durch das Interface mit [InterfaceHub](https://github.com/Avankziar/InterfaceHub/wiki) kommuniziert. Beides ist somit absolut zu nutzten, oder falls vorhanden, eine Alternative zu Mavec zu finden.

Die [normalen Operatoren](https://github.com/Avankziar/ModifierAndValueEntryController/wiki/GER-ConditionQueryParser#baseconditionquery) sind hier nachzulesen. (Zum Verständis der nachfolgenden Thematik nicht unerheblich)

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

Folgendes ist für eine Variabeldeklaration möglich:
* a:true => Ein boolischen Wert
* b:10:>:5 => Einen nummerischen Vergleich
* c:Evan:eq:Todd => Einen Textvergleich
* d:var1=sale-shop_creation_amount_:>:5 => Einen nummerischen Vergleich zwischen einer benutzerdefinierten externen Variabel und einer Zahl
* e:var1=sale-shop_creation:==:true => Ein boolischer Vergleich zwischen einer benutzerdefinierten externen Variabel und einem boolischen Wert
* f:hasresearchedtech,stone_I,1:==:true => Ein boolischer Vergleich zwischen einer benutzerdefinierten internen Variabel und einem boolischen Wert.

Das **'var1'** steht für den Benutzer der UUID 1. Oder anderes ausgedrückt, der zuerst angegebene Spieler. Meistens immer der Anwender selber.<br>
Alles was nach dem = steht ist eine einzigartige vergebene Variabel, hier vom Sale Plugin. Diese Variabel werde von den externen Plugins über Mavec registriert und angewendet, so dass TT darauf auch zugreifen kann.

Neben den externen benutzerdefinierten Variablen hat TT noch interne benutzerdefinierte Variablen. Hier wird kein Verweis auf den Anwender benötigt, weil davon direkt ausgegangen wird. In diesem Fall stellt TT intern die Frage ob der Spieler die Technologie **'stone_I' Level 1** erforscht hat. Hat er dies, so wandelt TT dies in ein **'true'** um, sodass danach folgendes stehen würde:<br>
`f:true:==:true`<br>
Was ganz einfach **'f ist gleich => true ist gleich true'** wäre. Und da wahr gleich wahr auch wahr ergibt, könnte man sich bildlich vorstellen, dass am Ende eigentlich folgendes steht:<br>
`f:true`

Weitere [[TT internen ConditionQuery Replacer|GER-How-to-ConditionQuery-Replacer]] (benutzerdefinierten Variabel) siehe hier.
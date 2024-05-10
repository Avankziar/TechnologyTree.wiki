Um das Plugin zu installieren, müssen folgende Schritte vollzogen werden/sein:
* Der Server ist ein Spigot-Server ODER eine Fork dessen. (Bspw. Paper Spigot, etc.)
* Der Server verfügt über einen MySQL-Datenbank. Bei gemieteten Server, sind diese meisten mit inbegriffen. Bei Root-Server müsste das installieren werden. Falls dies nicht der Fall ist.
* Die Plugin Jar-Datei in den Plugin-Ordner hineinlegen.
* Den Server neustarten. Es muss sich ein Ordner im Plugin-Ordner mit dem Namen 'TechnologieTree'´bilden.
* Im Ordner 'TechnologieTree' ist die 'config.yml' Datei. Dort gibt es mehrere Abschnitte:
* * Der Pfad **'Language''' determiniert die Sprache. **'ENG'** für Englisch, **'GER'** für Deutsch.
* * Der Pfad mit **'Mysql'** muss die Angaben für **'Host, Port, DatabaseName, User & Password'** mit euren Daten einsetzten. Eine genaue Beschreibung ist in der **'config.yml'** angegeben, was was ist.
* * Nachdem alle Angaben korrekt eingegeben wurde, muss der Pfad **'Mysql.Status'** auf **'true'** gesetzt werden.
* **Theoretisch** können nun auch alle anderen Dateien für das Plugin eingestellt werden. Jedoch sind, vor allem bei den den Kategorien und den Technologien eine rudimentäre Anzahlen angegeben. Diese könnt ihr höchstwahrscheinlich alle auf einmal erstellen. Siehe daher weiter unten hier für.
* Server neustarten. Damit seit ihr mit der "normalen" Installation fertig.

# Einstellungen ändern, nach der Installierung
Nun, dieses Plugin ist sehr Einstellungswütig. Damit aber nicht später fälsche Daten auf der Mysql liegen, empfehle ich zwei Möglichkeiten, je nach Kenntnisstand.<br>

Solltet ihr ein Verständnis über Datenbanksysteme und deren Umgang mit bspw. phpMyAdmin besitzen sowie euch dort gut zurecht finden, könnt ihr jederzeit einen Trunc oder Delete der Tabellen vornehmen, sollten größere Änderungen vonstatten gehen. **ACHTUNG!** Das empfehle ich nur, wenn ihr Plugin **nicht** schon länger im Live-Betrieb ist!<br>
Bedeutet, wenn Spieler schon TTExp etc. verdient haben oder Technologien freigeschaltet haben, würde ich immer eine Dev-Umgebung anraten. (Aber bei eurem Kenntnisstand,  glaube ich, dass ist für euch Basiswissen)

Habt ihr von Datenbanksystemen und deren Umgang mit bspw. phpMyAdmin keine Ahnung, empfehle ich vorerst, nach dem die Grundeinstellungen vorgenommen habt, dass ihr den Server herunterfahrt. Das Plugin off nehmt und in ganzer Ruhe die Dateien erstellt/bearbeitet. So können keine falsche Daten in die Datenbank hineinkommen. Generell bei Testen ist immer ein Server und eine MySQL Anbindung zu empfehlen, die auf euren Live-Betrieb keine Einwirkung hat. Quasi wo man Dinge ausprobieren kann.
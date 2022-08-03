Um eine gewünschte Änderung durchzuführen, fügt man, wie im Kapitel `Wie funktioniert das Templating` bereits einigermaßen beschrieben, entweder eine `.yaml` Datei hinzu, editiert sie oder löscht sie. Änderungen an einer Datei speichert man am schnellsten mit `Strg` + `S`.

> Nicht vergessen auch die entsprechenden Bilder in `static/images` abzulegen, zu ändern oder zu löschen!

Damit das Templating korrekt funktioniert, müssen alle `.yaml` Dateien, welche einen Artikel beshreiben und im selben Ordner liegen denselben Aufbau haben. Zum Beispiel sollten sie alle ein Attribut `Titel` haben und nicht `Name`, `titel` oder `Title`. Im Zweifelsfall wird entweder beim Templating selbst ein Fehler ausgegeben oder das Feld bleibt leer - was man dann beim Betrachten der Änderung(en) (hoffentlich) bemerkt.

Die Templating-Software `temingo` übernimmt dann "den Rest", also die Aufgabe Änderungen zu bemerken und aus den einzelnen Vorlagen und `.yaml` Dateien eine funktionsfähige Webseite im `output` Ordner zu generieren. Sie wird bereits beim öffnen der Entwicklungsumgebung mit den richtigen Parameters aufgerufen und muss nicht nach jeder Änderung aufgerufen werden.

# Wie veröffentliche ich diesen Stand?

Lies hierzu im Kapitel [Entwicklungsumgebung](https://book.enforge.de/books/dokumentation-rahoffenforgede/page/entwicklungsumgebung) bei `Speichern/Veröffentlichen der Änderungen mit Git` weiter.
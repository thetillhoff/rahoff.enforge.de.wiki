Die Webseite funktioniert mittels Templates (dt. "Vorlagen" oder "Schablonen"). Konkret bedeutet dies, dass unterschiedliche Seiten dieselben `HTML`-Templates nutzen (können). So muss für verschiedene Artikel immer nur der individuelle Inhalt wie der Name und die Beschreibung angepasst werden, während die `HTML`-Grundstruktur einheitlich übernommen wird.

Die wichtigsten Schablonen sind im Ordner `partials` und müssen in den meisten Fällen nicht angepasst werden. Alle anderen Schablonen haben entweder die Dateiendung `.template` oder (für Artikel) `.yaml`. Erstere definieren den Inhalt einer Seite über HTML, während Letzere einen Artikel über Attribute definieren.

Es gibt noch zwei weitere besondere Ordner. Der erste heißt `static` und beinhaltet Dateien, welche außerhalb der Templates existieren (==statisch, im Gegensatz zu den dynamischen Templates). Dazu gehören zum Beispiel Bilder: Sie findet man unter `static/images`. Außerdem befinden sich darin noch einige weitere Dateien, welche für die meisten Änderungen ebenfalls nicht angepasst werden müssen.
Der zweite besondere Ordner heißt `output`. Er beinhaltet den Stand der Webseite, der veröffentlicht wird. Das bedeutet auch, dass er zum einen "ausgefüllte" Templates beinhaltet und dass er bei jedem templating-Vorgang komplett überschrieben wird.

> Achte darauf, dass im `output` Ordner keine direkten Änderungen gemacht werden, da der komplette Inhalt automatisch generiert und dabei überschriebn wird.

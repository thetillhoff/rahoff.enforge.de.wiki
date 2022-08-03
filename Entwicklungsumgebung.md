# GitHub-Account für Zugriff auf Quellcode

Es wird nur ein einziger Account benötigt: Der GitHub-Account. Diesen kannst du hier erstellen: https://github.com/join

> GitHub ist die Plattform, auf welcher der Quellcode gespeichert wird.

> Bitte vergesse nicht, in der Bestätigungs-E-Mail von GitHub den Bestätigungslink zu öffnen.

Teile mir (Till) den Benutzernamen deines GitHub-Accounts mit, sodass ich dir Schreibzugriff auf den Quellcode unter https://github.com/thetillhoff/rahoff.enforge.de geben kann.

# Gitpod-Login für Entwicklungsumgebung im Browser

Gitpod stellt Entwicklungsumgebungen im Browser zur Verfügung. Dies hat den Vorteil, dass keine Software installiert werden muss, jeder Entwickler automatisch die selben Versionen (von allem) hat und man keinen Speicherplatz auf seinem eigenen PC belegt. Deshalb werden über Gitpod alle Änderungen an der Webseite gemacht.

# Verknüpfung von GitHub und Gitpod

Bei Gitpod kannst du dich mit deinem zuvor erstellen GitHub-Account einloggen. Klicke dazu auf der Loginseite https://gitpod.io/login/ den Button `Continue with GitHub`. Anschließend wirst du von GitHub gefragt, ob alles mit rechten Dingen zugeht und du dich tatsächlich auf Gitpod einloggen möchtest. Bestätige diese Frage über Authorize.

Jetzt darfst du dich zwar einloggen, aber es fehlt noch der Zugriff auf den Quellcode (GitHub geht hier auf Nummer sicher - immerhin kann es bei dem Quellcode auch um kritische Dinge von Unternehmen gehen). Um diesen Zugriff zu erlauben, kannst du auf https://gitpod.io/account im Menü auf der linken Seite auf `Integrations` gehen und dort auf der Zeile GitHub rechts auf die drei Punkte klicken um ein weiteres Menü zu öffnen. Die drei Punkte erscheinen jedoch erst, wenn du mit dem Mauszeiger über GitHub fährst. Wähle in dem neuen Menü den Punkt `Edit Permissions` aus. Setze einen zusätzlichen Haken bei `public_repo` und klicke dann auf `Update Permissions` (grüner Button unten). Den Tab kannst du danach schließen.

<bild>

Um die Entwicklungsumgebung zu starten öffne folgende URL:
https://gitpod.io/#https://github.com/thetillhoff/rahoff.enforge.de
Speichere sie am besten als Lesezeichen/Favorit ab. Der Aufruf kann einen Augenblick dauern.

Anschließend startet direkt Microsoft Visual Studio Code als Entwicklungsumgebung im Browser. Diese Entwicklungsumgebung ist für 50 Stunden pro Monat kostenlos - was für alle Hobbyentwickler vollkommen ausreicht. Diese Instanz der Umgebung ist nur temporär, d.h. beim nächsten Mal bekommt man eine andere URL. Außerdem sind weder alle Änderungen am Code sofort auf der öffentlichen Website sichtbar, noch werden sie automatisch irgendwo gespeichert. Du kannst dir das so vorstellen, dass du auf einem extra für dich eingerichteten Computer arbeitest. Wenn du ihn eine Weile nicht benutzt, fährt er automatisch herunter (und wird für jemand anderen eingerichtet). Wenn du das nächste Mal wieder eine Entwicklungsumgebung nutzen möchtest, wird ein anderer Computer wieder extra für dich eingerichtet. Das bedeutet jedoch, dass sich die Adresse der Entwicklungsumgebung bei jedem Aufruf ändert. Verwende deshalb immer obenstehenden Link.

Der oben genannte Link leitet nach einer Weile automatisch auf diese temporäre Entwicklungsumgebung weiter. Die Entwicklungsumgebung heißt `Microsoft Visual Studio Code`.

# Entwicklungsumgebung Microsoft Visual Studio Code

<bild>

Die Ansicht von `Microsoft Visual Studio Code` (kurz `VSCode`) besteht aus mehreren Panels. Links sieht man die Dateistruktur der lokalen Kopie des Projekts, unten ein Terminal. Beim Terminalpanel gibt es auf der rechten Seite oben ein Dropdown-Menü, mit welchem man zwischen den Terminals wechseln kann (Im Bild steht dort `2: task`, da das zweite Terminal aktiv ist). Die Umgebung ist so konfiguriert, dass direkt nach dem Start zwei Terminals aktiv sind: Auf dem ersten läuft ein kleiner Webserver `1: task` und auf der zweiten, welche aktuell sichtbar ist, läuft die Templating-Engine im Watch-Modus. In diesem Modus werden Änderungen an Dateien automatisch erkannt und dann bei Bedarf der Templating-Prozess gestartet. Normalerweise muss man bei den Terminals nichts tun. Man sieht jedoch, wenn Änderungen am Quellcode erkannt wurden.

# Wo kann ich meine Änderungen sehen?

Außerdem sieht man in der ersten Zeile des Terminals `2: task` ein Nachricht, welche so ähnlich lautet wie `You can access port 3000 of this gitpod via "https://3000-coffee-cattle-btm21qw3.ws-eu03.gitpod.io".` - mit `Strg` + `Klick` kann diese URL geöffnet werden. Manche Browser blockieren das öffnen eines neuen Tabs; Dann erscheint am oberen Rand der Seite eine Nachricht, bei welcher man auf der rechten Seite auf `Optionen` klicken kann und dann `Show 'https://3000-coffee-cattle-btm21qw3.ws-eu03.gitpod.io/'` auswählen kann. Damit öffnet sich ein neuer Tab, welcher immer den aktuellen Stand der Webseite in dieser Entwicklungsumgebung darstellt. Während du dann Änderungen vornimmst und speicherst, kannst du diesen Tab immer wieder aktualisieren um deine Änderungen live zu betrachten. Auch diese URL ändert sich bei jedem Start der Entwicklungsumgebung.

> Mache jetzt deine gewünschten Änderungen. Lies dazu in den anderen Kapiteln. Komme anschließend wieder hier her zurück und veröffentliche den neuen Stand.

# Speichern/Veröffentlichen der Änderungen mit Git

Wenn alle Änderungen gemacht wurden, und man den neuen Stand veröffentlichen möchte, geht man auf der linken Seite von VSCode bei den Icons auf das mit den drei Kreisen, welche miteinander verbunden sind - außerdem steht dabei die Anzahl der insgesamt geänderten Dateien. Es öffnet sich die Ansicht zur Versionskontrolle. Zurück zur vorherigen Ansicht kommt man übrigens über eines der oberen Icons, genauer gesagt das mit den zwei Dateien oder Papierblättern. In der Versionskontrollansicht sieht man links eine Übersicht der geänderten Dateien. Wenn man sie anklickt (Vorsicht, noch nicht auf eines der Symbole rechts klicken), sieht man eine Gegenüberstellung der gemachten Änderungen.

Wenn alles passt, kann man die Dateien dann über das `+` zum Entwurf des neuen Stands (=`Stage`) hinzufügen. Wenn es viele Änderungen gibt und man genau weiß was man getan hat, kann man auch neben der Überschrift `Changes` auf das `+` klicken und sofort alle Änderungen zum Entwurf des neuen Stands hinzufügen.

Wenn alle gewünschten Änderungen in der `Stage` sind, sollte oben in der Texteingabezeile noch eine kurze Beschreibung der enthaltenen Änderungen gemacht werden z.B. `Artikel XY hinzugefügt`. Wenn auch das erledigt ist, kann noch weiter oben neben dem Text Source Control auf den Haken geklickt werden (=`Commit`). Die Änderungen sind jetzt Teil des Standes dieser Entwicklungsumgebung. Um sie zu veröffentlichen kann man entweder über das Drei-Punkte-Menü rechts neben dem Haken auf `Push` klicken oder ganz unten auf die zwei einen Kreis bildenen Pfeile (=`synchronize Changes`) klicken. Einen Augenblick später sind die Änderungen live und auf https://rahoff.enforge.de/ zu sehen. Jetzt kann entweder weiterenwickelt werden und neue Änderungen gemacht werden, neue Änderungen gespeichert und veröffentlicht werden, welche man im vorherigen Commit noch nicht gespeichert hat oder Feierabend machen und die Entwicklung für beendet erklären.

# Beenden

Normalerweise reicht es aus, wenn man einfach die entsprechenden Browsertabs schließt. Jedoch kann es sein, das für einige Minuten die Umgebung noch weiterhin aktiv ist und somit "die Stechuhr läuft" (Zur Erinnerung: 50 Stunden pro Monat sind kostenlos). Um das möglichst zu verhindern, kann am Ende der Entwicklung unten links auf den orangenen `Gitpod`-Button geklickt werden. Im damit geöffneten Menü kann man `Gitpod: Stop workplace` anklicken. Damit wird die Entwicklungsumgebung sofort beendet und man ist auf der sicheren Seite.

Ausloggen ist nicht notwendig - ganz im Gegenteil; wenn du das nächste Mal eine Entwicklungsumgebung starten willst, kannst du einfach wieder auf den Link https://gitpod.io/#https://github.com/thetillhoff/rahoff.enforge.de gehen und musst nur kurz warten bis die Entwicklungsumgebung eingerichtet ist.
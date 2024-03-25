### Generelle Infos
Diese Anleitung geht davon aus, dass der neue Receiver ein Raspberry ist. Auf andere Geräte/Betriebssysteme ist Sie in verändertet Form anzuwenden. Momentan ist kein Reciever in Nutzung, diese Anleitung erklärt aber wie man ihn aufsetzen würde. Sollte eine Reciever aufgesetzt werden muss auch die Generell.md bearbeitet werden, eine Version die Reciever behandelt sollte sich in der Versionshistorie finden lassen.

### Einrichten von Linux
Das erste Einrichten ist dem Nutzer überlassen. Wichtig ist nur, dass der Nutzer "adm-lokal" heißt, da dies ansonsten zu Fehlern in den Skripts führen kann. Zudem ist es wichtig, dass SSH aktiviert ist. Gehen Sie hierzu in die Raspberry Pi-Konfiguration und aktivieren Sie im Tab "Schnittstellen" den SSH-Port.

### Automatischen Schlaf Ausstellen
Da das Gerät nicht nach 10 Minuten in einen Schlafmodus fallen soll deaktivieren wir diesen. Um dies zu tun öffnen wir im Terminal die Datei `lightdm.conf` mit dem Befehl `sudo nano /etc/lightdm/lightdm.conf`. In dieser Datei suchen wir die Zeile `xserver-command=X`, welche mit einem `#` auskommentiert ist. Diesen `#` entfernen wir und fügen hinter das X die Befehle `-s 0 -p 0 -dpms` ein, sodass die ganze Zeile wie folgt aussieht: `xserver-command=X -s 0 -p 0 -dpms`. 

Um unsere Änderungen anzuwenden starten wir den Raspberry einmal neu.

### Repo Clonen
Um das Projekt zu nutzen müssen wir erst das Repository auf unseren Receiver clonen. Die Anleitung macht dies mit SSH, auch hier ist wieder jede andere Methode die zum Erfolg führt valide.
#### SSH
Zuerst erstellen wir ein neues SSH-Schlüsselpaar um uns bei GitHub zu identifizieren. Diese Keys erstellen wir mit dem Befehl `ssh-keygen`. Wenn gewünscht können hier Keyphrases erstellt werden, diese sind jedoch nicht notwendig. Nach Erstellen der Keys sind diese im .SSH Ordner des Benutzers gespeichert. Eventuell müssen um diesen zu finden im Dateienbrowser noch versteckte Dateien angezeigt werden. 

Innerhalb des .SSH Ordners gibt es zwei Dateien, einmal den Privaten Schlüssel `id_rsa` und den Öffentlichen Schlüssel `id_rsa.pub`. Den Inhalt von zweiterem kopieren wir und öffnen GitHub in unserem Webbrowser. Zuerst müssen wir und hier mit dem OVGNRW-Account aus dem Passwortsafe einloggen. Nachdem wir dies getan haben gehen wir in den GitHub-Einstellungen zum Punkt "SSH and GPG keys" (im Deutschen anders benannt, sollte aber einen ähnlichen Titel haben) und fügen einen neuen SSH-Key hinzu. Hier vergeben wir einen eindeutigen Namen und kopieren danach den Inhalt des Öffentlichen Schlüssels in das Feld darunter. Schlussendlich müssen wir nur noch Speichern.

#### das Repo clonen
Um das Repo zu clonen erstllen wir erst einmal im Benutzerordner einen Ordner namens `ovg-display`. Nun öffnen wir ein Terminal und navigieren mit dem Befehl `cd /home/adm-lokal/ovg-display` zu dem gerade erstellten Ordner. Im Terminal geben wir nun den folgenden Befehl ein um das Repo mit dem gerade erstellten SSH-Key zu clonen `git clone git@github.com:JonasRettig/ovg-display.git`. Nachdem der Download durchgelaufen ist sind alle Dateien des Repos auf unserer Festplatte.

### Crontab aufsetzen
Crontab bietet in Linux die Möglichkeit verschiedene Dinge zeitlich zu automatisieren. Wir nutzten crontab um den "richtigen" Stand der PIs bei einem Neustart wiederherzustellen und Abends den Server zu stoppen. Dies muss jedoch erst eingerichtet werden. Wir öffnen um dies zu tun ein neues Terminal und geben hier `crontab -e` ein. In dem nun öffnenden Texteditor geben wir den Code für den Receiver aus der [crontabsetup.md](https://github.com/JonasRettig/ovg-display/blob/main/scripts/crontabsetup.md) ein. Nachdem der Code eingefügt wurde drücken wir STRG + X um die Änderungen zu speichern und geben danach Y ein und bestätigen dies mit Enter um unsere Aktionen zu bestätigen.

Nun ist der crontab eingesetzt.

### erste Installation
Währenddessen öffnen wir den mit Linux mitglieferten Chromium-Browser. Hier gehen wir in die Einstellungen gehen zu dem Tab "on start-up" (auch hier ist der Tab auf Deutsch wieder anders benannt) und klicken auf "Open a specific page or set of pages" und danach auf "add a new page". In das Feld geben wir die IP-Adresse des Hosts mit dem Port 3000 ein. Bei dem ersten Host-Raspberry ist die zum Beispiel `10.16.66.96:3000`. Die aktuelle IP-Adresse lässt sich ausfindig machen, indem man auf dem Host in einem Terminal erst `cd /home/adm-lokal/ovg-display/ovg-display` und dann `serve -s build` eingibt. Wichtig ist hier zu beachten, dass dieser Test höchstwahrscheinlich einen falschen Port anzeigt, dieser ist **immer** 3000.

### Fehlerquellen
Um Fehler besser auffindig machen zu können erstellt jedes Skript eine Log-Datei mit zugehörigen Zeitstempeln.
#### Skript wurde nicht gefunden
Zeigt der deploy.log Log an, dass der Ordner/das Skript nicht gefunden wurde liegt das daran, dass der Pfad zum startup.sh Skript nicht gleich `/home/adm-lokal/ovg-display/ovg-display/scripts/startup.sh`. Jegliche Unterschiede vom tatsächlichen Pfad zu diesem Idealpfad müssen in crontab und den startup.sh und browserstart.sh Skripten angepasst werden.

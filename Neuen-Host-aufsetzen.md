### Generelle Infos
Diese Anleitung geht davon aus, dass der neue Host ein Raspberry ist. Auf andere Geräte/Betriebssysteme ist Sie in verändertet Form anzuwenden.

### Einrichten von Linux
Das erste Einrichten ist dem Nutzer überlassen. Wichtig ist nur, dass der Nutzer "adm-lokal" heißt, da dies ansonsten zu Fehlern in den Skripts führen kann. Zudem ist es wichtig, dass SSH aktiviert ist. Gehen Sie hierzu in die Raspberry Pi-Konfiguration und aktivieren Sie im Tab "Schnittstellen" den SSH-Port.

### Automatischen Schlaf Ausstellen
Da das Gerät nicht nach 10 Minuten in einen Schlafmodus fallen soll deaktivieren wir diesen. Um dies zu tun öffnen wir im Terminal die Datei `lightdm.conf` mit dem Befehl `sudo nano /etc/lightdm/lightdm.conf`. In dieser Datei suchen wir die Zeile `xserver-command=X`, welche mit einem `#` auskommentiert ist. Diesen `#` entfernen wir und fügen hinter das X die Befehle `-s 0 -p 0 -dpms` ein, sodass die ganze Zeile wie folgt aussieht: `xserver-command=X -s 0 -p 0 -dpms`. 

Um unsere Änderungen anzuwenden starten wir den Raspberry einmal neu.

### Node installieren
Um Node zu installieren nutzt diese Anleitung [NVM](https://github.com/nvm-sh/nvm]), jede andere Art die Node und NPM installiert ist jedoch auch valide. Zuerst müssen wir NVM installieren, dies tun wir indem wir die folgenden Befehle nacheinander in das Terminal eingeben:

`curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.5/install.sh | bash`

`export NVM_DIR="$([ -z "${XDG_CONFIG_HOME-}" ] && printf %s "${HOME}/.nvm" || printf %s "${XDG_CONFIG_HOME}/nvm")"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh" # This loads nvm`. 

Danach können wir Node installieren. Das Projekt nutzt Node 20.7.0, welches wir mit dem Befehl `nvm install 20.7.0` installieren. Wollen wir neuere Node-Versionen nutzen können wir mit `nvm install node` die neuste Version installieren. Hier muss jedoch die PATH Variable im startup.sh Skript angepasst werden.

Ob das ganze Unterfangen erfolgreich war lässt sich mit `node -v` überprüfen, welches die genutzte Node Version zurückgeben sollte.

### Repo Clonen
Um das Projekt zu nutzen müssen wir erst das Repository auf unseren Host clonen. Die Anleitung macht dies mit SSH, auch hier ist wieder jede andere Methode die zum Erfolg führt valide.

#### SSH
Zuerst erstellen wir ein neues SSH-Schlüsselpaar um uns bei GitHub zu identifizieren. Diese Keys erstellen wir mit dem Befehl `ssh-keygen`. Wenn gewünscht können hier Keyphrases erstellt werden, diese sind jedoch nicht notwendig. Nach Erstellen der Keys sind diese im .SSH Ordner des Benutzers gespeichert. Eventuell müssen um diesen zu finden im Dateienbrowser noch versteckte Dateien angezeigt werden. 

Innerhalb des .SSH Ordners gibt es zwei Dateien, einmal den Privaten Schlüssel `id_rsa` und den Öffentlichen Schlüssel `id_rsa.pub`. Den Inhalt von zweiterem kopieren wir und öffnen GitHub in unserem Webbrowser. Zuerst müssen wir und hier mit dem OVGNRW-Account aus dem Passwortsafe einloggen. Nachdem wir dies getan haben gehen wir in den GitHub-Einstellungen zum Punkt "SSH and GPG keys" (im Deutschen anders benannt, sollte aber einen ähnlichen Titel haben) und fügen einen neuen SSH-Key hinzu. Hier vergeben wir einen eindeutigen Namen und kopieren danach den Inhalt des Öffentlichen Schlüssels in das Feld darunter. Schlussendlich müssen wir nur noch Speichern.

#### das Repo clonen
Um das Repo zu clonen erstllen wir erst einmal im Benutzerordner einen Ordner namens `ovg-display`. Nun öffnen wir ein Terminal und navigieren mit dem Befehl `cd /home/adm-lokal/ovg-display` zu dem gerade erstellten Ordner. Im Terminal geben wir nun den folgenden Befehl ein um das Repo mit dem gerade erstellten SSH-Key zu clonen `git clone git@github.com:JonasRettig/ovg-display.git`. Nachdem der Download durchgelaufen ist sind alle Dateien des Repos auf unserer Festplatte.

### Crontab aufsetzen
Crontab bietet in Linux die Möglichkeit verschiedene Dinge zeitlich zu automatisieren. Wir nutzten crontab um den "richtigen" Stand der PIs bei einem Neustart wiederherzustellen und Abends den Server zu stoppen. Dies muss jedoch erst eingerichtet werden. Wir öffnen um dies zu tun ein neues Terminal und geben hier `crontab -e` ein. In dem nun öffnenden Texteditor geben wir den Code aus der [crontabsetup.md](https://github.com/JonasRettig/ovg-display/blob/main/scripts/crontabsetup.md) ein. Nachdem der Code eingefügt wurde drücken wir STRG + X um die Änderungen zu speichern und geben danach Y ein und bestätigen dies mit Enter um unsere Aktionen zu bestätigen.

Nun ist der crontab eingesetzt.

### Wetter aktivieren
Um das Wetter zu aktivieren benötigen wir einen API-Key von [OpenWeather](https://home.openweathermap.org/users/sign_in). Hier muss man sich einmak registrieren umd die One Call API 3.0 aktivieren. Hierzu beötigt man legitime Kreditkartendetails, bezahlt werden muss jedoch erst ab 1000 Abrufen pro Tag. Wir können den Schlüssel auch auf maximal 1000 Abrufe pro Tag begrenzen um dem auf jeden Fall aus dem Weg zu gehen. Den API-Schlüssel schreiben wir nun in die .env.template Datei im Repo und benennen diese zu .env um.

### erste Installation
Wir öffnen wieder das Terminal und navigieren mit dem Befehl `cd /home/adm-lokal/ovg-display/ovg-display/scripts` zu den Skripts des Repos. Hier lassen wir mit dem Befehl `bash startup.sh` die Installation des Webservers starten.

Währenddessen öffnen wir den mit Linux mitglieferten Chromium-Browser. Hier gehen wir in die Einstellungen gehen zu dem Tab "on start-up" (auch hier ist der Tab auf Deutsch wieder anders benannt) und klicken auf "Open a specific page or set of pages" und danach auf "add a new page". In das Feld geben wir als Addresse `localhost:3000` ein und speichern unsere Änderungen danach.

### Fehlerquellen
Um Fehler besser auffindig machen zu können erstellt jedes Skript eine Log-Datei mit zugehörigen Zeitstempeln.
#### Falscher PATH
Sollte der deploy.log Log sich darüber beschweren, dass npm nicht benutzt werden kann, liegt das daran, dass die PATH-Variable im startup.sh Skript falsch ist. Um dies zu beheben öffnen wir ein Terminal und geben hier `$PATH` ein. Den Output dieses Befehls setzen wir anstelle des bestehenden PATHS im startup.sh Skript ein.
#### Ordner/Skript wurde nicht gefunden
Zeigt der deploy.log Log an, dass der Ordner/das Skript nicht gefunden wurde liegt das daran, dass der Pfad zum startup.sh Skript nicht gleich `/home/adm-lokal/ovg-display/ovg-display/scripts/startup.sh`. Jegliche Unterschiede vom tatsächlichen Pfad zu diesem Idealpfad müssen in crontab und den startup.sh und browserstart.sh Skripten angepasst werden.
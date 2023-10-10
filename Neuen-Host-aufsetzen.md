### Generelle Infos
Diese Anleitung geht davon aus, dass der neue Host ein Raspberry ist. Auf andere Geräte/Betriebssysteme ist Sie in verändertet Form anzuwenden.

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
Zuerst erstellen wir ein neues SSH-Schlüsselpaar um uns bei GitHub zu identifizieren. Diese Keys erstellen wir mit dem Befehl `ssh-keygen`
#### Ordnerstruktur

### Crontab aufsetzen

### Fehlerquellen
#### Falscher PATH
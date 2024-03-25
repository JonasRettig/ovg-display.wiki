### Einschalten und Verbinden
Um den PI zum Laufen zu bekommen muss er an den Strom angeschlossen werden und per Mini HDMI -> HDMI Kabel an den Fernseher angeschlossen werden. Der PI startet automatisch sobald er mit dem Strom verbunden wird.


### Einloggen (nicht notwendig)
Fordert de PI eine Anmeldung so sind die Zugangsdaten im Passwortsafe zu finden. Kleiner Tipp: @-Zeichen macht man unter Debian mit der Tastenkombination „Strg + Shift + U + 4 + 0“. Dieses Passwort wird in jedem Fall bei SSH-Verbindungen benötigt.

### SSH
Das Gerät ist so eingerichtet, dass durch das Skript `disabledevices.sh` beim Gerätestart alle Ports des PIs deaktiviert werden. So ist dieser nur über SSH zu erreichen. Hierzu muss auf einem Gerät im Freifunk-Netzwerk ein Terminal geöffnet werden. Hier muss nun `ssh adm-lokal@IP-Adresse` eingegeben werden. Bestätigen Sie die Anmeldung mit dem Passwort aus dem Passwortsafe. Die IP-Adresse ist leider nicht statisch und muss zum Beispiel über das Interface des Freifunk Switches herausgefunden werden.
Sollten dies nicht funktionieren kann zur Not auch das Skript `disabledevices.sh` so bearbeitet werden, dass das Gerät beim Neustart die gewünschten Ports nicht deaktiviert. Die Zugangsdaten für einen dem GitHub-Projekt berechtigten Account ist auch im Passwortsafe zu finden.

### Übersicht über Automatisierung
Beide PIs haben Scripts die das Deployment der Webseite automatisieren. Wann was passiert lässt sich aus folgender Tabelle entnehmen:
| Wann?                                                       | Wer?           | Was?                                                                                                                    | Überprüfung                        |
|-------------------------------------------------------------|----------------|-------------------------------------------------------------------------------------------------------------------------|------------------------------------|
| Nach jedem Neustart | Host           | Sucht nach Neuerungen im Code, baut die Seite neu auf, falls Neuerungen gefunden wurden, hostet die Seite in jedem Fall | In der log Datei deploy.log        |
| Nach jedem Neustart | Host | Startet den Browser im Kioskmodus (kann nur mit Alt + F4 geschlossen werden)                                            | In der log Datei browserdeploy.log |
| Nach jedem Neustart | Host | deaktiviert alle USB-Ports und den Ethernet-Port                                           | In der log Datei disabledevices.log |
| Abends Um 9 Uhr                                             | Host | Schließt den Browser und stoppt den Server                                                                              | In der log Datei shutdown.log      |

### Änderungen vornehmen
Sollen Änderungen am Code vorgenommen werden ist auf dem PI Visual Studio Code installiert. Das Gerät sind über den GitHub Account OVGNRW (Zugangsdaten im Passwortsafe) autorisiert das Projekt zu verwalten, die Authentifizierung funktioniert über ein SSH-Keypair. Hier ist zu beachten das nicht direkt auf den Master Branch gepusht werden darf, hier muss über GitHub eine Pull Request gestartet werden.

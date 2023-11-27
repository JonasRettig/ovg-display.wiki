### Einschalten und Verbinden
Um die Pis zum Laufen zu bekommen müssen die an den Strom angeschlossen werden und per Mini HDMI -> HDMI Kabel an den Fernseher angeschlossen werden. Die PIs starten automatisch sobald die mit dem Strom verbunden werden.


### Einloggen (meistens nicht notwendig)
Fordern die PIs eine Anmeldung so sind die Zugangsdaten im Passwortsafe zu finden. Kleiner Tipp: @-Zeichen macht man unter Debian mit der Tastenkombination „Strg + Shift + U + 4 + 0“. Dieses Passwort wird auch bei SSH-Verbindungen benötigt.

### SSH
Beide Geräte sind so eingerichtet das durch das Skript `disableDevices.sh` beim Gerätestart alle Ports der PIs deaktiviert werden. So sind diese nur über SSH zu erreichen. Hierzu muss auf einem Gerät im Freifunk-Netzwerk ein Terminal geöffnet werden. Hier muss nun `ssh adm-lokal@_IP-Adresse_` eingegeben werden. Bestätigen Sie die Anmeldung mit dem Passwort aus dem Passwortsafe. Die IP-Adressen können Sie dieser Tabelle entnehmen:

| Gerät    | IP |
|----------|----|
| Host     |    |
| Recevier |    |

Sollten diese IP-Adressen nicht funktionieren kann zur Not auch das Skript `disableDevices.sh` so bearbeitet werden, dass das Gerät beim Neustart die gewünschten Ports nicht deaktiviert.

### Info: Unterscheidung Host/Receiver
Die PIs sind in Host und Receiver aufgeteilt. Der Host lässt startet einen Webserver und öffnet diese Seite im Browser. Der Receiver muss sich im selben Netzwerk wie der Host befinden und öffnet dann die Seite, die vom Host bereitgestellt werden. Der Host ist durch eine Aufschrift auf seinem Case gekennzeichnet, der Receiver ebenso.

### Übersicht über Automatisierung
Beide PIs haben Scripts die das Deployment der Webseite automatisieren. Wann was passiert lässt sich aus folgender Tabelle entnehmen:
| Wann?                                                       | Wer?           | Was?                                                                                                                    | Überprüfung                        |
|-------------------------------------------------------------|----------------|-------------------------------------------------------------------------------------------------------------------------|------------------------------------|
| Nach jedem Neustart | Host           | Sucht nach Neuerungen im Code, baut die Seite neu auf, falls Neuerungen gefunden wurden, hostet die Seite in jedem Fall | In der log Datei deploy.log        |
| Nach jedem Neustart | Host, Receiver | Startet den Browser im Kioskmodus (kann nur mit Alt + F4 geschlossen werden)                                            | In der log Datei browserdeploy.log |
| Nach jedem Neustart | Host, Receiver | deaktiviert alle USB-Ports und den Ethernet-Port                                           | In der log Datei deviceDisable.log |
| Abends Um 9 Uhr                                             | Host, Receiver | Schließt den Browser und stoppt den Server                                                                              | In der log Datei shutdown.log      |

### Änderungen vornehmen
Sollen Änderungen am Code vorgenommen werden ist auf beiden PIs Visual Studio Code installiert. Beide Geräte sind über den GitHub Account OVGNRW (Zugangsdaten im Passwortsafe) autorisiert das Projekt zu verwalten. Hier ist zu beachten das nicht direkt auf den Master Branch gepusht werden darf, hier muss über GitHub eine Pull Request gestartet werden.

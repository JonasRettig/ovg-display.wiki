### Einschalten und Verbinden
Um die Pis zum Laufen zu bekommen müssen die an den Strom angeschlossen werden und per Mini HDMI -> HDMI Kabel an den Fernseher angeschlossen werden. Die PIs starten automatisch sobald die mit dem Strom verbunden werden.


### Einloggen (meistens nicht notwendig)
Fordern die PIs eine Anmeldung so sind die Zugangsdaten im Passwortsafe zu finden. Kleiner Tipp: @-Zeichen macht man unter Debian mit der Tastenkombination „Strg + Shift + U + 4 + 0“.

### Info: Unterscheidung Host/Receiver
Die PIs sind in Host und Receiver aufgeteilt. Der Host lässt startet einen Webserver und öffnet diese Seite im Browser. Der Receiver muss sich im selben Netzwerk wie der Host befinden und öffnet dann die Seite, die vom Host bereitgestellt werden. Der Host ist durch eine Aufschrift auf seinem Case gekennzeichnet, der Receiver ebenso.

### Übersicht über Automatisierung
Beide PIs haben Scripts die das Deployment der Webseite automatisieren. Wann was passiert lässt sich aus folgender Tabelle entnehmen:
| Wann?                                                       | Wer?           | Was?                                                                                                                    | Überprüfung                        |
|-------------------------------------------------------------|----------------|-------------------------------------------------------------------------------------------------------------------------|------------------------------------|
| Nach jedem Neustart und an jedem Wochentag um 6 Uhr morgens | Host           | Sucht nach Neuerungen im Code, baut die Seite neu auf, falls Neuerungen gefunden wurden, hostet die Seite in jedem Fall | In der log Datei deploy.log        |
| Nach jedem Neustart und an jedem Wochentag um 6 Uhr morgens | Host, Receiver | Startet den Browser im Kioskmodus (kann nur mit Alt + F4 geschlossen werden)                                            | In der log Datei browserdeploy.log |
| Abends Um 9 Uhr                                             | Host, Receiver | Schließt den Browser und stoppt den Server                                                                              | In der log Datei shutdown.log      |

### Änderungen vornehmen
Sollen Änderungen am Code vorgenommen werden ist auf beiden PIs Visual Studio Code installiert. Beide Geräte sind über den GitHub Account OVGNRW (Zugangsdaten im Passwortsafe) autorisiert das Projekt zu verwalten. Hier ist zu beachten das nicht direkt auf den Master Branch gepusht werden darf, hier muss über GitHub eine Pull Request gestartet werden.

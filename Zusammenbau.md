Bevor Kabel und Bauteile bestellt werden und der 3D-Drucker angeworfen wird, sollte die Verteilung der Baugruppen im Schiff geklärt sein:
* Wo soll die IMU sitzen, wo die Bedieneinheit?
* Und soll die Zentraleinheit aufgetrennt werden oder nicht? 
* Wenn ja, müssen ein eigenes Gehäuse für die Motorsteuerung entworfen und weitere Anschlussmöglichkeiten eingeplant werden. 

Wenn dann fertig geplant und alle Bauteile besorgt und Platinen bestellt wurden, kann der Zusammenbau beginnen.

Dazu sollten zunächst die Gehäuse gedruckt werden. Je nach Einbauort kommt als Filament für den Druck PLA (für die Verwendung innenbords) oder ASA für die Verwendung unter Wettereinwirkung in Frage. 

Das Einlöten der Bauteile auf die Platinen ist bis auf die beiden SMD-ICs unproblematisch. Auf der HAT-Seite finden sich dazu [2 Anleitungsvideos](https://github.com/moeritsen2/pypilot_obp/wiki/HAT%E2%80%90Platine). Ein wenig tricky kann das Verlöten der 12poligen Stecker und Buchsen werden. Da diese nur geringe Kosten verursachen, kann es sinnvoll sein, gleich mehrere Exemplare zu bestellen, falls "etwas daneben geht".

Bevor alle Baugruppen zusammengesteckt und verkabelt werden, ist es hilfreich, vorab mit einem Vielfachmessgerät zu prüfen, ob die richtigen Versorgungsspannungen an den einzelnen Baugruppen ankommen. Als 12V-Spannungsversorgung kann z.B. auch eine Powerbank dienen, die 12V Ausgangsspannung liefert. 

Wenn der Aktuator nicht zur Verfügung steht, reicht es auch, ein Vielfachmessgerät an den entsprechenden Ausgang der Motorsteuerung anzuschließen. Bei "Kursänderungen" wird man sofort eine Veränderung der Spannung am Messgerät beobachten. Wenn nicht, ist etwas defekt.

Grundsätzlich ist es m.E. gut, für den ersten Test nur mit dem Raspberry mit eingeschobener SD-Card zu beginnen, um die Softwareseite Stück für Stück zu testen. Zuvor sollte natürlich das [aktuelle Tinypilot-Image](https://pypilot.org/images/tinypilot_2024_07_17.img.xz) heruntergeladen und auf die SD-Karte geschrieben worden sein. 
Alternativ lässt sich auch ein Openplotter-Image laden und darauf das Pypilot-PlugIn installieren. In jedem Fall ist es das einfachste, mit der App [Raspberry PI Imager](https://downloads.raspberrypi.org/imager/imager_latest.exe) die SD-Karte zu flashen.

Wie man die Software konfiguriert, erläutert einmal das [Pypilot-Manual](https://pypilot.org/doc/pypilot_user_manual/pdf/pypilot_user_manual.pdf), ebenso gibt es das [Pypilot Workbook](https://github.com/pypilot/workbook/wiki), das detailliert hilft.

Wenn sich dann die Weboberfläche von Pypilot auf einem Endgerät im gleichen WLAN aufrufen ließ, kann danach Baugruppe für Baugruppe weiter angeschlossen werden.
1. Erst die IMU, die dann eine Kursangabe auf die Weboberfläche zaubert.
1. Dann die Bedieneinheit, deren Steuertasten-LEDs beim Start zu leuchten beginnen sollten. Ein Druck auf die On/ Off-Taste sollte den Pypilot - ebenfalls sichtbar auf der Weboberfläche - aktivieren, die LED des Tasters wird erst zu leuchten beginnen, wenn der Motorcontroller angeschlossen ist.
1. Nun erst auch den Motorcontroller mit dem Aktuator oder vorher das erwähnte Vielfachmessinstrument zur Spannungsüberprüfung. Wenn der Controller richtig angeschlossen ist, werden die weißen LEDs auf der Platine anzeigen, dass sich Daten auf der seriellen Leitung bewegen. Wenn nicht, sind meist TX und RX vertauscht oder die 5V-Leitung ist nicht verbunden. Wenn das läuft, wird der Motorcontroller auf der Weboberfläche erkannt werden und die Aktivierungs-LED des On/OFF-Tasters wird ebenfalls funktionieren.
1. Wenn nun alle Komponenten grundsätzlich funktionieren, geht es ans Kalibrieren, Einstellen und Optimieren.
1. Die Kalibrierung der Beschleunigungs- und Lagesensorik kann wie im Manual beschrieben bereits am Schreibtisch erfolgen. Der Kompass-Sensor wird wirklich erfolgreich erst an Bord kalibriert werden können.

Alle weiteren Einstellungen, wie der Pilot arbeiten soll und kann, sollten mit dem Manual in der Hand an Bord getestet werden. Das gilt auch für die Verbindungen mit GPS, Windsensor und Navigationssoftware fürs Routing. Grundsätzlich gilt, dass der Pypilot sich automatisch an einem SignalK-Server anmeldet und von dort Daten bezieht bzw. dorthin liefert. Dazu muss der Pypilot im gleichen Netz laufen. Auch muss man die Anmeldung des Pypilot im SignalK-Server quittieren. Und selbstredend muss ein SignalK-Server erfolgreich aufgesetzt im Netz laufen.

### Ein Wort noch zur Datensicherung...

Es ist nicht so einfach, einmal erzeugte Kalibrierungsdaten und andere Einstellungen des Pypilot an anderer Stelle zu sichern. Es ist allerdings m.E. von großer Bedeutung, um z.B. eine zweite SD-Karte fertig eingerichtet zur Verfügung zu haben, sollte die erste defekt werden.

Hier hilft die Open Source Software [FileZilla](https://filezilla-project.org/). Mit ihr lässt sich eine Verbindung auf den Pypilot herstellen. Im versteckten Ordner /.pypilot/ finden sich die Dateien 
* pypilot.conf
* hat.conf
* networking.txt

Sie enthalten alle wichtigen Einstellungen und können bei einer Neuinstallation einfach mit Filezilla überschrieben werden.

Der Vollständigkeit halber:

In der originären Konfiguration erreicht man tinypilot mit
* http.//192.168.14.1
* Für Filezilla wird der Port 22 benutzt.
* Username: tc
* Passwort: pypilot

Auf diese Weise lässt sich ohne größere Linux-Konsolen-Verrenkungen auch ein Update realisieren:
* Man sichert die genannten 3 Dateien,
* schreibt ein neues Image auf eine weitere SD-Card,
* schiebt die SD-Card in den Raspi und startet das neue, frische Tinypilot,
* überschreibt die 3 Dateien per Filezilla auf dem neuen Tinypilot...











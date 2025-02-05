## Hardwarekomponenten des Pypilot:

![](https://github.com/moeritsen2/pypilot_obp/blob/bba16c9f2d2199810e6a800dc269ba62a43367e5/pics/Ueberblick.PNG)


## Gehäuse und Platinen im gemeinsamen Gehäuse:

![](https://github.com/moeritsen2/pypilot_obp/blob/e4129bb89b3e03260322342824eee87747be137a/pics/%C3%9Cbersicht%20Pypilot%202025/Gehaeuse-bezeichnet.PNG)

Die Motorsteuerung kann mit geringem Aufwand in ein eigenes Gehäuse näher an Stromversorgung und/ oder Aktuator gesetzt werden.
Dann muss nur die durch Optokoppler gesicherte serielle Verbindung nach außen geführt werden und - wenn benötigt - die Zuführung zur AUTO-LED zur Bedieneinheit.
Das Gehäuse wurde in PLA oder ASA auf einem 3D-Drucker gedruckt, der Entwurf wurde mit Fusion360 entwickelt. 

## Lage und Bezeichnungen der Anschlüsse:
![](https://github.com/moeritsen2/pypilot_obp/blob/e4129bb89b3e03260322342824eee87747be137a/pics/%C3%9Cbersicht%20Pypilot%202025/Gehaeuse%20Buchsen%20bezeichnet.PNG)

## Bedieneinheit

In einem selbst gedruckten Gehäuse befinden sich 5 Taster, die einen LED-Ring besitzen. 4 Taster haben die Funktion, Steuerbefehle an den Pypilot weiter zu geben. Der On/ Off-Taster schaltet den Pypilot aktiv oder inaktiv.
Die LEDs der 4 Richtungstaster leuchten, wenn der Pypilot mit Strom versorgt ist. Die Helligkeit der LEDs lässt sich mit einem selbst gewählten Vorwiderstand bestimmen, der in die Platine der Bedieneinheit eingelötet werden kann. 
Man sollte die Helligkeit der LEDs so bestimmen, dass sie nicht bei Dunkelheit blenden, aber zu erkennen sind. So lassen sich die Taster auch bei Dunkelheit ausreichend schnell finden und bedienen.
Der On/ Off-Taster aktiviert oder deaktiviert den Autopiloten. Das wird durch den gelben LED-Ring des Tasters signalisiert.

![](https://github.com/moeritsen2/pypilot_obp/blob/e4129bb89b3e03260322342824eee87747be137a/pics/%C3%9Cbersicht%20Pypilot%202025/Bedieneinheit%20bezeichnet.PNG)

Um die Bedieneinheit flexibel an Bord auf- oder anzubauen, wird eine Aufnahme der australischen Firma [Railblaza](https://intl.railblaza.com/product-category/base-mounts/starport/) empfohlen. Die Produkte dieser Firma sind m.E. robust und preisgünstig. Die Aufnahmekränze passen zudem in Winschenaufnahmen.

Im Bild ist eine Papiervorlage für die Frontplatte des Gehäuses abgebildet. Sie lässt sich ohne weiteres mit einem Laserdrucker auch auf Outdoor-Klebefolien drucken, um eine robuste Frontplattenbeschriftung zu erhalten. Es empfiehlt sich, für den Einsatz in rauen Bedingungen die Frontplatte mit aufgeklebter Folie noch mit Klarlack zu überziehen, um eine wasserfeste Oberfläche zu erzielen. Im Downloadbereich kann die Vorlage heruntergeladen werden.

## IMU

Der Pypilot benötigt die Daten eines kalibrierten 9-Achsen-Gyros, einer sogenannten IMU (inertial measurement unit). Wie man die Kalibrierung durchführt, erläutert das [Pypilot-Manual.](https://pypilot.org/doc/pypilot_user_manual/#calibration-instructions)

![ohne IMU](https://github.com/moeritsen2/pypilot_obp/blob/3c2eeef3d26ede476c17918c71ef7ffeca896622/pics/Gyro2.jpg)

![mit IMU ICM 20948](https://github.com/moeritsen2/pypilot_obp/blob/3c2eeef3d26ede476c17918c71ef7ffeca896622/pics/Gyro1.jpg)

Durch den auf der HAT-Platine und der Gyroplatine verbauten I2C-Leitungstreiber kann die IMU auch in mehreren Metern Entfernung von der Zentraleinheit an einen Ort eingebaut werden, der möglichst wenig von magnetischen Einflüssen betroffen ist.
Die Platine ist ein Entwurf des Segeln-Forum-Mitglieds Ohli. Eine Überarbeitung mit Bohrlöchern für den Einbau in ein geeignetes Gehäuse ist geplant.

## Aktuator

Der im vorgestellten Aufbau verwendete Aktuator (oder Pinnenantrieb) stammt von der niederländischen Firma [PcNautic](https://pcnautic.com/de/PRODUKTE/pcnautic-bare-Pinnenantrieb). Er besitzt Endlagenschalter und einen Ruderlagengeber, den der Pypilot auswerten kann.

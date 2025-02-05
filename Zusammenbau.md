Bevor vor allem Kabel bestellt werden und der 3D-Drucker angeworfen wird, sollte die Verteilung der Baugruppen im Schiff geklärt sein:
Wo soll die IMU sitzen, wo die Bedieneinheit?
Und soll die Zentraleinheit aufgetrennt werden oder nicht? Wenn ja, müssen ein eigenes Gehäuse für die Motorsteuerung entworfen und weitere Anschlussmöglichkeiten eingeplant werden. 

Wenn dann fertig geplant und alle Bauteile besorgt und Platinen bestellt wurden, kann der Zusammenbau beginnen.

Dazu sollten zunächst die Gehäuse gedruckt werden. Je nach Einbauort kommt als Filament für den Druck PLA (für die Verwendung innenbords) oder ASA für die Verwendung unter Wettereinwirkung in Frage. 

Das Einlöten der Bauteile auf die Platinen ist bis auf die beiden SMD-ICs unproblematisch. Auf der HAT-Seite finden sich dazu [2 Anleitungsvideos](https://github.com/moeritsen2/pypilot_obp/wiki/HAT%E2%80%90Platine). Ein wenig tricky kann das Verlöten der 12poligen Stecker undf Buchsen werden. Da diese nur geringe Kosten verursachen, kann es sinnvoll sein, gleich mehrere Exemplare zu bestellen, falls "etwas daneben geht".

Bevor alle Baugruppen zusammengesteckt und verkabelt werden, ist es hilfreich, vorab mit einem Vielfachmessgerät zu prüfen, ob die richtigen Versorgungsspannungen an den einzelnen Baugruppen ankommen. Als 12V-Spannungsversorgung kann z.B. auch eine Powerbank dienen, die 12V Ausgangsspannung liefert. 

Wenn der Aktuator nicht zur Verfügung steht, reicht es auch, ein Vielfachmessgerät an den entsprechenden Ausgang der Motorsteuerung anzuschließen. Bei "Kursänderungen" wird man sofort eine Veränderung der Spannung am Messgerät beobachten. Wenn nicht, ist etwas defekt.





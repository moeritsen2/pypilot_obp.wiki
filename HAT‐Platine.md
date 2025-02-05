### Überblick über den Aufbau des HAT für einen Raspberry 3 oder einen Zero

Der originale HAT von Sean D'Epagnier enthält eine Reihe von Features, die in meinen Augen für einen Betrieb an Bord nicht unbedingt notwendig sind und den Aufbau verkomplizieren. So ist das LCD, das Teil des originalen Hats ist, schlecht bedienbar. Da das HAT inklusive LCD und Raspberry in einem gemeinsamen Gehäuse sitzt, sind die Einbaumöglichkeiten zudem eingeschränkt.
Interessant für die Zukunft wäre eine Lösung mit einem E-Paper-Display wie dem des OBP-60, das zB per NMEA2K angebunden wird.

Mein Ansatz war, die Bedieneinheit möglichst schmal zu halten, also eine Hardware für das Aktivieren und Deaktivieren des Piloten und wenige Tasten zur Kurskorrektur zur Verfügung zu haben, die unabhängig von der Web-Oberfläche des Pypilot arbeitet. 

Daher habe ich einen eigenen HAT entworfen, der Zugriff auf max. 6 GPIOs bietet. Daüber hinaus sollte die Einbindung der seriellen Schnittstelle für den Motorcontroller per Optokoppler integriert werden, um eine längere störungsfreie Kabelverbindung zwischen Motorcontroller und zentraler Einheit zu ermöglichen. Das gleiche gilt für die Anbindung der IMU, deren I2C-Schnittstelle eigentlich nur Kabelverbindungen bis zu 20 oder 30cm zulässt. Daher ist ein Leitungstreiber für die I2C-Schnittstelle verbaut, der es ermöglicht, die IMU in einem eigenen Gehäuse auch einige Meter entfernt an einer magnetisch unkritischen Stelle an Bord zu verbauen.

Die Pull-UP-Widerstände sind laut Aussage von Sean eigentlich unnötig, da die Raspberrys elektronische Widerstände für die GPIOs eingebaut haben. Gleichwohl hatte ich immer den Eindruck, dass die Taster besser funktionieren mit "richtigen" Pull-up-Widerständen. Deswegen sind sie da.

Auch sollte die 12V-Versorgung auf dem HAT integriert werden. Ich habe mich für die zwar teure, aber einfach einzubauende und elektrisch saubere Lösung mit einem Traco-DC-DC-Wandler entschieden, der wenig Abwärme produziert - anders als viele chinesische Billig-Wandler-Platinen.

![Fertig bestückte Platine](https://github.com/moeritsen2/pypilot_obp/blob/3c2eeef3d26ede476c17918c71ef7ffeca896622/pics/HAT-Platine1.jpg)

Zusätzlich ist auf der Platine noch eine Möglichkeit enthalten, die Leitung für die Aktivierungs-LED durchzuschleifen. Diese Durchleitung wird aber nicht mehr benötigt. 

Auf der Platine befinden sich 2 SMD-ICs. Wie man als Hobbyist durchaus erfolgreich SMD-Bauteile auflöten kann, zeigen diese beiden Videos. Vor allem Video 2 hat mir sehr weiter geholfen.

[SMD-Löten "klassisch"](https://www.youtube.com/watch?v=b57vl2nJunY)

[SMD-Löten mit Flussmitteleinsatz](https://www.youtube.com/watch?v=4GrQNH80oDY)

Über die Anschlussklemmen können dann entsprechende Verbindungen zu IMU und Bedieneinheit realisiert werden. Schaltpläne und Platinenlayouts befinden sich im Downloadbereich. 

![Platine Bedieneinheit](https://github.com/moeritsen2/pypilot_obp/blob/3c2eeef3d26ede476c17918c71ef7ffeca896622/pics/IMG_2758.jpg)

R2 ist hier mit 220Ohm bestückt, um die Leuchtstärke der LEDs zu verringern. Der Widerstand kann darüber hinaus per Jumper gebrückt werden, um die maximale Leuchtkraft der LEDs zu testen.

![Platine IMU](https://github.com/moeritsen2/pypilot_obp/blob/3c2eeef3d26ede476c17918c71ef7ffeca896622/pics/Gyro2.jpg)

Die Platine für die IMU stammt wie erwähnt vom Segeln-Forum-Mitglied Ohli. Bei dieser Platine, die über ihn (hoffentlich noch) erhältlich ist, müssen Befestigungsbohrungen selbst hergestellt werden. Die Art und Weise, wie im Bild Kabel in die Steckpfosten geführt sind, ist - wenn überhaupt - nur für einen schnellen, fliegenden Aufbau geeignet. Für einen endgültigen Aufbau an Bord sollten **Aderendhülsen** benutzt werden, mindestens aber eine **Verzinnung** der Kabelenden.

![bestückte IMU-Platine](https://github.com/moeritsen2/pypilot_obp/blob/3c2eeef3d26ede476c17918c71ef7ffeca896622/pics/Gyro1.jpg)

Der auf der HAT-Platine befindliche Leitungstreiber P82B715P findet hier sein Gegenstück in einer DIL-Fassung.
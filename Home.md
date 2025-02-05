# Willkommen zum Wiki für den OBP-Pypilot!


Pypilot ist ein Autopilot für Boote, der entwickelt wurde von Sean d'Epagnier.
Software, Schaltpläne und Dokumentation stehen frei als Open Source zur Verfügung und können auf der [Website von Pypilot](https://pypilot.org/) eingesehen werden ().

In dieser Dokumentation soll ein Aufbau vorgeschlagen werden, der an einigen Stellen vom Original abweicht:

### 1. Gemeinsamkeiten: 
  * Dieser Pypilot ist für eine Pinnensteuerung auf Booten bis ca. 34Fuss ausgelegt
*   Die Motorsteuerung von Pypilot wird genutzt, damit auch die originale Firmware für den verbauten Arduino.
*   Die Softwarebasis ist [Tinypilot](https://pypilot.org/download.php?Down=images/tinypilot_2024_07_17.img.xz) in der Version vom 17.7.2024.

### 2. Unterschiede und Erweiterungen
*   Die Bedieneinheit ist wesentlich vereinfacht, basierend auf einer eigenen Platine.
*   Sie enthält nur Taster für Auto on/Off und Stb/ Bb.
  
*   Für den zu verwendenden Raspberry ist eine eigene Aufsatzplatine entworfen worden (HAT), die einmal die Zuleitungen zur Bedieneinheit (GPIOs) enthält.
*   Dann ist die Schaltung der Optokoppler vom Original-HAT übernommen worden.
*   Für eine längere I2C-Verbindung zum 9-Achsen-Gyro ist die [Schaltung von Andreas29](https://open-boat-projects.org/de/pypilot/) verwendet worden, die er im Open Boat Project veröffentlicht hat. Die IMU (9-Achsen-Gyro) sitzt auf einer Platine, die [Ohli aus dem Segeln-forum](https://www.segeln-forum.de/thread/68916-pypilot/?postID=2599035#post2599035) entworfen hat. 
* Statt der IBT2-Einheit plus Arduino, wie von Andreas29 seinerzeit vorgestellt, habe ich die originale Motorsteuerung mit integriertem, geflashten Arduino von Sean eingesetzt. Diese Steuerung scheint nach ersten Tests besser zu funktionieren, es gibt zB keine Fehlermeldungen mehr, wenn die Endlage des Aktuators erreicht wurde. Gleichwohl arbeitet das System auch mit einer IBT2-Motorsteuerung. Leider ist die Motorsteuerung von Sean D'Epagnier zur Zeit nicht lieferbar. Im Open Marine Forum hat der User Jean-Marc Douroux eine [neue Platine](https://forum.openmarine.net/showthread.php?tid=5854&page=5)neue Platine entwickelt, die sich gerade in der Testphase befindet.

### 3. Verfügbarkeit von Dokumenten und Hardware
*   Schaltpläne und Platinenentwürfe stehen als KiCad-Projekt zur Verfügung und dürfen für private Zwecke weiter verwendet werden.
*   Die selbst entworfenen Platinen sind verfügbar bei Aisler.
*   Gehäuse-Entwürfe stehen als 3D-Print-oder Fusion360-Dateien zur Verfügung.
*   Eine Bauteilliste findet sich am Ende der Dokumentation.    

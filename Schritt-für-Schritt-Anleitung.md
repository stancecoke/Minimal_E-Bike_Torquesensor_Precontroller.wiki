## METOP - Minimal E-Bike Torquesensor Precontroller
Das Poti zur Einstellung der Unterstützung sollte ca. 1kOhm haben und zum Flashen entweder nicht angeschlossen oder ganz aufgedreht sein. 

Um das Programm auf den Digispark zu bekommen, sind wenige Schritte erforderlich. Diese Anleitung ist für Windows 10.

### 1. Herunterladen und Installieren der Digispark-Treiber.
Lade die Treiber herunter: [Download-Link](https://github.com/digistump/DigistumpArduino/releases/download/1.6.7/Digistump.Drivers.zip)
- Öffne den Windows-Explorer (Windows-Taste + e). 
- Klicke doppelt auf den Ordner "Downloads" 
- Klicke doppelt auf die Datei "Digistump.Drivers.zip"
- Wenn kein Zip-Tool installiert ist, erscheint ganz oben im Explorer-Fenster die Schaltfläche "Alle Extrahieren" Auf die Schaltfläche klicken und den Dialog mit Klick auf "Extrahieren" bestätigen. Der entpackte Ordner "Digistump Drivers" wird angezeigt.
- Klicke doppelt auf den Ordner "Digistump Drivers"
- Klicke doppelt auf die Datei "Install Drivers.exe" und bestätige jeweils die Anfragen des Installers.

### 2. Herunterladen und Installieren von Arduino.
Lade Arduino herunter : [Download-Link](https://www.arduino.cc/download_handler.php)
- Öffne den Windows-Explorer (Windows-Taste + e). 
- Klicke doppelt auf den Ordner "Downloads" 
- Klicke doppelt auf die Datei "arduino-xxx-windows.exe" (Statt dem xxx steht im Dateinamen die Versionsnummer) und bestätige jeweils die Anfragen des Installers.

### 3. Herunterladen des Programmes für den METOP
Lade METOP herunter : [Download-Link](https://github.com/stancecoke/Minimal_E-Bike_Torquesensor_Precontroller/archive/master.zip)
- Öffne den Windows-Explorer (Windows-Taste + e). 
- Klicke doppelt auf den Ordner "Downloads" 
- Klicke doppelt auf die Datei "Minimal_E-Bike_Torquesensor_Precontroller-master.zip"
- Klicke doppelt auf "Minimal_E-Bike_Torquesensor_Precontroller-master"
- Klicke doppelt auf "FC_fuer_Arme.ino" Die Arduino IDE öffnet sich und fragt, ob Order angelegt und Datei verschoben werden soll, bestätige mit "OK"

### 4. Pfad zu Digistump in die Voreinstellungen der Arduino IDE eintragen
- Klicke in der Arduino IDE ganz oben in der Menüliste auf "Datei" und dann auf "Voreinstellungen"
- in dem erscheinenden Fenster trage in das Feld "Zusätzliche Bordverwalter-URLs" die Adresse "http://digistump.com/package_digistump_index.json" ein und klicke auf "OK"

### 5. Digistump zu Boardverwalter hinzufügen
- Klicke in der Arduino IDE ganz oben in der Menüleiste auf "Werkzeuge", gehe mit der Maus zu "Board..." und klicke dann ganz oben auf "Boardverwalter" 
- Scrolle in dem erscheinenden Fenster runter bis zu dem Eintrag "Digistump AVR Board", gehe mit der Maus über diesen Eintrag und klicke auf "Installieren"

### 6. Digispark als Board auswählen
- Klicke in der Arduino IDE ganz oben in der Menüleiste auf "Werkzeuge", gehe mit der Maus zu "Board...", scrolle bis zum Eintrag "Digispark (default 16,5MHz)" und klicke darauf. Damit ist alles fertig eingerichtet.

### 7. Hochladen des Programms auf den Digispark
- Klicke in der Ardunio IDE oben links unterhalb der Menüleiste auf den grünen Pfeil nach rechts. Nach einiger Zeit erscheint unten in dem schwarzen Fenster in oranger Schrift die Meldung "Plug in device now... (will timeout in 60 seconds)"
- Stecke jetzt den Digispark in einen USB-Anschluß des Computers. Nach einiger Zeit erscheint die Meldung ">> Micronucleus done. Thank you!"

Geschafft :-)






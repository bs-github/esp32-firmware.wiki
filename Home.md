Dieses Projekt ermöglicht, die [Tinkerforge WARP-Firmware](https://github.com/Tinkerforge/esp32-firmware) als Alternative für die [EN+ 11kW Smart Home Series Wallbox](https://www.en-plustech.com/smart-home-series-ce.html) (AC011K-AE-25) zu verwenden, die z.B. von Autoaid als _Intelligent Wallbox 11kW_ und von Entratek als _Power Dot Eco_ erhältlich ist. Inzwischen gibt es sie auch von AMS Energy und mit EVSEDO-Branding bei Otto, Saturn und Mediamarkt.

# Warum eine alternative Firmware?
Die ursprüngliche Firmware benötigt eine dauerhafte Internetverbindung, um mit einem zentralen OCPP-Server zu kommunizieren. Die Steuerung und Überwachung des Ladevorgangs erfolgt über eine Smartphone-App, die ebenfalls mit diesem zentralen Server kommuniziert. Das kann für Unternehmen nützlich sein, die ihren Kunden alle Ladevorgänge in Rechnung stellen. Für den privaten Gebrauch wollen Sie aber vielleicht nicht alle Ihre Zugangs- und Transaktionsdaten auf einem zentralen Server speichern.

Mit der alternativen WARP-Firmware läuft auf der Wallbox ein Webserver, der eine Benutzeroberfläche über jeden Webbrowser auf Ihrem Smartphone, Tablet oder PC bereit stellt. Er kann sich mit Ihrem WiFi-Heimnetzwerk verbinden oder als Access Point sein eigenes WiFi-Netzwerk aufspannen. Die Überwachung und Steuerung des Ladevorgangs ist auch über universelle APIs möglich. Damit lässt sich beispielsweise relativ einfach eine Solar-Überschussladung realisieren.

Die aktuelle Beta-Version der alternativen Firmware hat folgende Features:
* Autostart (Laden direkt nach Einstecken) aktivierbar
* RFID-Ladestart und -stop möglich
* Betrieb als Access Point oder als WiFi Client möglich
* Bedienung, Konfiguration und Monitoring über eigene Web-Oberfläche möglich
* Ändern der Ladestromstärke ohne Ladeunterbrechung möglich
* Lastmanagement möglich
* MQTT-Unterstützung für externe Steuerung und Monitoring
* HTTP-API verfügbar
* Anzeige von Ladedaten wie Spannungen, Ströme, Stromzähler (momentan nur im Ereignis-Log)
* Firmware-Aktualisierung über Web-Oberfläche möglich

# Safety first
Die Hauptplatine der Wallbox enthält zwei Mikroprozessoren mit den folgenden Aufgaben:

**GD32F103 (GD)**
* Kommunikation mit dem Auto
* Überstromschutz
* Fehlerstromschutz
* Erdungsschutz
* Überspannungsschutz
* Über-/Unterspannungsschutz
* Über-/Unterfrequenzschutz
* Über-/Untertemperaturschutz
* Messung von Spannungen, Strömen und Energie
* Potentialfreier Relais-Kontakt
* CAN-Schnittstelle

**ESP32 WROVER**
* WiFi-Kommunikation
* Start und Stopp des Ladevorgangs
* Kontrolle der maximalen Ladeleistung
* Micro-SD-Karten-Steckplatz
* RS485-Schnittstelle

Zusätzlich gibt es eine **Aufsteckplatine** mit folgenden Funktionen:
* RFID-Kartenleser
* LED-Statusanzeige

<img src="https://github.com/bs-github/esp32-firmware/blob/warp_on_other_hardware/software/ENplus/img/ENplus_Wallbox_Schaltplan.png" alt="Schaltplan"/>

Der GD-Chip kommuniziert mit dem ESP32 und der Aufsteckplatine über getrennte serielle UART-Verbindungen. Wenn eine Micro-SD-Karte eingesteckt ist, speichert die Original-Firmware darauf Log-Files. Die CAN-Schnittstelle und die RS485-Schnittstelle werden von der Firmware derzeit nicht verwendet.

Beide Mikroprozessoren haben ihre eigene Firmware. Dieses Projekt ersetzt nur die ESP32-Firmware. Alle sicherheitsrelevanten Funktionen, für die der GD-Chip zuständig ist, bleiben erhalten.

# Vorsicht ist die Mutter der Porzellankiste
Zunächst ein unvermeidlicher Hinweis:
>Wir übernehmen keine Verantwortung für Probleme, die beim Austausch der Firmware entstehen. Das Arbeiten an der geöffneten Wallbox geschieht auf eigene Gefahr! Die Bauteile im linken und unteren Bereich führen Netzspannung! Nicht berühren - Lebensgefahr! Falsch hergestellte Verbindungen können die Wallbox oder Ihren Computer beschädigen.

Sie können bei ausgeschalteter Wallbox die Aufsteckplatine mit der LED-Leiste und dem RFID-Kartenleser abziehen, um besser an die Steckverbinder zu kommen. Die Wallbox funktioniert auch bei abgezogener Platine.

Es ist immer eine gute Idee, zuerst die Original-Firmware auszulesen und als Datei zu speichern, um einen sicheren Weg zurück zu haben.

Beim GD-Chip ist das optional und nur nötig, wenn Sie auch diesen Chip flashen wollen. Dazu reicht ein günstiger ST-Link V2 Mini STM32 USB-Programmier-Stick in Verbindung mit dem [STM32 ST-LINK Utility](https://www.st.com/en/development-tools/stsw-link004.html).
1. Verbinden Sie die Pins GND, SWCLK und SWDIO des Programmier-Sticks mit GND, JTCK bzw. JTMS auf der Wallbox-Hauptplatine.
2. Verbinden Sie den Programmier-Stick mit dem PC, schalten Sie die Wallbox ein und starten Sie auf dem PC das STM32 ST-LINK Utility.
3. Stellen Sie folgendes ein: Address 0x8000000, Size 0x80000, Data Width 32 bits.
4. Wählen Sie "Connect to the target", lesen Sie den Inhalt aus und speichern Sie ihn als Datei.

Zum Auslesen und Programmieren des ESP32 benötigen Sie einen USB-Seriell-Adapter für 3,3-Volt-Signale wie den FTDI 232 Adapter und [esptool](https://github.com/espressif/esptool/releases). Es gibt massenweise Anleitungen dazu im Internet. Mit der Python-Kommandozeilenversion 3.1 von esptool können Sie wie folgt vorgehen:
1. Verbinden Sie GND, TxD, RxD des USB-Seriell-Adapters mit GND, RXD0, TXD0 der Wallbox-Hauptplatine. Achten Sie darauf, dass TxD mit RXD0 und RxD mit TXD0 verbunden ist und dass der Adapter auf 3,3 Volt eingestellt ist.
2. Verbinden Sie GPIO0 mit GND, um den ESP32 beim nächsten Start in den Programmiermodus zu versetzen.
3. Schließen Sie den Adapter per USB an Ihren PC an und schalten Sie die Wallbox ein.
4. Öffnen Sie die Eingabeaufforderung und führen Sie folgenden Befehl aus: `esptool.py --baud 460800 --port COM3 read_flash 0x0 0x800000 ESP-backup-8MB.bin`
> Wenn esptool keine Verbindung herstellen kann, überprüfen Sie die Nummer des USB-Ports und drücken Sie die Reset-Taste SW1 auf der Wallbox-Hauptplatine.
Der Flash-Inhalt sollte in einer Datei namens ESP-backup-8MB.bin gespeichert werden.

# Flashen der alternativen Firmware
1. Um die WARP-Firmware zu flashen, lassen Sie nach dem Auslesen des ESP32 die Verbindung bestehen und löschen zunächst den Flash-Inhalt: `esptool.py --chip esp32 erase_flash`
2. Dann laden Sie die neueste ESP32-Firmware ([warp8enplus_firmware_1_2_99](https://github.com/bs-github/esp32-firmware/releases/download/warp8enplus-1.2.99/warp8enplus_firmware_1_2_99_621b9375_merged.bin)) herunter und flashen Sie diese: 
`esptool.py --chip esp32 --port COM3 write_flash -z --flash_size detect 0x1000 warp8enplus_firmware_1_2_99_621b9375_merged.bin`
3. Trennen Sie die Verbindung zwischen GPIO0 und GND und drücken Sie die Reset-Taste SW1 auf der Wallbox-Hauptplatine oder schalten Sie die Wallbox aus und wieder ein, um die alternative Firmware zu starten.
4. Verbinden Sie sich mit dem neuen WiFi-Netzwerk **warp8enplus-** der Wallbox und öffnen Sie http://10.0.0.1 in einem Webbrowser zum Testen oder Konfigurieren der Einstellungen. Die Konfiguration der WLAN-Verbindung finden Sie im Menü.

Das war's.

<img src="https://github.com/bs-github/esp32-firmware/blob/warp_on_other_hardware/software/ENplus/img/ENplus ESP32 flash.jpg" alt="How to connect the serial adapter to flash the ESP32" width="47%"/>
<img src="https://github.com/bs-github/esp32-firmware/blob/warp_on_other_hardware/software/ENplus/img/ENplus ESP32 flash 1.jpg" alt="flash ESP32 detail 1" width="25%"/>
<img src="https://github.com/bs-github/esp32-firmware/blob/warp_on_other_hardware/software/ENplus/img/ENplus ESP32 flash 2.jpg" alt="flash ESP32 detail 2" width="25%"/>

# Von nun an _over the air_
Auf neuere Versionen können Sie ab jetzt direkt via WiFi/OTA in der WARP-Firmware aktualisieren. 

Achten Sie darauf, dass Sie nur Versionen aus dem Zweig _WARP for other Hardware_ verwenden.

Falls die Wallbox einmal wegen Fehlkonfiguration nicht mehr korrekt funktionieren sollte, können Sie die gesamte Konfiguration auf den Auslieferungszustand zurücksetzen, indem Sie den Taster SW2 auf der Wallbox-Hauptplatine mehr als 10 Sekunden lang gedrückt halten. Die Bedienoberfläche ist dann wieder - wie direkt nach dem Flashen - über den Access Point erreichbar.

# Unterstützte GD-Firmwares
Je nachdem, wann und wo Sie Ihre Wallbox gekauft haben, kann auch der GD-Chip unterschiedliche Firmware-Versionen enthalten. Getestet haben wir 
* 1.0.1435
* 1.1.212
* 1.1.258
* 1.1.538
* 1.1.805
* 1.1.812

Auf den ersten Blick waren keine Funktionsunterschiede erkennbar. Einzig die Version 1.1.212 verhält sich speziell. Hier funktioniert der RFID-Kartenleser nicht. Außerdem ist die maximale Stromstärke zwar in Schritten von 1 Ampere einstellbar, in der Praxis werden aber nur 8, 10, 13 und 16 Ampere genutzt. Dafür bleibt die Wallbox auch nachdem die Batterie voll geladen ist in Bereitschaft, so dass auch Stunden später z.B. die Vorklimatisierung des Autos gestartet werden kann und die Wallbox den Strom dafür liefert. Die anderen Versionen schalten nach dem Ende des Ladevorgangs ab.
Umschalten von 3 Phasen auf eine Phase lässt die Hardware generell nicht zu.

Wir sind zuversichtlich, dass unsere alternative ESP32-Firmware auch mit anderen GD-Firmware-Versionen funktioniert.
Welche Version vorhanden ist, zeigt das Ereignis-Log, das Sie in der WARP-Oberfläche unter System ansehen können. Suchen Sie kurz nach dem Einschalten nach `fw:`. Sollte Ihre Wallbox eine noch nicht getestete Version haben, wären wir über Feedback mit Angabe der Versionsnummer dankbar.

Bei Bedarf könnte unsere ESP32-Firmware den GD-Chip sogar direkt mit einer unterstützten Version flashen. Die entsprechenden Funktionen sind bereits enthalten, wegen rechtlicher Unwägbarkeiten liefern wir aber die nötigen Firmware-Daten nicht mit.

# Der Weg zurück
Sollten Sie zu der ursprünglichen ESP32-Firmware zurückkehren wollen, gehen Sie wie folgt vor:
1. Verbinden Sie den USB-Seriell-Adapter wie oben beschrieben und GPIO0 mit GND, um den ESP32 beim nächsten Start in den Programmiermodus zu bringen.
2. Löschen Sie den vorhandenen Inhalt: `esptool.py --chip esp32 erase_flash`
3. Flashen Sie die gespeicherte Firmware: `esptool.py --chip esp32 --port COM3 write_flash -z --flash_size detect 0x0 ESP-backup-8MB.bin`
4. Trennen Sie die Verbindung zwischen GPIO0 und GND und drücken Sie die Reset-Taste SW1 auf der Wallbox-Hauptplatine oder schalten Sie die Wallbox aus und wieder ein, um die ursprüngliche Firmware zu starten.

Anschließend müssen Sie die Wallbox mit der App wieder mit Ihrem Netzwerk verbinden.

# Bekannte Probleme
Da es sich um eine Beta-Version handelt, sind eine Reihe von Funktionen noch nicht implementiert oder führen zu seltsamen Effekten. Einige dieser Probleme sind:
* Die Systemzeit wird auf ein Datum in der Vergangenheit gesetzt.
* Der zusätzliche Access Point kann derzeit nicht abgeschaltet werden.
* Die Messwerte (Spannungen, Ladeströme, geladene kWh) werden bisher nur im Ereignis-Log angezeigt.
* RFID-Handling ist nur testweise implementiert. Derzeit kann jede RFID-Karte zum Starten oder Stoppen des Ladevorgangs verwendet werden.
* DNS funktioniert nicht. Verwenden Sie vorerst IP-Adressen.
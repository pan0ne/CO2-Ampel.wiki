# Vorbereiten eines ESP32 / ESP8266 Mikrocontrollers
**(ESP32 - Heltec LoRa WiFi v2) für die Anwendung als CO2 Ampel**

## Part 1 (Vorbereitung)

1. Arduino IDE installieren
2. Boardmanager hinzufügen
3. Libraries nachinstallieren
4. Der Code
5. ESP32 Mikrocontroller flashen

## Arduino IDE installieren

Die Arduino IDE ist eine Software für die Programmierung von Mikrocontrollern. Für die C02 Ampel wurde die Version 1.8.13 verwendet.
Die Software kann hier heruntergeladen werden: [Arduino IDE](https://www.arduino.cc/en/software)

## Boardmanager hinzufügen
Die IDE kennt in der Grundinstallation nicht alle Mikrocontroller. Deshalb wird der HelTec ESP32 Mikrocontroller als zusätzliches Gerät/Board über die Arduino Boardverwaltung hinzugefügt. Unter Datei -> Voreinstellungen sollten folgende Boardpakete hinzugefügt werden:

`http://arduino.esp8266.com/stable/package_esp8266com_index.json
https://dl.espressif.com/dl/package_esp32_index.json
https://resource.heltec.cn/download/package_heltec_esp32_index.json`
(Eine Zeile pro Eintrag)

Danach sollte unter "Werkzeuge -> Board" der Name des in diesem Projekt verwendeten Mikrocontrollers "WiFi LoRa32(V2)" zu finden sein. Wird dieses Board ausgewählt, sollte in den Boardeinstellungen der Punkt "LoRaWAN Region: "REGION_EU868" zu finden sein. Wenn nicht, dann ist es nicht das Board, welches in diesem Projekt verwendet wird.

![Board Arduino IDE 1.8.13](https://github.com/pan0ne/CO2-Ampel/blob/main/CO2%20Ampel%20Boardverwaltung.png)

## Libraries nachinstallieren

Für die CO2 Ampel müssen noch folgende Libraries dazu installiert werden, damit sich der Sketch kompilieren lässt.
Dazu wird die Bibliotheksverwaltung unter "Sketch -> Bibliothek einbinden -> Bibliothek verwalten" geöffnet. Danach können die einzelnen Libraries über folgende Begriffe gesucht werden:

* "TTN_ESP32" https://github.com/rgot-org/TheThingsNetwork_esp32
* "Adfruit NeoPixel" https://github.com/adafruit/Adafruit_NeoPixel
* "HelTec" https://github.com/HelTecAutomation/Heltec_ESP32
* "MHZ19" https://github.com/tobiasschuerg/MH-Z-CO2-Sensors
* "Adafruit_BME680" und "Adafruit_Sensors"
* "ESP SoftwareSerial" https://github.com/plerup/espsoftwareserial/

Nach der Installation der Libraries werden das Sketch "_CO2-Ampel.ino_" und die C Datei "_images.h_" heruntergeladen und in einem eigenen Verzeichnis gespeichert. In der Arduino IDE wird das Sketch nun über "Datei -> öffnen" geladen. Die Arduinosoftware fragt beim ersten Start, ob ein separater Ordner im Sketchbook, das Verzeichnis aller Programmierscripte, angelegt werden soll. Ja, soll!

Weiterführende Infos zum Installieren von Bibliotheken: [Make Anleitung: Arduino Bibliotheken / Libraries](https://www.heise.de/make/artikel/Arduino-Bibliotheken-einbinden-und-verwalten-3643786.html)

## Der Code

PNG Converter für OLED icons : http://www.majer.ch/lcd/adf_bitmap.php


## Part 2 (Verkabelung und Test)

**Wiring/Verkabelung:**

| BME680 | Heltec | ESP8266|
| ------ | ------ |-------|
| 3,3V | 3,3V | 3,3V |
| GND | GND | GND |
| SDA | 22 | D2 |
| SCL | 21 | D1 |

| MH-Z19B | Heltec | ESP8266
| ------ | ------ |-------|
| 5V | 5V | Vin
| GND | GND | GND|
| TX | RX PIN | RX Pin
| RX | TX PIN | TX Pin

| Neopixel WS2812 | Heltec | ESP8266
| ------ | ------ |------ |
| GND | GND | GND |
| Din | 25 | D8 |
| 3,3V | 3,3V | 3,3V|

**Kabelfarben:**

- 5V / GND = rot/schwarz
- 3.3V / GND = weiß/schwarz
- i2c sda = blau
- i2c sck = grün
- Seriell RX Sensor zu TX PIN MCU = orange
- Seriell TX Sensor zu RX PIN MCU = gelb
- Neopixel = lila

**Fritzing für ESP32 (Heltec Wifi LoRa v2)**

![CO2-Ampel_Schema](images/CO2Ampel_WiringDiagram.png)

**Fritzing für ESP8266 (Amica NodeMCU v2)**

![CO2-Ampel_ESP8266_Schema](images/Schema_ESP8266.jpeg)




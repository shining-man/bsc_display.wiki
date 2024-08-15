# Flashen des auf dem Display aufgelöteten ESP32-Moduls
* Für die Erstinbetriebnahme müssen vier Dateien manuell geflasht werden.<br>
Die aktuellen Release-Dateien findet man [hier](https://github.com/shining-man/bsc_display/releases).<br>

Das Display verfügt hierzu über einen direkten USB-C Anschluss.<br>
Als Baudrate können Sie 921600baud verwenden. Wenn dies zu Problemen führt, kann diese auch auf 230400baud herab gesetzt werden.<br>
Bitte löschen Sie den aktuellen Speicher des Moduls vor der Programmierung mit Hilfe der folgenden Tools.

## Flash-Möglichkeiten

### Nutzen des Hersteller-Download-Tools (only Windows)
* Die Software zum Flashen (Flash Download Tools) kann von der Hersteller-Webseite des ESP32 bezogen werden.<br>
Link: https://www.espressif.com/en/support/download/other-tools
  * Die Einstellungen in dem Download-Tool wie in den folgenden Screenshot zu sehen vornehmen:<br>
![bsc](https://github.com/shining-man/bsc_fw/blob/main/doc/ESP32_DOWNLOAD_TOOL_01.png?raw=true)<br>
![bsc](https://github.com/shining-man/bsc_fw/blob/main/doc/ESP32_DOWNLOAD_TOOL_02.png?raw=true)
  * Den Upload-Vorgang mit einem Klick auf "Start" starten

## Flashen mit dem esptool (Linux, Windows) inkl. zuvorigen Löschen
`esptool.py  --port /dev/ttyUSB0 --chip auto write_flash -e -ff 80m -fm dio 0x01000 bootloader.bin 0x08000 partitions.bin  0x0e000 boot_app0.bin 0x10000 firmware.bin`

## Flashen über den Browser
Bei Verwendung eines Chrome Browsers kann auch das durch Adafruit zu Verfügung gestelltes [Online-Tool](https://adafruit.github.io/Adafruit_WebSerial_ESPTool/) zum Flashen verwendet werden.<br>
<br>
Nach erfolgreicher Verbindung zu dem Controller können die 4 Dateien der aktuellen Firmware mit den passenden Zieladressen geflashed werden: 

* bootloader.bin - 0x1000
* partitions.bin - 0x8000
* boot_app0.bin - 0xe000
* firmware.bin - 0x10000

## Beta-Versionen
Wenn Sie eine Beta-Version testen möchten, können Sie die jeweilige "firmware.bin" zusammen mit den drei weiteren Dateien aus dem Release hierzu verwenden.<br>
Das Flash Prozedere bleibt hierbei unverändert.
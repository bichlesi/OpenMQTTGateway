# Fork bichlesi/OpenMQTTGateway

Fork für das Gateway „OMG_heltec_rtl_433_ESP“ (Heltec WiFi LoRa 32 V2,
rtl_433, 868,3 MHz, Bresser-Wetterstation). Basis: Tag `v1.7.0`
(Branch `basis-v1.7.0`), Änderungen per Pull Request gegen diesen Branch.

## Änderungen

* **Stärksten Zugangspunkt wählen** (`main/main.ino`,
  `wifi_prefer_strongest_ap()`): Das ESP32 sucht standardmäßig die Kanäle
  aufwärts ab und nimmt den ersten Zugangspunkt mit passender SSID. Im
  Mesh (Fritzbox + Repeater) blieb das Gateway am 15.11.2026 mit −90 dB am
  KinoRepeater (Kanal 6) hängen statt am Zugangspunkt mit −37 dB auf Kanal
  11; Folge: ständige Abbrüche und Neustarts. Jetzt: Suche über alle
  Kanäle, Verbindung zum stärksten Signal; gilt für `WiFi.begin()` mit
  und ohne Zugangsdaten und für das automatische Wiederverbinden.
* **Version** `v1.7.0-bichlesi.N` (Build-Flag `OMG_VERSION` in
  `env:heltec-rtl_433-fsk`; ohne setzt ein lokaler Build „version_tag“).
  Achtung: Das Update-Angebot in Home Assistant („Firmware update“) holt
  die offizielle Version von 1technophile und würde diese Änderungen
  überschreiben. Nur aus diesem Fork aktualisieren.
* **868,3 MHz** als Standard in `env:heltec-rtl_433-fsk` (das Gateway läuft
  so; gespeicherte RF-Einstellungen haben ohnehin Vorrang).
* **Ersatz-Gateway Lilygo T3 v1.6.1** (868/915 MHz, SX1276, Board
  `ttgo-lora32-v21`, DIO2 an GPIO32): `env:lilygo-rtl_433-fsk` mit denselben
  Einstellungen wie das Heltec (868,3 MHz, gleiche Version) und **demselben
  Gateway-Namen** `OMG_heltec_rtl_433_ESP`. Damit bleiben MQTT-Topics und
  Home-Assistant-Entitäten beim Tausch gleich. Der Name ist zugleich die
  MQTT-Client-ID: **nie beide Geräte gleichzeitig einschalten**, sonst
  werfen sie sich gegenseitig vom Broker.

## Bauen und aufspielen

```sh
pip install platformio      # seit Python 3.14: venv ~/Software/platformio-py314
pio run -e heltec-rtl_433-fsk
pio run -e lilygo-rtl_433-fsk   # Ersatz-Gateway
# OTA (Gateway-Passwort = "gateway password" aus dem Einrichtungsportal):
python ~/.platformio/packages/framework-arduinoespressif32/tools/espota.py \
  -i 192.168.2.97 -p 8266 -a <passwort> -f .pio/build/heltec-rtl_433-fsk/firmware.bin
```

Alternativ über die Web-Oberfläche des Gateways (Firmware-Upload).
Einstellungen (WLAN, MQTT, RF) bleiben beim Update erhalten.

## Ersatz einsetzen (Lilygo T3 statt Heltec)

Erstes Aufspielen über USB (das T3 hat einen USB-Seriell-Wandler):

```sh
pio run -e lilygo-rtl_433-fsk -t erase    # nur beim ersten Mal: alte Einstellungen löschen
pio run -e lilygo-rtl_433-fsk -t upload
```

Einrichten und Tausch (immer zusammen, weil das T3 sich mit dem Namen
des Heltec am Broker anmeldet):

1. Heltec vom Strom trennen.
2. T3 einschalten. Ohne gespeicherte Zugangsdaten öffnet es das WLAN
   `OMG_heltec_rtl_433_ESP` (ohne Passwort, 240 s). Im Portal eintragen:
   WLAN, MQTT-Server/-Port/-Benutzer/-Passwort wie beim Heltec,
   Gateway-Name `OMG_heltec_rtl_433_ESP`, Gateway-Passwort (wie beim
   Heltec, für OTA und Web-Oberfläche).
3. Prüfen in Home Assistant: `binary_sensor.omg_heltec_rtl_433_esp_sys_connectivity`
   an, `sensor.omg_heltec_rtl_433_esp_sys_ip` = neue Adresse, und die
   Bresser-Sensoren (Wohnzimmer, Keller, Wetterstation) bekommen neue Werte
   (`last_reported`).
4. Als Ersatzteil: T3 aus, Heltec wieder an. Die Einstellungen bleiben im
   T3 gespeichert; im Ernstfall genügt Heltec ab, T3 an.

Das Display zeigt wie beim Heltec die empfangenen Sensoren.

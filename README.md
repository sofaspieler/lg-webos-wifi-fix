# LG webOS TV: WLAN-Abrisse diagnostizieren und beheben

Feldnotizen von einem gerooteten LG OLED77C22LB (webOS 22, SDK 11.2, Firmware 43.21.74) mit
Homebrew Channel. Werte wie IP-Adressen, SSIDs und BSSIDs sind für die Veröffentlichung durch
Platzhalter ersetzt.

## Befund

- Im `wpa_supplicant`-Log (`/var/log/legacy-log` + `.0.gz` … `.4.gz`, ca. 24 h) 11 Trennungen:
  8× `reason=3 locally_generated=1` (der TV kündigt selbst), 2× `reason=8`.
- Drei connman-Profile, alle `Favorite=true, AutoConnect=true`: zwei Band-SSIDs plus eine
  Alt-SSID. Zusätzlich sendet ein Repeater dieselben SSIDs mit eigenen BSSIDs.
- Am 13.12. zwischen 23:12 und 23:14 wechselte der TV fünfmal in zwei Minuten zwischen
  Router-5-GHz, Repeater-5-GHz, Router-2,4-GHz und der Alt-SSID (30–40 s Ausfall).
- Signalstärken: 2,4 GHz Router −56 dBm, 5 GHz Router −68 dBm, Repeater −66/−72 dBm.
- Wi-Fi Direct (`p2p0`) aktives `remain_on_channel` alle 10 s durch den Screen-Share-Listener.
- Die Trennungen beim Aufwachen aus dem Standby (USB-Root-Hub-Reset, MT7663-USB-WLAN re-probt)
  sind normal und kein Abriss im Betrieb.

## Fix

1. **Nur ein 5-GHz-Profil behalten.** connman stoppen, die unerwünschten Profilverzeichnisse
   `/var/lib/connman/wifi_*_<ssidhex>_managed_psk_<bssid>` löschen (hier die 2,4-GHz- und
   Alt-SSID-Profile), connman starten. Das 5-GHz-Profil des Routers bleibt erhalten.
   Da der SSH-Zugang über WLAN läuft, das Ganze als detachtes Skript (`setsid ... &`) ausführen.
2. **Screen Share / Wi-Fi-Direct-Listen aus.** `P2PListen=true` in `/var/lib/connman/settings`
   per `sed` zu ändern und connman neu zu starten reicht nicht (connman setzt es wieder auf
   `true`). Wirksam ist:

   ```sh
   luna-send -n 1 -f luna://com.webos.service.wifi/p2p/setstate '{"listenState":"disabled"}'
   luna-send -n 1 -f luna://com.webos.service.wifi/p2p/getstate '{}'   # listenState: disabled
   ```

   connman schreibt dabei `P2PListen=false` selbst zurück in die settings-Datei.
   `systemctl stop miracast.service` allein stoppt das Listen nicht; `systemctl disable`
   scheitert an `/etc` (`Read-only file system`). Für Neustart-Persistenz ein ausführbares
   Skript mit Retry-Schleife unter `/var/lib/webosbrew/init.d/` ablegen (`startup.sh` ruft dort
   `run-parts`). Beispiel:

   ```sh
   #!/bin/sh
   (
   for i in 1 2 3 4 5 6 7 8 9 10 11 12; do
     sleep 5
     out=$(luna-send -n 1 -f luna://com.webos.service.wifi/p2p/setstate '{"listenState":"disabled"}' 2>/dev/null)
     echo "$out" | grep -q '"returnValue":true' && break
   done
   ) </dev/null >/dev/null 2>&1 &
   ```

3. **Router-seitig** die überflüssigen SSID-Namen abschalten, damit der TV keine Ausweichoption
   hat. 5 GHz fest auf einem Nicht-DFS-Kanal (hier Kanal 48), 2,4 GHz auf Kanal 6; automatische
   Kanalwahl aus.

## Verifikation

```sh
iw dev wlan0 link
# SSID: WiFi-Fritz-5GHz, freq 5240.0, signal -69 dBm, tx bitrate 520 Mbit/s

ls -d /var/lib/connman/wifi_20*    # nur noch das 5-GHz-Profil
grep P2PListen /var/lib/connman/settings   # P2PListen=false
luna-send -n 1 -f luna://com.webos.service.wifi/p2p/getstate '{}'
grep -ac remain_on_channel /var/log/legacy-log   # Zähler darf nicht mehr steigen
```

Nach dem Fix: nur ein WLAN-Profil, `listenState: disabled`, `remain_on_channel` beendet
(letzter Eintrag 22:09:53), Wiedergabe auf 5 GHz mit ~520 Mbit/s.

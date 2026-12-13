# Mochi · Firmware-Updates

Hier findest du die signierte Firmware für Mochi auf dem Waveshare ESP32-S3-Touch-LCD-1.28. Die Firmware enthält das Windows-Setup für die Mochi Bridge.

**[Zur aktuellen Firmware](https://github.com/Gruselfusel/mochi/releases/latest)** · [Alle Versionen](https://github.com/Gruselfusel/mochi/releases)

## Mit der Windows-Bridge

Ab Version 0.7.7 prüft die gekoppelte Bridge beim Start und anschließend jede Stunde, ob es eine neue stabile Firmware gibt. Aktiviere **Mit Windows starten**, damit die Prüfung bei der Anmeldung beginnt. Mochi und der PC müssen für die Installation im selben Heimnetz erreichbar sein.

- **Benachrichtigung** · Öffne die Windows-Meldung und wähle **Jetzt installieren**. Die Bridge lädt das Update und spielt es per WLAN auf Mochi.
- **Automatische Installation** · Aktiviere **Mochi automatisch aktualisieren**. Die Bridge übernimmt das Update auch im minimierten Fenster. Die Windows-App hat einen eigenen Schalter **Bridge automatisch aktualisieren**.
- **Sofort prüfen** · Mit **Updates suchen** kannst du jederzeit selbst nachsehen.

## Erstes Update mit einer älteren Bridge

1. Lade unter **Assets** die Datei mit der Endung `.mochi` herunter. Die von GitHub erzeugten Quellcode-Archive enthalten keine Firmware.
2. Öffne [Mochis Werkstatt](https://mochi.local) oder die IP-Adresse deines Mochi und wähle **Mochis System → Firmware**. Alternativ nutze die Dateiauswahl in deiner gekoppelten Bridge.
3. Wähle die heruntergeladene Datei aus und starte das Update. Lass Mochi bis zum Abschluss und Neustart am Strom.
4. Aktualisiere anschließend die Bridge über **Updates suchen** oder lade das Windows-Setup in der Werkstatt unter **Live-Dienste** herunter.

Mochi prüft die Signatur und akzeptiert nur eine neuere Firmware. WLAN, Kopplung und Einstellungen bleiben beim regulären WLAN-Update erhalten.

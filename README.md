# Mochi · Firmware-Updates

Hier findest du die signierte Firmware für Mochi auf dem Waveshare ESP32-S3-Touch-LCD-1.28. Die Firmware enthält das Windows-Setup für die Mochi Bridge.

**[Zur aktuellen Firmware](https://github.com/Gruselfusel/mochi/releases/latest)** · [Alle Versionen](https://github.com/Gruselfusel/mochi/releases)

## Mit der Windows-Bridge

Ab Version 0.7.7 prüft die gekoppelte Bridge beim Start und anschließend stündlich, ob eine neue stabile Firmware verfügbar ist. Mit **Updates suchen** kannst du die Prüfung jederzeit selbst starten. Lass Mochi am Strom und verbinde PC und Mochi mit demselben Heimnetz.

**Ab Bridge 0.7.8 sind automatische Updates bei der Ersteinrichtung eingeschaltet.** Bei bestehenden Kopplungen bleiben die gespeicherten Schalterstellungen erhalten. Du findest sie in der Übersicht unter **Updates**.

- **Mit Windows starten** öffnet die Bridge bei der Anmeldung minimiert.
- **Mochi automatisch aktualisieren** lädt neue signierte Firmware von GitHub und installiert sie per WLAN ohne weitere Bestätigung. Wenn der Schalter aus ist, kannst du die Windows-Benachrichtigung öffnen und **Jetzt installieren** wählen.
- **Bridge automatisch aktualisieren** installiert die neue Windows-App vom gekoppelten Mochi, sobald die Bridge minimiert ist. Die App startet anschließend im Hintergrund neu.

Die flüssigere Ladeanimation aus Firmware 0.8.11 erscheint beim nächsten WLAN-Update, das von dieser oder einer neueren Version aus startet. Während einer WLAN-Pause bewegen sich Mochi und die Sterne weiter. Der Ring hält beim letzten bestätigten Schreibstand an. Für eine ruhige Anzeige aktiviere **Bewegung reduzieren** in der Werkstatt.

## Erstes Update mit einer älteren Bridge

1. Lade unter **Assets** die Datei mit der Endung `.mochi` herunter. Die von GitHub erzeugten Quellcode-Archive enthalten keine Firmware.
2. Öffne [Mochis Werkstatt](https://mochi.local) oder die IP-Adresse deines Mochi und wähle **Mochis System → Firmware**. Alternativ nutze die Dateiauswahl in deiner gekoppelten Bridge.
3. Wähle die heruntergeladene Datei aus und starte das Update. Lass Mochi bis zum Abschluss und Neustart am Strom.
4. Aktualisiere anschließend die Bridge über **Updates suchen** oder lade das Windows-Setup in der Werkstatt unter **Live-Dienste** herunter.

Mochi prüft die Signatur und akzeptiert nur eine neuere Firmware. WLAN, Kopplung und Einstellungen bleiben beim regulären WLAN-Update erhalten.

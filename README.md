# Libre 3 → Juggluco (iPhone) → Libre 3 Kerfstok (Garmin fēnix 6)

Laufenden Libre-3-Sensor ohne Sensorwechsel von der Abbott-App in Juggluco übernehmen und Werte direkt auf der Uhr anzeigen. Dauer: ca. 1 h + 1–2 h Beobachtung.

> **Sicherheit**
> - Juggluco für iOS ist Beta (nur TestFlight), kein Medizinprodukt. Nicht als einzige Überwachung verlassen.
> - Nach dem Wechsel warnt die Abbott-App nicht mehr – Alarme nur noch von Juggluco/Uhr.
> - Blutzuckermessgerät bereithalten. Wechsel tagsüber bei stabilen Werten.

## Ablauf

```mermaid
flowchart TD
    A[A · Vorbereitung<br/>Abbott-App + LibreView prüfen] --> A1{Übernahme möglich?}
    A1 -- nein --> X[Abbrechen<br/>ab nächstem Sensor]
    A1 -- ja --> B[B · Juggluco installieren]
    B --> C1[C1 · Account-ID holen]
    C1 --> C1Q{Account-ID ≠ 0?}
    C1Q -- nein, warten --> C1
    C1Q -- ja --> C2[C2 · Abbott-App trennen]
    C2 --> C3[C3 · Sensor scannen]
    C3 --> C3Q{Werte jede Minute?}
    C3Q -- nein --> T[Troubleshooting] --> C3
    C3Q -- ja --> D[D · Libre 3 Kerfstok einrichten]
    D --> E[E · Alarme + Test]
```

## Checkliste

- [ ] iPhone mit NFC, Bluetooth an
- [ ] Sensor mit App **„FreeStyle Libre 3“** gestartet (nicht „Libre by Abbott“, nicht Lesegerät)
- [ ] Abbott-App war **beim Sensorstart** schon mit LibreView angemeldet
- [ ] LibreView E-Mail + Passwort
- [ ] Garmin Connect (Uhr gekoppelt) + **Connect IQ** App installiert
- [ ] Uhr + iPhone ≥ 50 % Akku

## A · Vorbereitung

1. Abbott-App muss „FreeStyle Libre 3“ heißen.
2. Abbott-App → Konto / Verbundene Apps: LibreView-Konto eingetragen?
   Nachträgliche Anmeldung nach Sensorstart reicht **nicht** → dann erst mit nächstem Sensor.
3. Login auf [libreview.com](https://www.libreview.com) testen.
4. Screenshot der Alarmgrenzen in der Abbott-App.

## B · Juggluco installieren

1. **TestFlight** aus dem App Store installieren.
2. Auf dem iPhone [juggluco.nl/Juggluco/iOSJuggluco.html](https://www.juggluco.nl/Juggluco/iOSJuggluco.html) öffnen → Einladungslink → **Accept** → **Install**.
3. Juggluco öffnen, erlauben: **Bluetooth**, **Mitteilungen** (inkl. kritische Hinweise).
4. iPhone-Einstellungen → Juggluco → **Hintergrundaktualisierung** an.

TestFlight-Builds laufen nach max. 90 Tagen ab → Updates sofort installieren.

## C · Sensor übernehmen

**C1 – Account-ID**

1. Juggluco: **linkes Menü → Settings → Exchange data → Libreview**
2. LibreView-Zugangsdaten eingeben (gleiches Konto wie Abbott-App).
3. **„Get Account ID“** → **„From Libreview“**
4. Bildschirm verlassen und neu öffnen: vor „Get Account ID“ muss eine Zahl **≠ 0** stehen. Sonst **nicht scannen**.
5. „Send to libreview“ vorerst **aus** (sonst doppelte Werte).

**C2 – Abbott-App trennen**

1. iPhone-Einstellungen → Datenschutz & Sicherheit → **Bluetooth** → **FreeStyle Libre 3** aus.
2. Abbott-App im App-Umschalter wegwischen. **Nicht löschen** (Rückweg).

**C3 – Scannen**

1. Juggluco im Vordergrund, iPhone-Oberkante auf den Sensor halten.
2. Fehler mit „Try again“ → erneut scannen.
3. Warten, meist ~3 min.

**C4 – Prüfen:** Wert jede Minute, passt zur Fingermessung, läuft bei gesperrtem iPhone weiter. Erst dann weiter.

## D · Libre 3 Kerfstok einrichten

1. Connect IQ App → **„Libre 3 Kerfstok“** (Entwickler _jka) → Installieren → Uhr synchronisieren.
2. App auf der Uhr **starten**.
3. Juggluco: **linkes Menü → Watch → Kerfstok Status** → Uhr wählen → **„Active“** + **„Glucose“** anhaken.
4. **„Direct sensor-watch connection (Libre3)“** → **„watch“** wählen.
5. Warten (bis ~20 min), bis der erste Wert auf der Uhr erscheint. Status: „Garmin Status“ in Juggluco.

Hinweise:
- Uhr speichert 12 h Werte, braucht aber regelmäßig Kontakt zu Juggluco.
- Nach einem erneuten Scan in Juggluco (z. B. App-Wechsel, Verbindungsproblem) verbindet sich zuerst Juggluco wieder mit dem Sensor, erst danach die Uhr. Kommt nach ~20 min nichts: „Active“ aus/an.
- Fehlerbild „IQ!“ auf der Uhr = App abgestürzt → App auf der Uhr neu starten; tritt es wiederholt auf, Logs an den Entwickler.

## E · Alarme + Test

1. Juggluco: **linkes Menü → Alarms** (ggf. unter Settings): Niedrig/Hoch wie in Abbott-App, Signalverlust an. „minutes deactivated“ nicht 0.
2. Uhr: **Watch → Kerfstok Status → Config → Alarms**: Niedrig, Hoch, Signalverlust.
3. Tests:
   - [ ] Niedrig-Grenze kurz über aktuellen Wert → iPhone **und** Uhr alarmieren → zurückstellen
   - [ ] iPhone 30 min gesperrt → Werte laufen weiter
   - [ ] Fokus-/Schlafmodus → Alarm kommt trotzdem
   - [ ] iPhone im Flugmodus → Uhr zeigt weiter neue Werte
4. Optional: „Send to libreview“ wieder an (für Arzt/Diabetes-Team).

## Risiken

| Risiko | Gegenmaßnahme |
| --- | --- |
| Beta stürzt ab / iOS beendet App → keine Alarme | Signalverlust-Alarm; App nicht wegwischen; täglich öffnen |
| TestFlight-Build abgelaufen | Updates sofort installieren |
| Abbott-App verbindet sich wieder | Bluetooth-Recht der Abbott-App aus lassen |
| Account-ID 0 beim Scan | Erst scannen, wenn ≠ 0 |
| Datenlücke beim Wechsel | Juggluco holt 5-Min-Werte nach; Fingermessung |
| Doppelte Werte in LibreView | Upload nur aus einer App |
| Höherer Akkuverbrauch | Erste Tage beobachten |

## Troubleshooting

| Problem | Lösung |
| --- | --- |
| Account-ID bleibt 0 | Screen neu öffnen, warten, Login prüfen |
| Nach 10 min kein Wert | Bluetooth aus/an; Abbott-App getrennt?; iPhone neu starten |
| Werte nur bei offener App | Hintergrundaktualisierung an |
| Uhr ohne Wert | App auf Uhr gestartet? „Active“/„Glucose“ an? „Garmin Status“ prüfen |
| Nichts hilft | Logs: **Settings → Logging**, an Entwickler (juggluco.nl) |

## Rückweg zur Abbott-App

1. Juggluco: Sensor beenden oder Bluetooth-Recht entziehen.
2. Bluetooth-Recht für FreeStyle Libre 3 wieder an.
3. Abbott-App: **Sensor starten** → Sensor scannen.

Jeder App-Wechsel braucht einen neuen Scan.

## Quellen

- [Juggluco](https://www.juggluco.nl/Juggluco/index.html) · [iOS](https://www.juggluco.nl/Juggluco/iOSJuggluco.html) · [Libre 3](https://www.juggluco.nl/Juggluco/libre3/) · [LibreView](https://www.juggluco.nl/Jugglucohelp/libreview.html) · [FAQ](https://www.juggluco.nl/Juggluco/faq.html)
- [Libre 3 Kerfstok (Connect IQ)](https://apps.garmin.com/apps/44d1b2ed-bb3d-4b14-a6cf-e52544207f6c)

Stand: 22.12.2026

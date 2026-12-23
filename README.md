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

1. Aktuellen Wert in der Abbott-App notieren (Vergleich für C4).
2. iPhone-Einstellungen → **Datenschutz & Sicherheit → Bluetooth**.
3. **FreeStyle Libre 3** → Schalter **aus**.
4. In derselben Liste: **Juggluco** → Schalter **an** (prüfen!).
5. Einstellungen verlassen (nach oben wischen → Home-Bildschirm).
6. **Abbott-App öffnen und prüfen:** Sie muss melden, dass die Bluetooth-Berechtigung fehlt (z. B. „Bluetooth-Berechtigung erforderlich“ / „Signalverlust“), und darf keine neuen Werte mehr zeigen.
   - Zeigt sie weiter neue Werte → Schritt 3 prüfen, iPhone neu starten, erneut prüfen.
   - Fragt sie nach Bluetooth-Zugriff → **nicht erlauben**.
7. Abbott-App schließen: vom unteren Rand nach oben wischen und halten → App-Umschalter → Abbott-App nach oben wegwischen. **Nicht löschen** (Rückweg).

**C3 – Scannen**

1. **Juggluco öffnen** (über Home-Bildschirm, nicht aus den Einstellungen heraus).
2. Prüfen: Account-ID aus C1 noch ≠ 0 (linkes Menü → Settings → Exchange data → Libreview). Dann zurück zum Hauptbildschirm.
3. Scan starten: im Hauptbildschirm bzw. linken Menü **„Scan“** antippen (Bezeichnung je nach Version). Auf dem iPhone startet NFC **nur** über diese Funktion – iOS zeigt dann das Fenster **„Bereit zum Scannen“**.
4. **Jetzt erst** iPhone-**Oberkante** (dort sitzt die NFC-Antenne) flach auf den Sensor am Arm halten, ruhig halten bis Vibration/Häkchen (1–3 s). Hülle ggf. abnehmen.
5. Kommt das Fenster nicht oder läuft ab → Fenster schließen, Schritt 3 wiederholen.
6. Fehler mit „Try again“ → Schritt 3–4 wiederholen.
7. Nach erfolgreichem Scan: Juggluco **im Vordergrund lassen**, iPhone nicht sperren, in der Nähe des Sensors bleiben. Bluetooth-Kopplung dauert meist ~3 min (bis ~10 min).
8. Erster Wert erscheint im Juggluco-Hauptbildschirm.

**C4 – Prüfen** (erst dann weiter zu D)

1. Neue Werte jede Minute im Hauptbildschirm.
2. Wert passt zum notierten Abbott-Wert bzw. zur Fingermessung.
3. iPhone 10 min sperren → entsperren → Juggluco öffnen: Werte ohne Lücke weitergelaufen.
4. Abbott-App bleibt geschlossen (nicht öffnen – sonst evtl. Konflikt).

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
| Abbott-App zeigt nach C2 weiter Werte | BT-Schalter FreeStyle Libre 3 prüfen; iPhone neu starten |
| Kein „Bereit zum Scannen“-Fenster | Scan in Juggluco erneut antippen; Juggluco neu starten |
| Scan schlägt fehl | Oberkante mittig auf Sensor, ruhig halten, Hülle ab |
| Nach 10 min kein Wert | Bluetooth aus/an; Abbott-App getrennt?; iPhone neu starten |
| Werte nur bei offener App | Hintergrundaktualisierung an |
| Uhr ohne Wert | App auf Uhr gestartet? „Active“/„Glucose“ an? „Garmin Status“ prüfen |
| Nichts hilft | Logs: **Settings → Logging**, an Entwickler (juggluco.nl) |

## Rückweg zur Abbott-App

1. Kerfstok: „Active“ aus (Uhr trennt sich).
2. iPhone-Einstellungen → Datenschutz & Sicherheit → Bluetooth → **Juggluco aus**, **FreeStyle Libre 3 an**.
3. Juggluco im App-Umschalter wegwischen.
4. Abbott-App öffnen → **Sensor starten** / **Scannen** → iPhone-Oberkante auf Sensor.
5. Warten bis Werte in der Abbott-App kommen; Alarme dort prüfen.

Jeder App-Wechsel braucht einen neuen Scan.

## Quellen

- [Juggluco](https://www.juggluco.nl/Juggluco/index.html) · [iOS](https://www.juggluco.nl/Juggluco/iOSJuggluco.html) · [Libre 3](https://www.juggluco.nl/Juggluco/libre3/) · [LibreView](https://www.juggluco.nl/Jugglucohelp/libreview.html) · [FAQ](https://www.juggluco.nl/Juggluco/faq.html)
- [Libre 3 Kerfstok (Connect IQ)](https://apps.garmin.com/apps/44d1b2ed-bb3d-4b14-a6cf-e52544207f6c)

Stand: 23.12.2026

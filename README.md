# Libre 3 → Juggluco (iPhone) → Libre 3 Kerfstok (Garmin fēnix 6)

Laufenden Libre-3-Sensor ohne Sensorwechsel von der Abbott-App in Juggluco übernehmen und Werte direkt auf der Uhr anzeigen. Dauer: ca. 1 h + 1–2 h Beobachtung.

> **Sicherheit**
> - Juggluco für iOS ist Beta (nur TestFlight), kein Medizinprodukt. Nicht als einzige Überwachung verlassen.
> - Nach dem Wechsel warnt die Abbott-App nicht mehr – Alarme nur noch von Juggluco/Uhr.
> - Blutzuckermessgerät bereithalten. Wechsel tagsüber bei stabilen Werten.

> **Legende:** ¹ = Bezeichnung steht nicht in der Juggluco-Doku → am Gerät prüfen, ggf. ähnlich lautenden Eintrag wählen.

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
    C2 --> C2Q{Abbott-App meldet<br/>fehlende BT-Berechtigung?}
    C2Q -- nein --> C2
    C2Q -- ja --> C3[C3 · Sensor scannen]
    C3 --> C3Q{Werte jede Minute?}
    C3Q -- nein --> T[Troubleshooting] --> C3
    C3Q -- ja --> D[D · Libre 3 Kerfstok einrichten]
    D --> E[E · Alarme + Test]
```

## Checkliste

- [ ] iPhone (ab iPhone 7 = NFC), Bluetooth an, **Internet** (WLAN/Mobil) für C1
- [ ] Sensor mit App **„FreeStyle Libre 3“** gestartet (nicht „Libre by Abbott“, nicht Lesegerät)
- [ ] Abbott-App war **beim Sensorstart** schon mit LibreView angemeldet
- [ ] LibreView E-Mail + Passwort
- [ ] Garmin Connect (Uhr gekoppelt) + **Connect IQ** App installiert
- [ ] Uhr + iPhone ≥ 50 % Akku, **Stromsparmodus aus** (blockiert Hintergrundaktualisierung)

## A · Vorbereitung

1. Abbott-App muss „FreeStyle Libre 3“ heißen.
2. Abbott-App → **Menü (☰ oben links) → Verbundene Apps → LibreView**: Status „Verbunden“ + deine E-Mail?
   Nachträgliche Anmeldung nach Sensorstart reicht **nicht** → dann erst mit nächstem Sensor.
3. Im Browser [libreview.com](https://www.libreview.com) mit derselben E-Mail einloggen → klappt?
4. Abbott-App → **Menü → Alarme**: Niedrig, Hoch, Signalverlust öffnen → jeweils Screenshot (Seitentaste + Lauter-Taste).

## B · Juggluco installieren

1. **TestFlight** aus dem App Store installieren.
2. Auf dem iPhone [testflight.apple.com/join/89eRvnaM](https://testflight.apple.com/join/89eRvnaM) öffnen (Link auch auf [juggluco.nl/…/iOSJuggluco.html](https://www.juggluco.nl/Juggluco/iOSJuggluco.html)) → **Accept** → **Install**.
3. Juggluco öffnen. iOS fragt nacheinander – jeweils **Erlauben**:
   - **Bluetooth**
   - **Mitteilungen**
   - **Kritische Hinweise** (falls gefragt)
4. Versehentlich abgelehnt? iPhone-Einstellungen → **Apps → Juggluco** → Bluetooth / Mitteilungen an.
5. iPhone-Einstellungen → **Apps → Juggluco → Hintergrundaktualisierung** an.
6. iPhone-Einstellungen → **Allgemein → Hintergrundaktualisierung** → oben auf „WLAN & Mobile Daten“ (nicht „Aus“).

Bedienung Juggluco: Hauptbildschirm = Glukose-Grafik. **Auf die Grafik tippen** → Menüs erscheinen, links = „linkes Menü“.

TestFlight-Builds laufen nach max. 90 Tagen ab → Updates sofort installieren.

## C · Sensor übernehmen

**C1 – Account-ID**

1. Juggluco: auf Grafik tippen → **linkes Menü → Settings → Exchange data → Libreview**.
2. Felder **E-Mail address** + **Password**: LibreView-Zugangsdaten (gleiches Konto wie Abbott-App).
3. Häkchen **„Send to libreview“ aus** (sonst doppelte Werte).
4. **„Get Account ID“** antippen → im Dialog **„From Libreview“** wählen.
5. Bildschirm verlassen (zurück zur Grafik) und wieder öffnen (Schritt 1) – die Anzeige aktualisiert sich nicht von selbst.
6. **Wo die ID steht:** in derselben Zeile wie der Button „Get Account ID“, **links davor**. Muss eine Zahl **≠ 0** sein.
   - Steht 0 oder nichts → einige Minuten warten, Schritt 5 wiederholen. Bleibt 0 → Troubleshooting. **Nicht scannen.**
7. Zurück zur Grafik.

**C2 – Abbott-App trennen**

1. Aktuellen Wert in der Abbott-App notieren (Vergleich für C4).
2. Abbott-App schließen: vom unteren Rand nach oben wischen und halten → App-Umschalter → Abbott-App nach oben wegwischen.
3. iPhone-Einstellungen → **Datenschutz & Sicherheit → Bluetooth**.
4. **FreeStyle Libre 3** → Schalter **aus**.
5. In derselben Liste: **Juggluco** → Schalter **an** (fehlt Juggluco → B3/B4).
6. Einstellungen verlassen (nach oben wischen → Home-Bildschirm).
7. **Abbott-App öffnen und prüfen:** Sie muss melden, dass die Bluetooth-Berechtigung fehlt (z. B. „Bluetooth-Berechtigung erforderlich“ / „Signalverlust“¹), und darf keine neuen Werte mehr zeigen.
   - Zeigt sie weiter neue Werte → Schritt 3–4 prüfen, iPhone neu starten, erneut prüfen.
   - Fragt sie nach Bluetooth-Zugriff → **nicht erlauben**.
8. Abbott-App wieder wegwischen (wie Schritt 2). **Nicht löschen** (Rückweg).

**C3 – Scannen**

1. **Juggluco öffnen** über den Home-Bildschirm.
2. Account-ID kontrollieren: auf Grafik tippen → **linkes Menü → Settings → Exchange data → Libreview** → Zeile „Get Account ID“, Zahl links davor **≠ 0**. Sonst zurück zu C1.
3. Zurück zur Grafik. Juggluco bleibt **im Vordergrund**, iPhone entsperrt.
4. Scan auslösen:
   - Gibt es im linken Menü einen Eintrag **„Scan“¹** → antippen → iOS zeigt **„Bereit zum Scannen“**.
   - Sonst: direkt Schritt 5 (laut Doku reicht es, das iPhone bei geöffnetem Juggluco an den Sensor zu halten).
5. iPhone-**Oberkante** (NFC-Antenne) flach mittig auf den Sensor am Arm halten, ruhig halten bis Vibration/Häkchen (1–3 s). Hülle ggf. abnehmen.
6. Kein Dialog / läuft ab / Fehler mit „Try again“ → Schritt 4–5 wiederholen.
7. Nach erfolgreichem Scan: Juggluco **im Vordergrund lassen**, iPhone nicht sperren, nah am Sensor bleiben. Bluetooth-Kopplung dauert meist ~3 min (bis ~10 min).
8. Erster Wert erscheint in der Grafik.

**C4 – Prüfen** (erst dann weiter zu D)

1. Neuer Wert jede Minute in der Grafik.
2. Wert passt zum notierten Abbott-Wert bzw. zur Fingermessung (Abweichung ≤ ~15 %).
3. iPhone 10 min sperren → entsperren → Juggluco öffnen: Werte ohne Lücke weitergelaufen.
4. Abbott-App bleibt geschlossen.

## D · Libre 3 Kerfstok einrichten

1. Connect IQ App (iPhone) → Suche **„Libre 3 Kerfstok“** (Entwickler _jka) → **Installieren**.
2. Garmin Connect App öffnen → Uhr synchronisieren (Bildschirm nach unten ziehen), bis Installation fertig.
3. Uhr: **START** drücken → in der Liste **Libre 3 Kerfstok** wählen → starten. (Nicht dabei? Unter Widgets mit UP/DOWN suchen.)
4. iPhone: Garmin Connect App **nicht wegwischen** (läuft im Hintergrund als Brücke zur Uhr).
5. Juggluco: auf Grafik tippen → **linkes Menü → Watch¹ → Kerfstok Status¹** → Uhr wählen → **„Active“** + **„Glucose“** anhaken.
6. Im selben Bildschirm **„Direct sensor-watch connection (Libre3)“¹** → **„watch“** wählen.
7. Warten (bis ~20 min), bis der erste Wert auf der Uhr erscheint. Status: **„Garmin Status“¹** in Juggluco.
8. Wert Uhr = Wert Juggluco? Dann weiter.

Hinweise:
- Uhr speichert 12 h Werte, braucht aber regelmäßig Kontakt zu Juggluco.
- Nach einem erneuten Scan in Juggluco verbindet sich zuerst Juggluco wieder mit dem Sensor, erst danach die Uhr. Kommt nach ~20 min nichts: „Active“ aus/an.
- „IQ!“ auf der Uhr = App abgestürzt → App auf der Uhr neu starten; wiederholt → Logs an Entwickler.

## E · Alarme + Test

1. Juggluco: auf Grafik tippen → **linkes Menü → Settings → Alarms¹** → Niedrig/Hoch wie Screenshots aus A4, **Signalverlust** an. „minutes deactivated“¹ nicht 0.
2. Juggluco: **linkes Menü → Watch → Kerfstok Status → Config → Alarms¹** → Niedrig, Hoch, Signalverlust für die Uhr.
3. iPhone-Einstellungen → **Mitteilungen → Juggluco**: Mitteilungen + Töne + kritische Hinweise an.
4. Tests:
   - [ ] Niedrig-Grenze kurz über aktuellen Wert → iPhone **und** Uhr alarmieren → Grenze zurückstellen
   - [ ] iPhone 30 min gesperrt → Werte laufen weiter
   - [ ] Fokus „Schlafen“ an → Alarm kommt trotzdem → Fokus aus
   - [ ] iPhone 15 min in anderem Raum (außer Reichweite) → Uhr zeigt weiter neue Werte
5. Optional: „Send to libreview“ wieder an (für Arzt/Diabetes-Team), nur wenn Abbott-App nicht mehr hochlädt.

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
| Stromsparmodus stoppt Hintergrund | Stromsparmodus aus lassen |

## Troubleshooting

| Problem | Lösung |
| --- | --- |
| Account-ID bleibt 0 | Internet prüfen; E-Mail/Passwort prüfen (Login auf libreview.com); Screen verlassen + neu öffnen; warten |
| Abbott-App zeigt nach C2 weiter Werte | BT-Schalter FreeStyle Libre 3 prüfen; iPhone neu starten |
| Kein „Bereit zum Scannen“-Dialog | Juggluco wegwischen + neu öffnen; erneut scannen |
| Scan schlägt fehl | Oberkante mittig auf Sensor, ruhig halten, Hülle ab |
| Nach 10 min kein Wert | Einstellungen → Bluetooth aus/an (nicht Kontrollzentrum); Abbott-App wirklich weggewischt?; iPhone neu starten; erneut scannen |
| Werte nur bei offener App | Hintergrundaktualisierung (B5/B6); Stromsparmodus aus |
| Uhr ohne Wert | App auf Uhr gestartet? Garmin Connect offen im Hintergrund? „Active“/„Glucose“ an? „Garmin Status“ prüfen |
| Nichts hilft | Logs: **linkes Menü → Settings → Logging**, an Entwickler (juggluco.nl) |

## Rückweg zur Abbott-App

1. Juggluco: linkes Menü → Watch → Kerfstok Status → **„Active“ aus**.
2. Juggluco: Sensor beenden (linkes Menü → **Sensor¹** → **Terminate¹**).
3. Juggluco im App-Umschalter wegwischen.
4. iPhone-Einstellungen → Datenschutz & Sicherheit → Bluetooth → **Juggluco aus**, **FreeStyle Libre 3 an**.
5. Abbott-App öffnen → **„Neuen Sensor starten“ → „Ja“ → „Weiter“** → iPhone-Oberkante auf Sensor.
6. Warten, bis Werte in der Abbott-App kommen; Alarme dort prüfen (Screenshots A4).

Jeder App-Wechsel braucht einen neuen Scan. Immer nur eine App aktiv lassen.

## Quellen

- [Juggluco](https://www.juggluco.nl/Juggluco/index.html) · [iOS](https://www.juggluco.nl/Juggluco/iOSJuggluco.html) · [Libre 3](https://www.juggluco.nl/Juggluco/libre3/) · [LibreView](https://www.juggluco.nl/Jugglucohelp/libreview.html) · [FAQ](https://www.juggluco.nl/Juggluco/faq.html)
- [Libre 3 Kerfstok (Connect IQ)](https://apps.garmin.com/apps/44d1b2ed-bb3d-4b14-a6cf-e52544207f6c)

Stand: 23.12.2026

# Weitere Einstellungen und Hilfe

[← Zurück zur Einsteigeranleitung](../README.md)

Diese Seite ergänzt die Grundinstallation. Du brauchst die folgenden Abschnitte nur, wenn du den ESP32 am Computer installieren, Warnungen einrichten oder die Berechnungen genauer verstehen möchtest.

## Installation am Computer

Lade zuerst die Dateien aus dem Repository herunter und öffne am PC ein Terminal im entpackten Ordner. Alternativ kannst du die [grafische Installation in Home Assistant](../README.md#3-software-installieren) verwenden.

[ESPHome installieren](https://esphome.io/install/getting-started/), vorzugsweise in einer virtuellen Python-Umgebung mit einer für die eingesetzte ESPHome-Version unterstützten Python-Version. Die ESP-IDF-Toolchain benötigt mehrere GB freien Speicherplatz; erster Build kann länger dauern.

Windows PowerShell (Beispiel mit Python 3.12, sofern von ESPHome unterstützt):

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install esphome
Copy-Item secrets.example.yaml secrets.yaml
# secrets.yaml bearbeiten
.\.venv\Scripts\python.exe -m esphome config gaszaehler.yaml
.\.venv\Scripts\python.exe -m esphome run gaszaehler.yaml --device COM3
```

COM3 durch den im Gerätemanager angezeigten Port ersetzen. Unter Linux/macOS analog:

```bash
python3 -m venv .venv
.venv/bin/python -m pip install esphome
cp secrets.example.yaml secrets.yaml
# secrets.yaml bearbeiten
.venv/bin/python -m esphome config gaszaehler.yaml
.venv/bin/python -m esphome run gaszaehler.yaml --device /dev/ttyACM0
```

Port unter Linux/macOS passend ermitteln (z. B. `/dev/ttyACM0` oder `/dev/cu.usbmodem…`), gegebenenfalls USB-Zugriffsrechte klären. Bei Bootloader-Problemen die BOOT-/RESET-Tastenfolge des eigenen Boards beachten. Keine fremden Firmware-Binaries verwenden.

Offizielle Dokumentation: [ESPHome Native API](https://esphome.io/components/api/), [OTA](https://esphome.io/components/ota/esphome/), [Pulse Meter](https://esphome.io/components/sensor/pulse_meter/).

## Abrechnung und weitere Einstellungen

Für die Grundfunktion reicht der abgelesene Zählerstand. Die Kosten- und Jahresprognose braucht zusätzlich Angaben aus deiner Gasrechnung. Alle folgenden Eingaben erfolgen in der Geräteansicht des Gaszählers in Home Assistant. Wenn du nicht weißt, was du eintragen sollst, lass den Wert vorerst unverändert; die Kosten/Prognosen können dann unvollständig sein.

| Konfigurationsentität | Was eintragen? |
|---|---|
| Gaszählerstand einstellen | Aktueller physischer Zählerstand inklusive Nachkommastellen (m³), auf den Pulswert gerundet |
| Gas Tagesverbrauch / Gas Monatsverbrauch / Gas Jahresverbrauch einstellen | Bisherigen Verbrauch im jeweiligen Kalenderzeitraum, wenn aus echten Aufzeichnungen bekannt (m³) |
| Gas Grundpreis pro Monat | Monatlicher Grundpreis in EUR (jährlichen Betrag durch 12 teilen) |
| Gas Arbeitspreis | EUR/kWh, z. B. 10 ct = 0,10 EUR |
| Gas Umrechnungsfaktor | Brennwert × Zustandszahl aus aktueller Rechnung, in kWh/m³ (Standard 10 ist ein Platzhalter) |
| Gas Abschlag pro Monat | Geplanter Abschlag in EUR; 0 deaktiviert Budgetalarm |
| Gas Abschläge pro Abrechnungsjahr | Tatsächlich vertraglich vereinbarte Anzahl, z. B. 11 oder 12 |
| Gas Abrechnungsbeginn | Startdatum des aktuellen Abrechnungsjahrs im Format JJJJ-MM-TT, z. B. 2026-01-15 |
| Gas Zählerstand Abrechnungsbeginn | Zählerstand laut Rechnung/Vertrag zu diesem Datum; −1 deaktiviert Abrechnung |
| Gas bisher gezahlte Abschläge einstellen | Tatsächlich in diesem Zeitraum gezahlte Summe |
| Gas Anzahl bereits gezahlter Abschläge | Anzahl der bereits verbuchten Abschlagszahlungen |
| Gas Referenz Jahresverbrauch | Historischer Jahresverbrauch in kWh, 0 bedeutet unbekannt |
| Gas Meldeintervall | Sekunden (Standard 5) |
| Gas Durchfluss Timeout | Maximales Zeitfenster ohne Impuls bis Durchfluss/Dauerverbrauch als beendet gelten (Standard 120 s) |
| Alarmgrenzen | Vorwarnprozent, Tagesmenge, Dauer, WLAN-Signal, prognostizierte Nachzahlung; 0 deaktiviert mengen-/kostenbasierte optionale Warnungen |

Werkseinstellungen für Tarif, Abschlag und historische Jahresmenge sind neutral (0 EUR bzw. 0 kWh). Sie müssen persönlich gesetzt werden. Bei nicht bekanntem historischen Tages-/Monatsverbrauch keine Werte erfinden; die Messreihe beginnt mit der Installation. Eine Korrektur des Gesamtzählerstands ist kein neuer Verbrauch; HA-Langzeitstatistiken können einen Sprung allerdings als Verbrauch interpretieren – daher zuerst kalibrieren und erst dann dem Energiedashboard hinzufügen.

### Hilfe zum Energiedashboard

In HA **Energie → Konfiguration → Gas → Gaszähler hinzufügen** den kumulativen Sensor **Gaszählerstand** mit `device_class: gas`, `state_class: total_increasing` und `m³` auswählen. Nicht den aktuellen Durchfluss (m³/h) oder den täglich zurückgesetzten Sensor wählen. Statistiken können verzögert verfügbar sein.

Bei einer Geräteklasse-Warnung den irrtümlich gewählten Sensor entfernen, den korrekten Gesamtzähler auswählen und unter Entwicklerwerkzeuge → Statistik etwaige Statistikfehler prüfen. Für einen festen Preis in EUR/m³ ist der Arbeitspreis in EUR/kWh mit dem Umrechnungsfaktor zu multiplizieren. Der Grundpreis wird in den Firmware-Kostensensoren separat berücksichtigt. Nicht die in EUR/kWh angegebene Zahl unverändert als EUR/m³ eintragen.

## Warnungen und Offline-Erkennung

### Offline-Watchdog (optional, empfohlen)

[Watchdog-Konfiguration](../homeassistant/packages/gaszaehler_watchdog.yaml) in den HA-Konfigurationsordner `packages/` kopieren. Falls noch keine [Packages](https://www.home-assistant.io/docs/configuration/packages/) aktiviert sind, in `configuration.yaml` ergänzen (vorhandenen `homeassistant:`-Block erweitern):

```yaml
homeassistant:
  packages: !include_dir_named packages
```

HA-Konfiguration prüfen, dann HA neu starten. Unter Helfern oder Entitäten:

- **Gas Watchdog Heartbeat Entität** auf die tatsächliche ID des ESPHome-Heartbeat-Sensors setzen (z. B. `sensor.gaszahler_heartbeat`; Beispiel, nicht blind übernehmen).
- **Gas Watchdog Offline Schwelle** auf die gewünschte Zeit setzen; Minimum 60 s, sinnvoll deutlich länger als der Heartbeat-Takt.
- **Gas Watchdog Letzter Kontakt**, **Sekunden seit Kontakt**, **Gas Watchdog Offline** in ein Dashboard aufnehmen.

Der Watchdog behält den letzten gültigen Zeitstempel auch bei Verbindungsverlust und prüft etwa alle fünf Sekunden. Sobald der ESP32 ausfällt, wird HA den Alarm auslösen, solange HA selbst läuft. Ein nie erreichter Sensor kann direkt als offline gelten. Ein ausgeschalteter HA-Server kann keine Nachricht verschicken.

### Push-Warnungen

[Push-Automationsvorlage](../homeassistant/blueprints/automation/gaszaehler/gaszaehler_alarm_blueprint.yaml) in den gleichnamigen Unterordner unter der HA-Konfiguration kopieren und Blueprints neu laden (alternativ über HA aus GitHub importieren):

```text
https://github.com/Ben1991/homeassistant-gaszaehler/blob/main/homeassistant/blueprints/automation/gaszaehler/gaszaehler_alarm_blueprint.yaml
```

Unter **Einstellungen → Automatisierungen & Szenen → Blueprints** die Vorlage *Gaszähler V9 – Push-Warnungen* wählen, eine Automation erstellen, gewünschte Binärsensoren auswählen und den eigenen Benachrichtigungsdienst `notify.mobile_app_…` eintragen. Den exakten Dienst unter Entwicklerwerkzeuge → Aktionen prüfen. Alternativ eine native HA-Automation mit Zustandsauslöser auf `on` erstellen. HA Companion App und erlaubte Benachrichtigungen vorausgesetzt. [HA Push-Dokumentation](https://companion.home-assistant.io/docs/notifications/notifications-basic/).

| Warnung | Standard |
|---|---|
| Abschlag fast erreicht / überschritten | 80 % / über 100 % des eingestellten Abschlags |
| Hoher Tagesverbrauch | über 10 m³ |
| Dauerverbrauch auffällig | ab 3 h wiederholter Impulse ohne Timeout-Pause |
| WLAN schwach | unter −80 dBm |
| Nachzahlung erwartet | über 50 EUR prognostizierte Differenz |
| Offline | 60 s seit Heartbeat (HA-Watchdog) |

Nur gewünschte Warnsensoren auswählen. Eine erneute Aktivierung, auch nach Neustart/Verbindungsverlust, kann erneut benachrichtigen. Zum Test eine Budgetgrenze vorübergehend reduzieren und danach wieder korrekt setzen. Keine sicherheitsrelevanten Tests an der Gasanlage vornehmen.

## Wie werden Verbrauch und Kosten berechnet?

```text
Volumen = Anzahl Impulse × m³ je Impuls
Durchfluss = Impulse/min × 60 × m³ je Impuls
Energie (kWh) = Volumen (m³) × Brennwert (kWh/m³) × Zustandszahl
Aktuelle Gas-Eingangsleistung (kW) = m³/h × Umrechnungsfaktor
Verbrauchskosten = kWh × EUR/kWh
Monatskosten = bisherige Verbrauchskosten + voller Monatsgrundpreis
```

Gasleistung ist zugeführte Brennstoffenergie, nicht abgegebene Wärmeleistung. Bei wenigen Impulsen kann der berechnete Durchfluss stärker schwanken oder verspätet auf Null wechseln. Tageskosten verwenden den anteiligen Grundpreis; Jahres-/Vertragskosten rechnen bis zum aktuellen Zeitpunkt anteilig. Monatskosten enthalten vom ersten Tag an den ganzen Grundpreis (Budgetperspektive).

Alle Kostensensoren sind Schätzungen zum aktuell hinterlegten Tarif; Tarifänderungen rechnen die angezeigte Menge mit neuen Preisen, sie bilden keine historische Preisstaffel ab. Abschlag ist eine Zahlung, kein Verbrauch. Wintermonate können den Abschlag übersteigen, ohne dass eine Jahresnachzahlung entsteht.

Der Abrechnungszeitraum umfasst ein Jahr ab dem eingegebenen Startdatum. Verbrauch ergibt sich aus der Differenz des aktuellen physischen Zählerstands zum Startwert. Der saisonale Schätzwert nutzt ein vereinfachtes Monatsprofil (keine Wetterdaten). Solange weniger als 30 Tage bzw. weniger als 20 % des modellierten Jahresverbrauchs vergangen sind, verwendet die Firmware den eingetragenen historischen Jahresverbrauch. Ohne Referenz bleibt die Prognose bis zu ausreichenden Daten unbekannt. Später wird der bereits erfasste Verbrauch saisonal hochgerechnet. Prognostizierter Saldo = erwartete Jahreskosten − (bereits gezahlte Summe + verbleibende Anzahl geplanter Abschläge × aktueller Abschlag). Positive Werte bedeuten erwartete Nachzahlung, negative Erstattung.

Bei einer neuen Rechnung Startdatum, Startzählerstand, gezahlte Summe und Anzahl der Zahlungen aktualisieren; die Firmware gibt nach Ablauf des vorherigen Zeitraums keine neue Vertragsprognose aus, bis die Daten neu gesetzt sind. Kalenderjahres-, Monats- und Tageszähler wechseln dagegen automatisch (Europe/Berlin).

Die gespeicherten Impulse zählen unabhängig vom 5-s-Meldetakt weiter, solange der ESP32 läuft. Beim Stromausfall gehen während des Ausfalls alle echten Impulse verloren; zusätzlich können noch nicht in Flash gesicherte Impulse verloren gehen (Schreibintervall aktuell 1 min). Nach Neustart ohne gültige Uhrzeit lassen sich Impulse nicht sicher einem Kalendertag zuordnen; ausstehende Impulse werden bei Zeitsynchronisation dem dann aktuellen Zeitabschnitt zugerechnet. Historische Vergleiche entstehen erst im Betrieb; fehlende Tage sind keine gemessenen Nulltage. Teiltage nach Installation oder Ausfällen können Mittelwerte verzerren. Regelmäßig mit dem mechanischen Zähler abgleichen.

## Updates und Datensicherung

OTA-Update: aktuelle YAML herunterladen und mit eigenen Anpassungen, Board, Pulsgröße und unveränderten Secrets zusammenführen. Im ESPHome Device Builder **Install → Wirelessly** oder per CLI:

```shell
esphome config gaszaehler.yaml
esphome run gaszaehler.yaml --device gaszaehler.local
esphome logs gaszaehler.yaml --device gaszaehler.local
```

In einer virtuellen Umgebung entweder aktivieren oder wie oben `python -m esphome` verwenden. Wenn mDNS nicht erreichbar ist, echte IP aus Router/Logs verwenden. OTA nicht unterbrechen, anschließend Logs/Heartbeat und Zählerstand kontrollieren. Vor Updates Anfangs-/Endzählerstände und HA-Konfiguration sichern. Normale OTA-Updates löschen die persistenten Daten üblicherweise nicht. Vollständiges Flash-Löschen setzt die Zählhistorie zurück. Prototypen ohne API-/OTA-Schutz können beim ersten Wechsel auf diese öffentliche, geschützte Version eine USB-Installation benötigen; danach HA ggf. mit neuem API-Schlüssel verbinden.

## Fehlerbehebung

| Problem | Prüfen / Lösung |
|---|---|
| Kein COM-Port | Datenkabel, anderen USB-Port, Gerätemanager / USB-Rechte prüfen. |
| Compilerfehler / fehlende Dateien | Freien Speicher prüfen. `esphome clean gaszaehler.yaml` und erneut bauen; bei beschädigter Toolchain nur betroffenen Toolchain-Cache neu installieren, nicht wahllos Dateien löschen. |
| Upload fehlgeschlagen | Richtigen Port wählen, serielle Logs anderer Programme schließen; BOOT/RESET laut Board-Dokumentation, ggf. USB statt OTA. |
| WLAN Authentication Failed | SSID/Passwort inklusive Leerzeichen prüfen; 2,4 GHz, Empfang und WLAN-Sicherheit prüfen. |
| HA findet Gerät nicht | IP über Router/Logs, TCP 6053 im lokalen Netz, API-Schlüssel und HA-Integration prüfen. Kein Portforwarding ins Internet. |
| Kein Impuls auf der Werkbank | GPIO4/Pinbelegung, Pull-up, passiven NO-Kontakt und Durchgang prüfen; Magnet nur fern vom Gaszähler testen. |
| Prüftest okay, Zähler liefert keine Impulse | Normale Änderung der Ziffern abwarten, Sensorposition und Zählwerkkompatibilität nach Hersteller prüfen; keine Plombe öffnen. |
| Zu viele/zu wenige Impulse | Aufdruck des Pulswerts gegen Konfiguration vergleichen, Kontaktprellen, Wackelkontakt oder Signalstörungen untersuchen. Filtergröße nur auf der Werkbank bzw. nach Prüfung passender Signalzeiten anpassen. |
| „Vor Stunden“ bei HA-Entität | Kann letzte Wertänderung bedeuten, nicht Kommunikationsausfall. Heartbeat und HA-Watchdog ansehen. |
| Tages-/Monatswerte unbekannt | HA-Verbindung und Uhrzeitsynchronisation prüfen. |
| Falsche Kosten | EUR statt Cent, Grundpreis pro Monat, Brennwert × Zustandszahl, Pulsgröße und Startwerte prüfen. |
| Prognose fehlt | Vertragsdatum, Startzählerstand, Referenzverbrauch und Abschlag prüfen; nach Vertragsablauf neu einstellen. |
| Offline-Alarm trotz WLAN | Heartbeat-Entitäts-ID, letzte Zeit, HA-Zeitzone, API und Watchdog-Schwelle prüfen. |

Für dauerhaften Betrieb empfiehlt sich eine stabile Versorgung und gute WLAN-Verbindung. Weder ESPHome noch HA benötigen für das Auslesen eine Cloud; Push-Nachrichten können je nach Mobile-App-Konfiguration Internetzugriff verwenden.

### Bei Störungen am Reedkontakt

Bei störanfälligen langen Leitungen kann ein Pull-up-Widerstand von 4,7–10 kΩ zwischen GPIO4 und 3,3 V helfen. Nur auf der Werkbank, stromlos und fern von der Gasanlage anschließen. Mit einem Multimeter am nicht angeschlossenen Kontakt prüfen: ohne Testmagnet offen, bei Annäherung geschlossen. Kein Fremdspannungssignal am ESP32 anschließen.

Für alle Montagearbeiten gilt der [Sicherheitshinweis der Einsteigeranleitung](../README.md#wichtig-sicherheit).

[← Zurück zur Einsteigeranleitung](../README.md)

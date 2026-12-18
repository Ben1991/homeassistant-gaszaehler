# Home Assistant Gaszähler

Digitalisiere einen analogen Gaszähler mit ESP32, Reedkontakt und ESPHome – ohne Cloud, ohne Abo und ohne das Zählwerk zu öffnen. Home Assistant zeigt den Gasverbrauch, die geschätzten Kosten, Trends und den Status des Lesers an.

> **Projektstatus:** DIY-Projekt im Entwicklungsstand 9.1 (Heartbeat-Kompilierfehler behoben; vollständiger Firmware-Build noch ausstehend). Der Grundaufbau wurde mit einem Elster BK-G4 und einem ESP32-C3 erprobt. Die erweiterte Firmware und weitere Zählermodelle sind noch nicht vollständig am Gerät validiert. Meldet eure Erfahrungen gerne über [Issues](https://github.com/Ben1991/homeassistant-gaszaehler/issues).

## Was kann der Gasleser?

- Aktueller Durchfluss (m³/h), geschätzte Gas-Eingangsleistung (kW) und abgelesener Gesamtzählerstand (m³).
- Tages-, Monats- und Kalenderjahresverbrauch sowie kWh und geschätzte Kosten.
- Verbrauch gestern, im Vormonat und Durchschnitt über vorhandene Messtage der letzten 7 bzw. 30 Tage.
- Vertragsbezogene Abrechnung mit Startdatum, Startzählerstand, Abschlag, bereits gezahlten Beträgen und Jahreskostenprognose.
- Warnungen für Monatsbudget, hohen Tagesverbrauch, längeren Verbrauch, schwaches WLAN und drohende Nachzahlung.
- Online-Status, Heartbeat, Zeit des letzten Reedimpulses, WLAN-Signal, IP, Betriebszeit, Firmware-Version, Neustart über HA.
- Separater HA-Watchdog für Offline-Erkennung, auch wenn der ESP32 keinen Strom mehr hat.
- Push-Benachrichtigungen per optionalem HA-Blueprint.
- Standardmäßig alle fünf Sekunden aktualisierte Messwerte; kontinuierliche Impulserfassung, lokale Speicherung und OTA-Updates.

### Wofür ist das sinnvoll?

| Anwendungsfall | Beispiel |
|---|---|
| Heizkosten im Blick behalten | Monatliche Kosten, Abschlag und erwartete Jahresabrechnung gegenüberstellen. |
| Heizkurve optimieren | Tagesverbrauch vor und nach einer Änderung vergleichen; Außentemperatur und Warmwasserbedarf berücksichtigen. |
| Sanierungen bewerten | Verbrauch vor und nach Dämmung, Fenstertausch oder Heizungsoptimierung vergleichen (witterungsbereinigt in HA). |
| Grundverbrauch untersuchen | Sommerverbrauch und Zeiten mit Warmwasserbereitung vergleichen. |
| Auffälligen Betrieb erkennen | Informative Warnung bei längerem Verbrauch oder auffälligem Tagesverbrauch. Nicht zur sicherheitstechnischen Überwachung geeignet. |
| Energiedashboard | Gas zu Strom, PV und Wasser ergänzen; Langzeitstatistiken und Automationen in HA nutzen. |
| Verfügbarkeit kontrollieren | Warnung, wenn keine Heartbeats mehr ankommen, unabhängig davon, ob gerade Gas verbraucht wird. |

## Sicherheit und Voraussetzungen

**Der Leser ist kein Gaswarnmelder, kein Sicherheitsgerät und kein geeichter Abrechnungszähler.** Er erkennt weder Gasaustritt zuverlässig noch ersetzt er eine professionelle Prüfung. Keine Abschalt- oder anderen sicherheitsrelevanten Automationen auf seine Messwerte stützen.

- Vor dem Nachrüsten die Herstellerunterlagen und Vorgaben des zuständigen Netz-/Messstellenbetreibers prüfen, dessen Zustimmung einholen, wenn erforderlich. Nur außen an der ausdrücklich geeigneten Aufnahme montieren. Keine Plomben, Gehäuse, Gasleitungen, Verschraubungen oder Ventile öffnen, verändern oder belasten.
- Handelsüblicher ESP32, USB-Netzteil und DIY-Reedkontakt sind **nicht explosionsgeschützt**. In explosionsgefährdeten Bereichen dürfen sie nicht eingesetzt werden. Bei Ex-gekennzeichneten Zählern und eigensicheren Impulsgeberkreisen ist die spezifizierte, zugelassene Schnittstelle durch Fachpersonal erforderlich – kein Direktanschluss an den ESP32. Bei Unklarheit Montage unterlassen und Betreiber/Fachbetrieb fragen.
- Löten, Schrumpfen und elektrische Tests auf einer Werkbank fern der Gasanlage durchführen. Netzteil und Elektronik nur in geeigneter, trockener, zulässiger Umgebung betreiben. Niederspannungsleitung gegen Zug und Kurzschluss sichern.
- Bei Gasgeruch keine Schalter, Stecker, elektrischen Geräte oder Telefone im Gebäude bedienen. Gebäude verlassen; von draußen zuständigen Gasnotdienst bzw. bei akuter Gefahr 112 verständigen. Siehe [DVGW: Verhalten bei Gasgeruch](https://www.dvgw.de/themen/gas/verbraucherinformationen/was-tun-bei-gasgeruch).

## 1. Passt der Gaszähler?

Benötigt wird ein mechanisches Zählwerk mit integriertem Impulsmagneten bzw. ein geeigneter potentialfreier Schließerkontakt. Viele Balgengaszähler besitzen ab Werk eine vorbereitete Aufnahme für einen Niederfrequenz-Impulsgeber. Ein gewöhnlicher Reedkontakt reagiert auf den Magneten in der Zahlenrolle; ein zusätzlicher Magnet gehört **nicht** an den Gaszähler.

| Hersteller / Modelle | Impulsschnittstelle / Voraussetzungen | Status |
|---|---|---|
| Elster / Honeywell / Kromschröder BK-G4 | Mechanisches Zählwerk mit Impulsmagnet (z. B. Z3/Z6); typischerweise 0,01 m³/Impuls, Aufdruck prüfen. | Grundaufbau erprobt, je nach Ausführung |
| Elster / Honeywell BK-G2,5, BK-G6 | Z3/Z6, geeignete IN-Z6x-Aufnahme; Pulswert am Zähler prüfen. | Herstellerseitig für Impulsgeber vorgesehen |
| Elster / Honeywell BK-G10 bis BK-G100 | Z3/Z6 und geeigneter IN-Z6x-Impulsgeber; Impulswert und elektrische Anforderungen prüfen. | Herstellerseitig für Impulsgeber vorgesehen; DIY-Leser nicht getestet |
| Apator / Metrix UG-G1,6, UG-G2,5, UG-G4 | Serienmäßiger Impulsmagnet; Hersteller nennt 0,01 m³/Impuls. Optional NI-3 mit Zähl- und Kontrollkontakt – Pinbelegung prüfen. | Herstellerseitig dokumentiert; nicht getestet |
| Pietro Fiorentini RS 2.0 / RST 2.0 G4, G6 | Steckaufnahme für NF-Impulsgeber, konkrete Ausführung und Impulswert prüfen. | Herstellerseitig dokumentierte Option; nicht getestet |

Quellen: [Honeywell IN-Z61](https://process.honeywell.com/us/en/site/elster-instromet-de/produkte/gasmessung/balgengaszahler/in-z61), [Honeywell IN-Z61 bis IN-Z65 – Datenblatt](https://docuthek.kromschroeder.com/download.php?doc=59748&lang=de), [Apator UG-Serie](https://www.apator.com/product/429), [Apator NI-3](https://www.apator.com/de/produkte-und-dienstleistungen/gas/gasmessung/zubehoer-fuer-gaszaehler/impulsgeber-ni-3), [Fiorentini RS/RST 2.0](https://www.fiorentini.com/en/solutions/products/gas-products/gas-meters/diaphragm-gas-meters/rs-2-0-rst-2-0/).

Die Liste bestätigt **nicht**, dass ein beliebiger nackter Reedkontakt an jedem Modell zuverlässig funktioniert. Bei abweichendem Zählwerk, optischer/serieller Schnittstelle, Hall-Sensor mit aktiver Elektronik oder digitalem Funkzähler ist gegebenenfalls ein anderes Ausleseverfahren erforderlich. Der Sensor benötigt einen trockenen Kontakt, keine Fremdspannung. Die Firmware unterstützt derzeit 0,01 oder 0,1 m³ je Impuls; andere Pulswerte sind nicht freigegeben.

**Vor dem Kauf:** Aufdruck „1 imp = … m³“ oder Datenblatt suchen, geeignete Sensoraufnahme finden und die zulässigen Montagebedingungen prüfen. Bei einem bereits vorhandenen Original-Impulsgeber nur den dokumentierten Zählkontakt verwenden, nicht den Manipulationskontakt oder eine aktive Signalleitung.

## 2. Einkaufsliste

**Werbung / Affiliate-Hinweis:** Als Amazon-Partner verdiene ich an qualifizierten Verkäufen. Die folgenden Affiliate-Links führen zu Suchergebnissen auf Amazon.de. Ihr könnt natürlich auch andere Händler nutzen. Die konkreten Ergebnisse und Preise ändern sich; auf die angegebenen Spezifikationen achten.

| Teil | Spezifikation | Amazon.de (Affiliate) |
|---|---|---|
| ESP32-C3 Super Mini | USB-C, GPIO4, 3,3-V-Logik; Board passend zur Firmware | [ESP32-C3 Super Mini](https://www.amazon.de/s?k=ESP32-C3+Super+Mini&tag=bema19910e-21) |
| Reedkontakt | Passiv, 2-polig, normalerweise offen (NO/Schließer), vorzugsweise isoliert/vergossen; kein KY-025-Modul nötig | [Reedschalter NO mit Kabel](https://www.amazon.de/s?k=Reedkontakt+Schlie%C3%9Fer+NO+mit+Kabel&tag=bema19910e-21) |
| Jumperkabel | Dupont, passend zu den Stiftleisten; ggf. Litze für dauerhaften Aufbau | [Jumperkabel](https://www.amazon.de/s?k=Dupont+Jumperkabel+Set&tag=bema19910e-21) |
| USB-Netzteil | 5 V USB, seriöser Hersteller, für den Standort geeignet | [USB-Netzteil 5V](https://www.amazon.de/s?k=USB+Netzteil+5V&tag=bema19910e-21) |
| USB-Datenkabel | Nicht nur Ladekabel, passend zu PC und Board | [USB-C Datenkabel](https://www.amazon.de/s?k=USB-C+Datenkabel&tag=bema19910e-21) |
| Lötkolben / Lötstation | Temperaturgeregelt, für Elektronik | [Lötstation](https://www.amazon.de/s?k=L%C3%B6tstation+Elektronik&tag=bema19910e-21) |
| Lötzinn | Elektroniklot mit Flussmittel | [Lötzinn](https://www.amazon.de/s?k=L%C3%B6tzinn+Elektronik+bleifrei&tag=bema19910e-21) |
| Schrumpfschlauch | Zum Isolieren von Lötstellen auf der Werkbank | [Schrumpfschlauchsortiment](https://www.amazon.de/s?k=Schrumpfschlauch+Sortiment&tag=bema19910e-21) |
| Montageband | Abnehmbar, nichtmagnetisch; nur an zulässigen Stellen | [Montageband](https://www.amazon.de/s?k=abnehmbares+doppelseitiges+Montageband&tag=bema19910e-21) |
| Isolierband | Für elektrische Isolation, nicht zum Reparieren von Gasleitungen | [Elektro-Isolierband](https://www.amazon.de/s?k=Elektro+Isolierband&tag=bema19910e-21) |
| Kunststoffgehäuse | Passend zum Board, Kabelzugentlastung; keine Ex-Zulassung | [Elektronikgehäuse](https://www.amazon.de/s?k=Kunststoff+Elektronikgeh%C3%A4use+ESP32&tag=bema19910e-21) |
| Widerstand (optional) | 4,7–10 kΩ, externer Pull-up bei Bedarf | [Widerstandssortiment](https://www.amazon.de/s?k=Widerstandssortiment+4%2C7k+10k+Ohm&tag=bema19910e-21) |
| Multimeter (optional) | Durchgangsprüfung am getrennten, passiven Kontakt | [Digitalmultimeter](https://www.amazon.de/s?k=Digitalmultimeter+Durchgangspr%C3%BCfung&tag=bema19910e-21) |

Ein originaler, für den konkreten Zähler zugelassener Impulsgeber ist mechanisch häufig besser geeignet. Vor Bestellung die Typenliste sowie Montage-/Anschlussvorgaben prüfen. Die angegebenen Waren sind keine zertifizierte Kombination für Ex-Bereiche.

## 3. Verdrahtung und Montage

### 3.1 Auf der Werkbank

Bei einem einfachen potentialfreien Reed-Schließer sind die beiden Anschlüsse nicht polarisiert. Der ESP32 stellt intern den Pull-up bereit.

```text
ESP32-C3                          passiver Reedkontakt
GPIO4 ---------------------------- o
                                    /  (NO)
GND   ---------------------------- o

USB-C  <--- 5 V USB-Netzteil oder PC
```

| Anschluss des Reedkontakts | ESP32 |
|---|---|
| Leitung 1 | GPIO4 |
| Leitung 2 | GND |

- ESP32 stromlos machen. Litzen abisolieren, gegebenenfalls verzinnen und verbinden. Bei Glas-Reedkontakten die Anschlussdrähte nicht direkt am Glaskörper biegen und thermisch/mechanisch schonen. Isolieren und Zugentlastung vorsehen.
- Bei vorhandenen Stiftleisten zum ersten Test Jumper verwenden. Für den Dauerbetrieb Verbindungen mechanisch sichern.
- Mit einem Multimeter am **nicht angeschlossenen** Kontakt prüfen: ohne Testmagnet offen, bei Annäherung geschlossen. Testmagnet nur auf der Werkbank verwenden, danach entfernen.
- Bei störanfälligen langen Leitungen kann ein Pull-up von 4,7–10 kΩ **von GPIO4 nach 3,3 V** helfen. Keine 5 V, 12 V oder extern gespeisten Sensorausgänge am GPIO anschließen.
- Elektronik in geeignetem Gehäuse unterbringen. Erst Firmware aufspielen und testen, dann am vorgesehenen Ort montieren.

### 3.2 Ersttest

Nach Installation der Firmware (Abschnitt 4) die Logs öffnen. Reedkontakt mit Testmagnet auf der Werkbank betätigen, jeweils deutlich länger als 50 ms geschlossen und wieder offen halten. Pro Betätigung sollte der Zähler um den konfigurierten Pulswert steigen. Mehrere Testimpulse beeinflussen die Zählerstände; anschließend korrekt kalibrieren. Nicht am angeschlossenen Gaszähler mit einem Magneten experimentieren.

### 3.3 Am Zähler

Nur wenn Standort und Befestigung für diesen Aufbau freigegeben sind:

1. Geeignete Aufnahme/Position anhand Herstellerunterlagen bestimmen. Elektronik abseits der Gasinstallation und erforderlicher Sicherheitsabstände aufstellen.
2. Sensor außen an der vorgesehenen Position ohne mechanische Eingriffe befestigen (z. B. passende Kunststoffhalterung bzw. zugelassene, abnehmbare Befestigung). Anzeige, Typenschild, Plomben und Zugang zum Absperrhahn frei lassen.
3. Leitung gegen Scheuern und Zug sichern; kein Bohren, keine Schrauben in den Zähler, keine Wärme am Zähler.
4. Bei regulärem, normalem Gasverbrauch die Impulse im Log beobachten. Mehrere echte Zählerfortschritte mit den ESPHome-Pulsen vergleichen. Beispiel: Anzeige steigt um 0,10 m³ und der Pulswert ist 0,01 m³ → genau zehn Impulse.
5. Sensorlage ausschließlich innerhalb der erlaubten Aufnahme korrigieren, falls der Kontakt nicht sauber schaltet. Falls keine stabile Zählung möglich ist, passenden Herstellerimpulsgeber/Fachbetrieb wählen.

## 4. Firmware installieren

### 4.1 Dateien vorbereiten

[Repository herunterladen](https://github.com/Ben1991/homeassistant-gaszaehler/archive/refs/heads/main.zip) oder klonen. Benötigt werden [gaszaehler.yaml](gaszaehler.yaml) und [secrets.example.yaml](secrets.example.yaml). Die übrigen HA-Dateien werden getrennt installiert.

In `gaszaehler.yaml` ganz oben prüfen:

```yaml
substitutions:
  pulse_volume: "0.01"   # 0.01 oder 0.1 m³/Impuls, am Zähler ablesen
  reed_pin: GPIO4
  reed_filter: 50ms
```

Die Pulsgröße und den GPIO vor der ersten Inbetriebnahme festlegen. Pro 0,01 m³ entspricht ein Impuls 10 Litern. Impulsgröße **nicht** bei bestehenden gespeicherten Zählerdaten ändern: alle alten Pulsstände würden anders interpretiert. Bei einem Zählerwechsel neue Datenbasis anlegen (alte Werte sichern / bei Bedarf Flash löschen und HA-Statistiken separat behandeln). Wer ein anderes ESP32-Board verwendet, muss zusätzlich die ESPHome-Board-ID und Pinbelegung passend wählen.

`secrets.example.yaml` neben der Firmware als **secrets.yaml** kopieren. Eigene WLAN-Daten (2,4 GHz), eigenen API-Schlüssel und eigenes starkes OTA-Passwort eintragen. Schlüssel beispielsweise mit Python erzeugen:

```shell
python -c "import secrets,base64; print(base64.b64encode(secrets.token_bytes(32)).decode())"
```

OTA-Passwort z. B. mit `python -c "import secrets; print(secrets.token_urlsafe(24))"`. Geheim halten; weder die Secrets, noch kompilierte Firmware mit eingebetteten Zugangsdaten veröffentlichen. Das Repository ignoriert diese Dateien.

### 4.2 Variante A – ESPHome Device Builder in Home Assistant

Empfohlen, wenn HA als OS/Supervised mit dem ESPHome-Add-on betrieben wird:

1. ESPHome Device Builder aus dem HA-App-/Add-on-Bereich installieren/öffnen.
2. Firmware-Datei und eigene `secrets.yaml` in den ESPHome-Konfigurationsordner übernehmen (z. B. `/config/esphome/`).
3. ESP32 per USB-Datenkabel anschließen. Im Device Builder das Gerät auswählen, **Install** starten und USB-Installation wählen; abhängig vom Browser/Host kann zunächst eine kompilierte Factory-Datei heruntergeladen und über [ESPHome Web](https://web.esphome.io/) installiert werden.
4. Logs kontrollieren, bis WLAN und API verfügbar sind.

### 4.3 Variante B – Windows, Linux oder macOS per CLI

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

## 5. In Home Assistant integrieren

1. ESP32 verbinden lassen, IP aus den Logs oder dem Router ablesen.
2. **Einstellungen → Geräte & Dienste → Integration hinzufügen → ESPHome.** Bei automatischer Erkennung das Gerät bestätigen, sonst Host/IP und Standardport 6053 eingeben. Den API-Verschlüsselungsschlüssel aus der lokalen Secrets-Datei eingeben.
3. Im Gerätebereich erscheinen Mess-, Konfigurations- und Diagnoseentitäten. Die tatsächlichen IDs variieren mit Namen und HA-Konfiguration. Das Gerät ggf. einem Bereich zuordnen.
4. Prüfen, ob der Heartbeat regelmäßig fortschreitet. HA stellt dem ESP32 die Uhrzeit für Tages- und Monatswechsel bereit.
5. Initiale Testimpulse korrigieren und die folgenden Einstellungen setzen.

| Konfigurationsentität | Was eintragen? |
|---|---|
| Gaszählerstand einstellen | Aktueller physischer Zählerstand inklusive Nachkommastellen (m³), auf den Pulswert gerundet |
| Gas Tages-/Monats-/Jahresverbrauch einstellen | Bisherigen Verbrauch im jeweiligen Kalenderzeitraum, wenn aus echten Aufzeichnungen bekannt (m³) |
| Gas Grundpreis pro Monat | Monatlicher Grundpreis in EUR (jährlichen Betrag durch 12 teilen) |
| Gas Arbeitspreis | EUR/kWh, z. B. 10 ct = 0,10 EUR |
| Gas Umrechnungsfaktor | Brennwert × Zustandszahl aus aktueller Rechnung, in kWh/m³ (Standard 10 ist ein Platzhalter) |
| Gas Abschlag pro Monat | Geplanter Abschlag in EUR; 0 deaktiviert Budgetalarm |
| Gas Abschläge pro Abrechnungsjahr | Tatsächlich vertraglich vereinbarte Anzahl, z. B. 11 oder 12 |
| Gas Abrechnungsbeginn | Startdatum des aktuellen Abrechnungsjahrs im Format YYYY-MM-DD |
| Gas Zählerstand Abrechnungsbeginn | Zählerstand laut Rechnung/Vertrag zu diesem Datum; −1 deaktiviert Abrechnung |
| Gas bisher gezahlte Abschläge einstellen | Tatsächlich in diesem Zeitraum gezahlte Summe |
| Gas Anzahl bereits gezahlter Abschläge | Anzahl der bereits verbuchten Abschlagszahlungen |
| Gas Referenz Jahresverbrauch | Historischer Jahresverbrauch in kWh, 0 bedeutet unbekannt |
| Gas Meldeintervall | Sekunden (Standard 5) |
| Gas Durchfluss Timeout | Maximales Zeitfenster ohne Impuls bis Durchfluss/Dauerverbrauch als beendet gelten (Standard 120 s) |
| Alarmgrenzen | Vorwarnprozent, Tagesmenge, Dauer, WLAN-Signal, prognostizierte Nachzahlung; 0 deaktiviert mengen-/kostenbasierte optionale Warnungen |

Werkseinstellungen für Tarif, Abschlag und historische Jahresmenge sind neutral (0 EUR bzw. 0 kWh). Sie müssen persönlich gesetzt werden. Bei nicht bekanntem historischen Tages-/Monatsverbrauch keine Werte erfinden; die Messreihe beginnt mit der Installation. Eine Korrektur des Gesamtzählerstands ist kein neuer Verbrauch; HA-Langzeitstatistiken können einen Sprung allerdings als Verbrauch interpretieren – daher zuerst kalibrieren und erst dann dem Energiedashboard hinzufügen.

### 5.1 Energiedashboard

In HA **Energie → Konfiguration → Gas → Gaszähler hinzufügen** den kumulativen Sensor **Gaszählerstand** mit `device_class: gas`, `state_class: total_increasing` und `m³` auswählen. Nicht den aktuellen Durchfluss (m³/h) oder den täglich zurückgesetzten Sensor wählen. Statistiken können verzögert verfügbar sein.

Bei einer Geräteklasse-Warnung den irrtümlich gewählten Sensor entfernen, den korrekten Gesamtzähler auswählen und unter Entwicklerwerkzeuge → Statistik etwaige Statistikfehler prüfen. Für einen festen Preis in EUR/m³ ist der Arbeitspreis in EUR/kWh mit dem Umrechnungsfaktor zu multiplizieren. Der Grundpreis wird in den Firmware-Kostensensoren separat berücksichtigt. Nicht die in EUR/kWh angegebene Zahl unverändert als EUR/m³ eintragen.

### 5.2 Offline-Watchdog (optional, empfohlen)

[homeassistant/packages/gaszaehler_watchdog.yaml](homeassistant/packages/gaszaehler_watchdog.yaml) in den HA-Konfigurationsordner `packages/` kopieren. Falls noch keine [Packages](https://www.home-assistant.io/docs/configuration/packages/) aktiviert sind, in `configuration.yaml` ergänzen (vorhandenen `homeassistant:`-Block erweitern):

```yaml
homeassistant:
  packages: !include_dir_named packages
```

HA-Konfiguration prüfen, dann HA neu starten. Unter Helfern oder Entitäten:

- **Gas Watchdog Heartbeat Entität** auf die tatsächliche ID des ESPHome-Heartbeat-Sensors setzen (z. B. `sensor.gaszahler_heartbeat`; Beispiel, nicht blind übernehmen).
- **Gas Watchdog Offline Schwelle** auf die gewünschte Zeit setzen; Minimum 60 s, sinnvoll deutlich länger als der Heartbeat-Takt.
- **Gas Watchdog Letzter Kontakt**, **Sekunden seit Kontakt**, **Gas Watchdog Offline** in ein Dashboard aufnehmen.

Der Watchdog behält den letzten gültigen Zeitstempel auch bei Verbindungsverlust und prüft etwa alle fünf Sekunden. Sobald der ESP32 ausfällt, wird HA den Alarm auslösen, solange HA selbst läuft. Ein nie erreichter Sensor kann direkt als offline gelten. Ein ausgeschalteter HA-Server kann keine Nachricht verschicken.

### 5.3 Push-Warnungen

[homeassistant/blueprints/automation/gaszaehler/gaszaehler_alarm_blueprint.yaml](homeassistant/blueprints/automation/gaszaehler/gaszaehler_alarm_blueprint.yaml) in den gleichnamigen Unterordner unter der HA-Konfiguration kopieren und Blueprints neu laden (alternativ über HA aus GitHub importieren):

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

## 6. Berechnungen und Grenzen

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

## 7. Betrieb, Updates und Fehlerbehebung

OTA-Update: aktuelle YAML herunterladen und mit eigenen Anpassungen, Board, Pulsgröße und unveränderten Secrets zusammenführen. Im ESPHome Device Builder **Install → Wirelessly** oder per CLI:

```shell
esphome config gaszaehler.yaml
esphome run gaszaehler.yaml --device gaszaehler.local
esphome logs gaszaehler.yaml --device gaszaehler.local
```

In einer virtuellen Umgebung entweder aktivieren oder wie oben `python -m esphome` verwenden. Wenn mDNS nicht erreichbar ist, echte IP aus Router/Logs verwenden. OTA nicht unterbrechen, anschließend Logs/Heartbeat und Zählerstand kontrollieren. Vor Updates Anfangs-/Endzählerstände und HA-Konfiguration sichern. Normale OTA-Updates löschen die persistenten Daten üblicherweise nicht. Vollständiges Flash-Löschen setzt die Zählhistorie zurück. Prototypen ohne API-/OTA-Schutz können beim ersten Wechsel auf diese öffentliche, geschützte Version eine USB-Installation benötigen; danach HA ggf. mit neuem API-Schlüssel verbinden.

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

## 8. Repository und Beiträge

```text
gaszaehler.yaml                          ESPHome-Firmware
secrets.example.yaml                    Vorlage für lokale Zugangsdaten
homeassistant/packages/                 optionaler Offline-Watchdog
homeassistant/blueprints/automation/    optionale Push-Automation
LICENSE                                 Lizenz
CLA.md                                  Contributor License Agreement
```

Bei Issues bitte Zählermodell, Zählwerk-/Impulswert, ESPHome-Version, genaue Symptome und anonymisierte Logauszüge nennen. Keine Zählernummern, Adressen, Seriennummern, Schlüssel, IPs oder persönlichen Vertragsdaten posten. Kompatibilitätsberichte sind willkommen, insbesondere mit aus mehreren echten Impulsen überprüftem Pulswert. Für Code-Beiträge gilt [CLA.md](CLA.md); Akzeptanz wird manuell geprüft.

## Lizenz

Der Quellcode steht wie beim [HVV-Anzeiger](https://github.com/Ben1991/hvv-anzeiger) unter **GPL-3.0-only mit Commons Clause v1.0** (siehe [LICENSE](LICENSE)). Die Verkaufsbeschränkung macht das Projekt zu *source available*, nicht zu Open Source im formalen [OSI-Sinn](https://opensource.org/definition). Für eine kommerzielle bzw. separate Lizenz kann Ben1991 über GitHub kontaktiert werden. Bestehende Drittkomponenten wie ESPHome und Home Assistant behalten ihre jeweiligen Lizenzen.

Keine Garantie für Zählergenauigkeit, Verfügbarkeit, Kompatibilität, Kosten oder Abrechnungsprognosen. Der mechanische Zähler und die tatsächliche Versorgerabrechnung bleiben maßgeblich.

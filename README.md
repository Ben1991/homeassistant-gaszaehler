# Home Assistant Gaszähler

Mach deinen analogen Gaszähler smart: Ein kleiner ESP32 und ein Magnetschalter zählen den Gasverbrauch automatisch und übertragen ihn an Home Assistant. So siehst du, wie viel Gas deine Heizung gerade verbraucht, was es kostet und ob dein Abschlag voraussichtlich ausreicht.

**Ohne Abo, ohne Cloud und ohne Eingriff in das Zählwerk.**

> **Stand 9.1:** Der Grundaufbau wurde mit einem Elster BK-G4 und einem ESP32-C3 getestet. Die erweiterte Firmware ist noch nicht vollständig am Gerät validiert; auch für andere Zählermodelle gibt es noch keine Testgarantie.

## Was bringt mir das?

- **Verbrauch:** Momentanverbrauch (m³/h), Zählerstand, Tages-, Monats- und Jahresverbrauch, kWh und aktuelle Gasleistung.
- **Kosten:** Tages- und Monatskosten, Restbudget, Jahresprognose und erwartete Nachzahlung bzw. Erstattung.
- **Vergleiche:** Verbrauch gestern, im Vormonat und im Durchschnitt der letzten 7 bzw. 30 Tage. Nützlich, um Heizkurven, Warmwasser oder Sanierungsmaßnahmen zu bewerten.
- **Warnungen:** Bei ungewöhnlichem Verbrauch, überschrittenem Abschlag, schwachem WLAN oder fehlender Verbindung kannst du dich in Home Assistant benachrichtigen lassen.
- **Diagnose:** Online-Status, letzter Kontakt, letzter Zählimpuls, Betriebszeit, WLAN-Signal, IP und Firmware-Version.

Standardmäßig meldet der Leser alle fünf Sekunden seine Werte. Updates sind nach der ersten Installation über WLAN möglich.

## In 5 Schritten zum eigenen Gasleser

1. **[Gaszähler prüfen](#1-passt-dein-gaszähler)**
2. **[Teile kaufen und anschließen](#2-was-brauche-ich)**
3. **[Software installieren](#3-software-installieren)**
4. **[Sensor am Zähler anbringen](#4-sensor-testen-und-anbringen)**
5. **[Home Assistant einrichten](#5-in-home-assistant-einrichten)**

Bei Fragen findest du unten die [Fehlerbehebung](#wenn-etwas-nicht-funktioniert). Für die Installation ist kein eigener Programmcode nötig.

## Wichtig: Sicherheit

**Dies ist ein DIY-Verbrauchsleser, kein Gaswarnmelder und kein geeichter Zähler.** Die Warnungen sind Hinweise für deinen Alltag und dürfen nicht für sicherheitsrelevante Steuerungen verwendet werden.

- Nur außen an der dafür vorgesehenen, zulässigen Aufnahme anbringen; Vorgaben des Herstellers und Messstellenbetreibers beachten, bei Bedarf Zustimmung einholen. Nichts am Gaszähler öffnen oder verändern: keine Plomben, Leitungen, Schrauben oder Ventile anfassen oder belasten.
- ESP32, USB-Netzteil und DIY-Sensor sind nicht explosionsgeschützt. Nicht in Ex-Bereichen einsetzen; bei Ex-gekennzeichneten Zählern oder eigensicheren Stromkreisen sind eine zugelassene Schnittstelle und Fachpersonal nötig. Bei Unklarheit Installation unterlassen und Betreiber/Fachbetrieb fragen.
- Löten und Testen ausschließlich auf der Werkbank fern der Gasanlage. Elektronik nur an einem trockenen, dafür geeigneten Ort betreiben.
- Bei Gasgeruch im Gebäude keine Schalter, Stecker oder Telefone bedienen. Gebäude verlassen; von draußen Gasnotdienst bzw. bei akuter Gefahr 112 verständigen. [DVGW: Verhalten bei Gasgeruch](https://www.dvgw.de/themen/gas/verbraucherinformationen/was-tun-bei-gasgeruch).

## 1. Passt dein Gaszähler?

Viele analoge Gaszähler haben bereits einen kleinen Magneten im Zählwerk. Wenn die Zahlen weiterlaufen, schaltet dieser einen sogenannten **Reedkontakt**. Das ist ein Magnetschalter, der ohne eigene Stromversorgung auskommt. Der ESP32 zählt diese Schaltvorgänge (Impulse).

Schau vor dem Kauf auf das Typenschild bzw. ins Datenblatt:

- Gibt es eine geeignete Aufnahme für einen Impulsgeber?
- Steht dort beispielsweise **1 imp = 0,01 m³**? Dann entspricht ein Impuls 10 Litern Gas.
- Die Firmware unterstützt **0,01 oder 0,1 m³ je Impuls**. Andere Pulswerte sind nicht freigegeben.

| Gaszähler | Geeignete Ausführung / Impulsgeber | Erfahrung |
|---|---|---|
| Elster / Honeywell / Kromschröder BK-G4 | Mechanisches Zählwerk mit Impulsmagnet (z. B. Z3/Z6); meist 0,01 m³ | Grundaufbau getestet |
| Elster / Honeywell BK-G2,5 und BK-G6 | Z3/Z6, passende IN-Z6x-Aufnahme | Hersteller dokumentiert, nicht getestet |
| Elster / Honeywell BK-G10 bis BK-G100 | Z3/Z6, passende IN-Z6x-Aufnahme | Hersteller dokumentiert, nicht getestet |
| Apator / Metrix UG-G1,6, UG-G2,5, UG-G4 | Impulsmagnet; 0,01 m³, z. B. NI-3 | Hersteller dokumentiert, nicht getestet |
| Pietro Fiorentini RS/RST 2.0 G4, G6 | Vorbereitung für Niederfrequenz-Impulsgeber | Hersteller dokumentiert, nicht getestet |

Die genaue Zählwerksvariante, Impulsgröße und Zulässigkeit der Montage prüfen. Falls vorhanden, ist ein passender Original-Impulsgeber oft einfacher zu befestigen. Es funktioniert nur ein geeigneter **passiver Schließerkontakt ohne eigene Spannung**, keine aktive Signalleitung. Nicht jeder Zähler eignet sich für einen nackten Reedkontakt. Digitale, optische und Funkzähler benötigen unter Umständen eine andere Lösung.

Herstellerinformationen für [Elster/Honeywell](https://process.honeywell.com/us/en/site/elster-instromet-de/produkte/gasmessung/balgengaszahler/in-z61) und [deren Datenblatt](https://docuthek.kromschroeder.com/download.php?doc=59748&lang=de), [Apator/Metrix](https://www.apator.com/product/429), [NI-3](https://www.apator.com/de/produkte-und-dienstleistungen/gas/gasmessung/zubehoer-fuer-gaszaehler/impulsgeber-ni-3) und [Pietro Fiorentini](https://www.fiorentini.com/en/solutions/products/gas-products/gas-meters/diaphragm-gas-meters/rs-2-0-rst-2-0/).

## 2. Was brauche ich?

Wahrscheinlich hast du einen Teil davon schon zu Hause. Für die Messung brauchst du keine Kamera, keinen zusätzlichen Magneten am Zähler und keinen Spannungswandler.

**Werbung / Affiliate-Hinweis:** Als Amazon-Partner verdiene ich an qualifizierten Verkäufen. Alle Links in diesen Tabellen sind Affiliate-Suchlinks zu Amazon.de. Du kannst dieselben Teile natürlich auch anderswo kaufen. Prüfe die Beschreibung des gewählten Artikels.

| Unbedingt benötigte Teile | Worauf achten? |
|---|---|
| [ESP32-C3 Super Mini](https://www.amazon.de/s?k=ESP32-C3+Super+Mini&tag=bema19910e-21) | Genau dieses kleine USB-C-Board mit GPIO4 und 3,3-V-Logik |
| [Reedkontakt](https://www.amazon.de/s?k=Reedkontakt+Schlie%C3%9Fer+NO+mit+Kabel&tag=bema19910e-21) | Passiv, zwei Leitungen, normalerweise offen (NO/Schließer), möglichst isoliert |
| [Jumperkabel](https://www.amazon.de/s?k=Dupont+Jumperkabel+Set&tag=bema19910e-21) | Zum Verbinden; passend zu den Stiftleisten, alternativ isolierte Litze |
| [USB-C-Datenkabel](https://www.amazon.de/s?k=USB-C+Datenkabel&tag=bema19910e-21) | Muss Daten übertragen können, nicht nur laden |
| [USB-Netzteil](https://www.amazon.de/s?k=USB+Netzteil+5V&tag=bema19910e-21) | 5 V, zuverlässiges Netzteil, geeignet für den Aufstellort |
| [Kunststoffgehäuse](https://www.amazon.de/s?k=Kunststoff+Elektronikgeh%C3%A4use+ESP32&tag=bema19910e-21) | Schützt die Platine; mit Kabelzugentlastung |

| Für Montage und Verbindung (nach Bedarf) | |
|---|---|
| [Lötstation](https://www.amazon.de/s?k=L%C3%B6tstation+Elektronik&tag=bema19910e-21) | [Lötzinn](https://www.amazon.de/s?k=L%C3%B6tzinn+Elektronik+bleifrei&tag=bema19910e-21) |
| [Schrumpfschlauch](https://www.amazon.de/s?k=Schrumpfschlauch+Sortiment&tag=bema19910e-21) | [Elektro-Isolierband](https://www.amazon.de/s?k=Elektro+Isolierband&tag=bema19910e-21) |
| [Abnehmbares Montageband](https://www.amazon.de/s?k=abnehmbares+doppelseitiges+Montageband&tag=bema19910e-21) | Nur für eine zulässige, nichtmagnetische Befestigung |
| [Multimeter](https://www.amazon.de/s?k=Digitalmultimeter+Durchgangspr%C3%BCfung&tag=bema19910e-21) | Optional zum Prüfen der Kontakte |
| [Widerstände](https://www.amazon.de/s?k=Widerstandssortiment+4%2C7k+10k+Ohm&tag=bema19910e-21) | Optional bei störanfälligen Sensorleitungen; normalerweise nicht nötig |

Die Teile sind keine explosionsgeschützte oder zertifizierte Kombination.

### So schließt du die zwei Kabel an

Arbeite auf der Werkbank, der ESP32 darf beim Anschließen noch **nicht** am USB-Kabel hängen.

```text
ESP32-C3                         Reedkontakt (NO)
GPIO4 ─────────────────────────── Kabel 1
GND   ─────────────────────────── Kabel 2

USB-C ← USB-Kabel zum PC oder 5-V-Netzteil
```

Die beiden Leitungen eines einfachen Reed-Schließers können vertauscht werden. Suche die Beschriftung **4** bzw. **GPIO4** und **GND** auf deinem Board. Den Sensor an diese Pins anschließen, niemals an 5 V, 12 V oder eine fremde Stromquelle. Der ESP32 versorgt den Eingang intern.

Für den ersten Test reichen sicher sitzende Jumperkabel. Beim dauerhaften Aufbau Verbindungen mechanisch sichern, bei Bedarf auf der Werkbank löten, isolieren und gegen Zug schützen. Glas-Reedkontakte nicht direkt am Glaskörper biegen oder überhitzen.

## 3. Software installieren

### A. Dateien herunterladen und vorbereiten

[**Projekt als ZIP herunterladen**](https://github.com/Ben1991/homeassistant-gaszaehler/archive/refs/heads/main.zip) und entpacken.

Du brauchst zunächst nur [gaszaehler.yaml](gaszaehler.yaml) und [secrets.example.yaml](secrets.example.yaml). Die anderen Dateien sind optional.

1. Öffne die Datei `gaszaehler.yaml` in einem Texteditor. Prüfe oben den Pulswert (am Zähler ablesen):

   ```yaml
   substitutions:
     pulse_volume: "0.01"
     reed_pin: GPIO4
     reed_filter: 50ms
   ```

   Bei 0,1 m³/Impuls den ersten Wert auf `"0.1"` setzen. Die anderen Einstellungen beim genannten Board normalerweise unverändert lassen. **Nicht nachträglich den Pulswert ändern**, solange gespeicherte Zählerdaten vorhanden sind.

2. Kopiere `secrets.example.yaml` und nenne die Kopie `secrets.yaml`. Sie enthält diese vier Felder:

   ```yaml
   wifi_ssid: "DEIN_WLAN_NAME"
   wifi_password: "DEIN_WLAN_PASSWORT"
   api_encryption_key: "DEIN_API_SCHLUESSEL"
   ota_password: "DEIN_UPDATE_PASSWORT"
   ```

   - WLAN-Name und Passwort deines **2,4-GHz-WLANs**.
   - API-Schlüssel: Auf der [offiziellen ESPHome-Seite](https://esphome.io/components/api/#configuration-variables) einen zufällig erzeugten Schlüssel unter **encryption → key** kopieren. Du brauchst ihn später einmal in HA.
   - OTA-Passwort: ein eigenes starkes Passwort aus deinem Passwortmanager; es schützt spätere Updates.

   Die Anführungszeichen beibehalten, die Platzhalter ersetzen. Die Datei und die daraus erzeugte Firmware enthalten Geheimnisse – nicht veröffentlichen.

### B. ESPHome auf Home Assistant verwenden (empfohlen)

ESPHome Device Builder ist ein Werkzeug, das die heruntergeladene Konfiguration in ein Programm für deinen ESP32 umwandelt und installiert.

1. Öffne in Home Assistant **Einstellungen → Apps/Add-ons**. Installiere **ESPHome Device Builder**, starte ihn und öffne die Oberfläche.
2. Wähle **Create device → Import from File** und lade deine vorbereitete `gaszaehler.yaml` hoch. Falls deine Version den Import nicht anbietet, lege die Datei im ESPHome-Konfigurationsordner ab (z. B. `/config/esphome/`).
3. Ergänze die vier Werte aus deiner `secrets.yaml` in der Secrets-Datei von ESPHome. Falls bereits andere Geräte vorhanden sind, deren Einträge **nicht überschreiben**. Sind Schlüssel-Namen schon anderweitig belegt, für den Gaszähler eigene Namen vergeben und in der Geräte-YAML die passenden `!secret`-Verweise ändern. Über den Secrets-Editor oder einen Datei-Editor geht das ohne Terminal.
4. Verbinde den ESP32 über USB mit deinem Computer, wähle beim neuen Gaszähler in ESPHome **Install** und die USB-Installation. Falls diese nicht direkt angeboten wird, die Factory-Firmware herunterladen und mit [ESPHome Web](https://web.esphome.io/) über Chrome oder Edge installieren.
5. Warte, bis die Installation fertig ist. Öffne **Logs** (das sind die Meldungen des ESP32). Dort sollte eine erfolgreiche WLAN-Verbindung mit IP-Adresse erscheinen.

Der erste Build kann länger dauern. Ein ESPHome-Add-on ist nicht bei jeder Home-Assistant-Installationsart verfügbar.

**Alternative: Installation auf deinem Windows-PC, Linux oder Mac:** [Schritt-für-Schritt-CLI-Anleitung](docs/weitere-einstellungen.md#installation-am-computer). [Offizielle ESPHome-Anleitung](https://esphome.io/install/getting-started/).

## 4. Sensor testen und anbringen

### Zuerst auf der Werkbank testen

Nähere einen Testmagneten dem losen Reedkontakt, warte kurz und entferne ihn wieder. In den ESPHome-Logs sollte ein Impuls erscheinen. Wiederhole das ein paar Mal – bei 0,01 m³ je Impuls müssen zehn Betätigungen 0,10 m³ ergeben. Den Magneten danach weglegen; **keinen zusätzlichen Magneten am Gaszähler verwenden**.

### Anschließend am Gaszähler

Montage nur, wenn der konkrete Standort und die Aufnahme für den Aufbau zulässig sind.

1. Den Sensor außen genau dort anbringen, wo laut Hersteller der Impulsgeber sitzt. Eine geeignete abnehmbare Kunststoffhalterung kann dabei helfen. Elektronik und Netzteil in zulässigem Abstand von der Gasanlage aufstellen.
2. Anzeige, Typenschild, Plomben und Zugang zum Absperrhahn frei lassen. Die Leitung sichern; nichts bohren, erhitzen oder am Zähler verschrauben.
3. Bei normalem Gasverbrauch die Impulse im Log mit dem echten Zählerstand vergleichen. Beispiel: Der Zähler steigt um 0,10 m³, bei 0,01 m³/Impuls müssen zehn Impulse gezählt werden.
4. Erst wenn die Zählung zuverlässig ist, den digitalen Stand wie unten beschrieben einstellen. Bei Problemen nur innerhalb der erlaubten Aufnahme die Position korrigieren oder den passenden Herstellerimpulsgeber bzw. Fachbetrieb wählen.

## 5. In Home Assistant einrichten

### Zähler hinzufügen

1. **Einstellungen → Geräte & Dienste** öffnen.
2. Falls der Gaszähler automatisch gefunden wurde, **Konfigurieren** wählen. Ansonsten **Integration hinzufügen → ESPHome** und die IP-Adresse aus den Logs bzw. dem Router eingeben (Standardport 6053).
3. Den zuvor erzeugten API-Schlüssel eingeben.

Nun findest du den Gaszähler unter Geräte & Dienste mit seinen Messwerten, Einstellungen und Diagnosewerten. Einzelne davon heißen in HA **Entitäten**.

### Zählerstand und Tarif einstellen

Öffne das neue Gerät. Die folgenden Werte kannst du direkt setzen, ohne den ESP32 erneut zu flashen:

| Einstellung | Woher kommt der Wert? |
|---|---|
| **Gaszählerstand einstellen** | Den tatsächlichen Stand am Zähler ablesen, inklusive Nachkommastellen; auf die Impulsgröße runden. |
| **Gas Grundpreis pro Monat** | Gasrechnung; Jahresgrundpreis durch 12 teilen. |
| **Gas Arbeitspreis** | Gasrechnung in EUR/kWh; z. B. 10 Cent = 0,10 EUR. |
| **Gas Umrechnungsfaktor** | Brennwert × Zustandszahl von deiner Gasrechnung. Beispiel: 11,0 × 0,95 = 10,45 kWh/m³. |
| **Gas Abschlag pro Monat** | Dein monatlicher Abschlag in EUR. |

Die öffentlichen Tarifwerte sind Platzhalter; passe sie individuell an. Die Rechnung ist nur eine Schätzung, nicht die tatsächliche Abrechnung des Versorgers.

Optional: Wenn du schon weißt, wie viel Gas du heute, diesen Monat oder dieses Jahr verbraucht hast, setze auch die entsprechenden Verbrauchs-Einstellungen. Unbekannte historische Werte bitte nicht erfinden.

Für eine **Jahreskosten- und Nachzahlungsprognose** zusätzlich die Angaben aus der letzten Gasrechnung eintragen: Abrechnungsbeginn, damaliger Zählerstand, bisherige Zahlungen, Anzahl der Abschläge und Referenzjahresverbrauch. [Alle Einstellungen erklärt](docs/weitere-einstellungen.md#abrechnung-und-weitere-einstellungen).

### Energiedashboard nutzen

In Home Assistant unter **Energie → Konfiguration → Gas → Gaszähler hinzufügen** den Sensor **Gaszählerstand** mit der Einheit m³ auswählen. **Nicht** Gasverbrauch aktuell (m³/h) oder den Tagesverbrauch auswählen. Das Dashboard berechnet aus dem fortlaufenden Zählerstand selbst die verbrauchte Gasmenge.

Der erste Eintrag kann etwas dauern. Zählerstand möglichst vor dem Hinzufügen korrigieren (eine spätere Korrektur kann die HA-Statistik beeinflussen).

### Benachrichtigungen (optional)

In HA kannst du Automationen erstellen, die beim Einschalten eines Warnsensors eine Push-Nachricht senden. Eine fertige Vorlage ist dabei:

**[Push-Warnungen und Offline-Erkennung einrichten](docs/weitere-einstellungen.md#warnungen-und-offline-erkennung)**

| Warnung | Standardwert (einstellbar) |
|---|---|
| Monatsabschlag fast erreicht / überschritten | 80 % / über 100 % |
| Hoher Tagesverbrauch | über 10 m³ |
| Längerer Verbrauch | ab 3 Stunden mit wiederkehrenden Impulsen (Standard: max. 120 s Pause) |
| Schwaches WLAN | unter −80 dBm |
| Erwartete Nachzahlung | über 50 € |
| Offline | ab 60 Sekunden ohne Heartbeat (separater HA-Watchdog) |

Der Heartbeat ist ein regelmäßig gesendetes Lebenszeichen – auch wenn die Heizung aus ist. Für einen zuverlässigen Offline-Alarm, der auch bei Stromausfall des ESP32 funktioniert, ist der zusätzliche Home-Assistant-Watchdog vorgesehen.

## Updates

Die neueste `gaszaehler.yaml` herunterladen. Eigene Board-/Puls-Einstellungen und Secrets beibehalten sowie Zählerstände vorher sichern. Im ESPHome Device Builder **Install → Wirelessly** wählen und den ESP32 während des Updates am Strom lassen. Danach den Zählerstand und die Verbindung prüfen.

Bei einem Wechsel von einer alten ungeschützten Installation auf die öffentliche Version kann einmal USB statt WLAN nötig sein. [Updates per Kommandozeile und Datensicherung](docs/weitere-einstellungen.md#updates-und-datensicherung).

## Wenn etwas nicht funktioniert

| Problem | Erst mal prüfen |
|---|---|
| PC erkennt ESP32 nicht | Anderes USB-Datenkabel / anderen USB-Anschluss verwenden. |
| Gerät verbindet sich nicht mit WLAN | WLAN-Name und Passwort, 2,4 GHz und Empfang prüfen. |
| HA findet das Gerät nicht | IP und API-Schlüssel kontrollieren. |
| Zähler zählt nicht | GPIO4/GND auf der Werkbank prüfen, Pulsabgriff und Zählwerksvariante vergleichen. |
| Falscher Verbrauch | Pulsgröße mit Zähleraufdruck vergleichen, mehrere echte Impulse prüfen. |
| Falsche Kosten | EUR statt Cent, Grundpreis und Umrechnungsfaktor prüfen. |
| Letzte Änderung vor Stunden | Wenn kein Gas fließt, ändert sich der Verbrauch nicht. Sieh auf den Heartbeat. |

[Ausführliche Fehlerbehebung](docs/weitere-einstellungen.md#fehlerbehebung).

Bei Stromausfall verpasst der Leser Impulse; auch bei einem unerwarteten Neustart können noch nicht gespeicherte Impulse verloren gehen. Vergleiche den digitalen Stand regelmäßig mit dem echten Zähler. Bei Tarifänderungen werden angezeigte Kosten anhand des neuen Tarifs neu berechnet. Wintermonate über dem Abschlag bedeuten nicht automatisch eine Nachzahlung. [Details zu Berechnung und Messgrenzen](docs/weitere-einstellungen.md#wie-werden-verbrauch-und-kosten-berechnet).

## Feedback und Lizenz

Andere Zählermodelle ausprobiert? Melde deine Erfahrungen über [GitHub Issues](https://github.com/Ben1991/homeassistant-gaszaehler/issues). Bitte Typ, Pulswert, ESPHome-Version und ggf. anonymisierte Logs mitteilen – keine Seriennummern, Adressen, Passwörter oder privaten Vertragsdaten.

Der Quellcode steht wie beim [HVV-Anzeiger](https://github.com/Ben1991/hvv-anzeiger) unter **GPL-3.0-only mit Commons Clause v1.0** ([LICENSE](LICENSE)). Wegen der Verkaufsbeschränkung handelt es sich formal um *Source Available*, nicht um Open Source im [OSI-Sinn](https://opensource.org/definition). Kommerzielle Lizenzierung kann mit Ben1991 vereinbart werden; bei Code-Beiträgen gilt die [CLA](CLA.md), die manuell geprüft wird. Drittkomponenten behalten ihre eigenen Lizenzen.

Keine Garantie auf Messgenauigkeit, Verfügbarkeit, Kompatibilität oder Prognosen. Maßgeblich sind der mechanische Gaszähler und die Rechnung des Versorgers.

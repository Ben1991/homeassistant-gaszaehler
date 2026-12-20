# Home Assistant Gaszähler

Mit einem kleinen ESP32 und einem Magnetschalter kannst du deinen analogen Gaszähler automatisch auslesen und die Messwerte an Home Assistant übertragen. So siehst du, wie viel Gas deine Heizung gerade verbraucht, was es kostet und ob dein Abschlag voraussichtlich ausreicht. Die Messung funktioniert lokal, ohne Cloud, ohne Abo und ohne das Zählwerk zu öffnen.

> **Stand v9.1.0:** Der Betrieb mit einem Elster/Kromschröder BK-G4, einem passiven Reedkontakt, einem ESP32-C3 Super Mini und Home Assistant wurde vom Projektbetreiber im Praxiseinsatz bestätigt. Das ist keine Garantie für alle Zählwerksvarianten oder eine vollständige Prüfung aller Einzelfunktionen.

> **Hinweis zu Sicherheit und Haftung:** DIY-Verbrauchsleser, kein geeichtes Messgerät und keine Sicherheitseinrichtung. Bitte lies vor dem Aufbau die [Haftungshinweise und den Disclaimer](DISCLAIMER.md). Gesetzlich zwingende Ansprüche bleiben unberührt.

## Was bringt mir das?

In Home Assistant siehst du den aktuellen Gasverbrauch in m³/h, die Gasleistung und deinen gesamten Zählerstand. Neben dem Verbrauch für den Tag, den Monat und das Jahr zeigt dir der Leser auch die verbrauchte Energie in kWh sowie die geschätzten Kosten an. Aus den Verbrauchsdaten und deinem Gastarif berechnet er, ob die geplanten Abschläge für die Jahresabrechnung voraussichtlich ausreichen.

Du kannst den Verbrauch mit dem Vortag, dem Vormonat oder dem Durchschnitt der letzten 7 bzw. 30 Tage vergleichen. So lässt sich zum Beispiel besser nachvollziehen, wie sich eine Änderung der Heizkurve, die Warmwasserbereitung oder eine Sanierungsmaßnahme auf deinen Verbrauch auswirkt.

Bei einem ungewöhnlich hohen Verbrauch, einem überschrittenen Abschlag, schwachem WLAN oder einer fehlenden Verbindung kannst du dich von Home Assistant benachrichtigen lassen. Zusätzlich siehst du, wann der Leser zuletzt Daten geschickt und wann er den letzten Zählimpuls erfasst hat. Auch die Betriebszeit, die WLAN-Signalstärke, die IP-Adresse und die Firmware-Version werden angezeigt.

Der ESP32 sendet seine Messwerte standardmäßig alle fünf Sekunden. Nach der ersten Installation kannst du Updates über WLAN einspielen.

## In 5 Schritten zum eigenen Gasleser

1. **[Gaszähler prüfen](#1-passt-dein-gaszähler)**
2. **[Teile kaufen und anschließen](#2-was-brauche-ich)**
3. **[Software installieren](#3-software-installieren)**
4. **[Sensor am Zähler anbringen](#4-sensor-testen-und-anbringen)**
5. **[Home Assistant einrichten](#5-in-home-assistant-einrichten)**

Bei Fragen findest du unten die [Fehlerbehebung](#wenn-etwas-nicht-funktioniert). Für die Installation ist kein eigener Programmcode nötig.

## Wichtig: Sicherheit

**Dies ist ein DIY-Verbrauchsleser, kein Gaswarnmelder und kein geeichter Zähler.** Die Warnungen sind Hinweise für deinen Alltag und dürfen nicht für sicherheitsrelevante Steuerungen verwendet werden.

Bring den Sensor ausschließlich außen an der dafür vorgesehenen und zulässigen Aufnahme an. Beachte die Vorgaben des Herstellers und des Messstellenbetreibers und hole bei Bedarf dessen Zustimmung ein. Du darfst den Gaszähler nicht öffnen oder verändern und weder Plomben noch Leitungen, Schrauben oder Ventile anfassen oder belasten.

Der ESP32, das USB-Netzteil und der DIY-Sensor sind nicht explosionsgeschützt. Setze sie deshalb niemals in explosionsgefährdeten Bereichen ein. Bei Ex-gekennzeichneten Zählern oder eigensicheren Stromkreisen sind eine zugelassene Schnittstelle und Fachpersonal erforderlich. Wenn du nicht sicher bist, ob die Montage zulässig ist, frage den Betreiber oder einen Fachbetrieb und montiere den Sensor bis zur Klärung nicht.

Löte und teste alle Bauteile ausschließlich auf der Werkbank fern der Gasanlage. Betreibe die Elektronik an einem trockenen, dafür geeigneten Ort.

Wenn du Gasgeruch bemerkst, bediene im Gebäude keine Schalter, Stecker oder Telefone. Verlasse das Gebäude und verständige den Gasnotdienst von draußen; bei akuter Gefahr rufst du die 112. Weitere Hinweise findest du beim [DVGW: Verhalten bei Gasgeruch](https://www.dvgw.de/themen/gas/verbraucherinformationen/was-tun-bei-gasgeruch).

## 1. Passt dein Gaszähler?

Viele analoge Gaszähler haben bereits einen kleinen Magneten im Zählwerk. Wenn die Zahlen weiterlaufen, schaltet dieser einen sogenannten **Reedkontakt**. Das ist ein Magnetschalter, der ohne eigene Stromversorgung auskommt. Der ESP32 zählt diese Schaltvorgänge (Impulse).

Schau vor dem Kauf auf das Typenschild oder ins Datenblatt und prüfe, ob dein Zähler eine geeignete Aufnahme für einen Impulsgeber besitzt. Steht dort beispielsweise **1 imp = 0,01 m³**, entspricht ein Impuls 10 Litern Gas. Die Firmware unterstützt 0,01 oder 0,1 m³ je Impuls. Andere Pulswerte sind derzeit nicht freigegeben.

| Gaszähler | Geeignete Ausführung / Impulsgeber | Erfahrung |
|---|---|---|
| Elster / Honeywell / Kromschröder BK-G4 | Voraussetzung ist ein mechanisches Zählwerk mit Impulsmagnet (z. B. Z3/Z6). Meist beträgt der Pulswert 0,01 m³. | v9.1.0 im Praxiseinsatz mit Reedkontakt, ESP32-C3 Super Mini und Home Assistant bestätigt. |
| Elster / Honeywell BK-G2,5 und BK-G6 | Du brauchst ein Z3/Z6-Zählwerk mit passender IN-Z6x-Aufnahme. | Der Hersteller dokumentiert den Impulsabgriff. Der DIY-Aufbau wurde nicht getestet. |
| Elster / Honeywell BK-G10 bis BK-G100 | Du brauchst ein Z3/Z6-Zählwerk mit passender IN-Z6x-Aufnahme. | Der Hersteller dokumentiert den Impulsabgriff. Der DIY-Aufbau wurde nicht getestet. |
| Apator / Metrix UG-G1,6, UG-G2,5, UG-G4 | Du brauchst einen Impulsmagneten bzw. einen passenden Impulsgeber (z. B. NI-3). Der Pulswert beträgt 0,01 m³. | Der Hersteller dokumentiert den Impulsabgriff. Der DIY-Aufbau wurde nicht getestet. |
| Pietro Fiorentini RS/RST 2.0 G4, G6 | Der Zähler ist für einen Niederfrequenz-Impulsgeber vorbereitet. | Der Hersteller dokumentiert die Option. Der DIY-Aufbau wurde nicht getestet. |

Prüfe bei deinem eigenen Zähler die genaue Zählwerksvariante, den Pulswert und ob die Montage zulässig ist. Ein passender Original-Impulsgeber ist oft einfacher zu befestigen als ein einzelner Reedkontakt. Für den direkten Anschluss ist ein geeigneter passiver Schließerkontakt ohne eigene Spannung erforderlich. Aktive Signalleitungen eignen sich dafür nicht. Auch bei digitalen, optischen und Funkzählern kann ein anderes Ausleseverfahren nötig sein.

Weitere Informationen zu den jeweiligen Zählern findest du in den Herstellerunterlagen für [Elster/Honeywell](https://process.honeywell.com/us/en/site/elster-instromet-de/produkte/gasmessung/balgengaszahler/in-z61) und [deren Datenblatt](https://docuthek.kromschroeder.com/download.php?doc=59748&lang=de), [Apator/Metrix](https://www.apator.com/product/429), [NI-3](https://www.apator.com/de/produkte-und-dienstleistungen/gas/gasmessung/zubehoer-fuer-gaszaehler/impulsgeber-ni-3) und [Pietro Fiorentini](https://www.fiorentini.com/en/solutions/products/gas-products/gas-meters/diaphragm-gas-meters/rs-2-0-rst-2-0/).

## 2. Was brauche ich?

Wahrscheinlich hast du einen Teil davon schon zu Hause. Für die Messung brauchst du keine Kamera, keinen zusätzlichen Magneten am Zähler und keinen Spannungswandler.

**Werbung / Affiliate-Hinweis:** Als Amazon-Partner verdiene ich an qualifizierten Verkäufen. Alle Links in diesen Tabellen sind Affiliate-Suchlinks zu Amazon.de. Du kannst dieselben Teile natürlich auch anderswo kaufen. Prüfe die Beschreibung des gewählten Artikels.

| Unbedingt benötigte Teile | Worauf achten? |
|---|---|
| [ESP32-C3 Super Mini](https://www.amazon.de/s?k=ESP32-C3+Super+Mini&tag=bema19910e-21) | Die Anleitung verwendet dieses USB-C-Board mit GPIO4 und 3,3-V-Logik. |
| [Reedkontakt](https://www.amazon.de/s?k=Reedkontakt+Schlie%C3%9Fer+NO+mit+Kabel&tag=bema19910e-21) | Wähle einen passiven, möglichst isolierten Reed-Schließer (NO) mit zwei Leitungen. |
| [Jumperkabel](https://www.amazon.de/s?k=Dupont+Jumperkabel+Set&tag=bema19910e-21) | Mit passenden Jumperkabeln oder isolierten Litzen verbindest du die Bauteile. |
| [USB-C-Datenkabel](https://www.amazon.de/s?k=USB-C+Datenkabel&tag=bema19910e-21) | Das Kabel muss Daten übertragen können, da du darüber auch die Firmware installierst. |
| [USB-Netzteil](https://www.amazon.de/s?k=USB+Netzteil+5V&tag=bema19910e-21) | Verwende ein zuverlässiges 5-V-Netzteil, das für den Aufstellort geeignet ist. |
| [Kunststoffgehäuse](https://www.amazon.de/s?k=Kunststoff+Elektronikgeh%C3%A4use+ESP32&tag=bema19910e-21) | Ein Gehäuse schützt die Platine und sollte über eine Kabelzugentlastung verfügen. |

| Für Montage und Verbindung (nach Bedarf) | Wofür brauchst du das? |
|---|---|
| [Lötstation](https://www.amazon.de/s?k=L%C3%B6tstation+Elektronik&tag=bema19910e-21) und [Lötzinn](https://www.amazon.de/s?k=L%C3%B6tzinn+Elektronik+bleifrei&tag=bema19910e-21) | Damit kannst du die Kabel auf der Werkbank dauerhaft verbinden. |
| [Schrumpfschlauch](https://www.amazon.de/s?k=Schrumpfschlauch+Sortiment&tag=bema19910e-21) und [Elektro-Isolierband](https://www.amazon.de/s?k=Elektro+Isolierband&tag=bema19910e-21) | Damit isolierst du die elektrischen Verbindungen. |
| [Abnehmbares Montageband](https://www.amazon.de/s?k=abnehmbares+doppelseitiges+Montageband&tag=bema19910e-21) | Damit kannst du den Sensor befestigen, sofern der Hersteller eine solche nichtmagnetische Befestigung zulässt. |
| [Multimeter](https://www.amazon.de/s?k=Digitalmultimeter+Durchgangspr%C3%BCfung&tag=bema19910e-21) | Damit kannst du auf der Werkbank prüfen, ob der Reedkontakt schaltet. |
| [Widerstände](https://www.amazon.de/s?k=Widerstandssortiment+4%2C7k+10k+Ohm&tag=bema19910e-21) | Bei störanfälligen Sensorleitungen kann ein zusätzlicher Widerstand helfen. Normalerweise brauchst du ihn nicht. |

Die Teile sind keine explosionsgeschützte oder zertifizierte Kombination.

### So schließt du die zwei Kabel an

Arbeite auf der Werkbank und trenne den ESP32 vom USB-Kabel, bevor du die Leitungen anschließt.

```text
ESP32-C3                         Reedkontakt (NO)
GPIO4 ─────────────────────────── Kabel 1
GND   ─────────────────────────── Kabel 2

USB-C ← USB-Kabel zum PC oder 5-V-Netzteil
```

Die beiden Leitungen eines einfachen Reed-Schließers können vertauscht werden. Suche die Beschriftung **4** bzw. **GPIO4** und **GND** auf deinem Board. Schließe den Sensor an diese beiden Pins an. Verbinde ihn keinesfalls mit 5 V, 12 V oder einer fremden Stromquelle, da der ESP32 den Eingang intern versorgt.

Für den ersten Test reichen sicher sitzende Jumperkabel. Wenn du den Aufbau dauerhaft nutzen möchtest, sichere die Verbindungen mechanisch, löte sie bei Bedarf auf der Werkbank und isoliere sie. Schütze die Kabel auch gegen Zug. Achte beim Umgang mit einem Glas-Reedkontakt darauf, die Anschlussdrähte nicht direkt am Glaskörper zu biegen oder den Kontakt zu überhitzen.

## 3. Software installieren

### A. Dateien herunterladen und vorbereiten

[Lade das Projekt als ZIP-Datei herunter](https://github.com/Ben1991/homeassistant-gaszaehler/archive/refs/heads/main.zip) und entpacke es auf deinem Computer.

Du brauchst zunächst nur [gaszaehler.yaml](gaszaehler.yaml) und [secrets.example.yaml](secrets.example.yaml). Die anderen Dateien sind optional.

1. Öffne die Datei `gaszaehler.yaml` in einem Texteditor. Prüfe oben den Pulswert und vergleiche ihn mit dem Aufdruck an deinem Zähler:

   ```yaml
   substitutions:
     pulse_volume: "0.01"
     reed_pin: GPIO4
     reed_filter: 50ms
   ```

   Wenn dein Zähler 0,1 m³ je Impuls liefert, ändere den ersten Wert auf `"0.1"`. Die anderen Einstellungen kannst du beim genannten Board normalerweise unverändert lassen. Ändere den Pulswert nicht nachträglich, solange bereits gespeicherte Zählerdaten vorhanden sind.

2. Kopiere `secrets.example.yaml` und nenne die Kopie `secrets.yaml`. Sie enthält diese vier Felder:

   ```yaml
   wifi_ssid: "DEIN_WLAN_NAME"
   wifi_password: "DEIN_WLAN_PASSWORT"
   api_encryption_key: "DEIN_API_SCHLUESSEL"
   ota_password: "DEIN_UPDATE_PASSWORT"
   ```

   Trage den Namen und das Passwort deines 2,4-GHz-WLANs ein. Für den API-Schlüssel kannst du auf der [offiziellen ESPHome-Seite](https://esphome.io/components/api/#configuration-variables) unter **encryption → key** einen zufällig erzeugten Schlüssel kopieren. Du brauchst ihn später einmal in Home Assistant. Wähle für das OTA-Passwort ein eigenes starkes Passwort, damit deine späteren Updates geschützt sind.

   Lass die Anführungszeichen stehen und ersetze nur die Platzhalter. Veröffentliche weder die Datei noch die daraus erzeugte Firmware, da beide deine Zugangsdaten enthalten.

### B. ESPHome auf Home Assistant verwenden (empfohlen)

ESPHome Device Builder ist ein Werkzeug, das die heruntergeladene Konfiguration in ein Programm für deinen ESP32 umwandelt und installiert.

1. Öffne in Home Assistant **Einstellungen → Apps/Add-ons**. Installiere **ESPHome Device Builder**, starte ihn und öffne die Oberfläche.
2. Wähle **Create device → Import from File** und lade deine vorbereitete `gaszaehler.yaml` hoch. Falls deine Version den Import nicht anbietet, lege die Datei im ESPHome-Konfigurationsordner ab (z. B. `/config/esphome/`).
3. Ergänze die vier Werte aus deiner `secrets.yaml` in der Secrets-Datei von ESPHome. Falls bereits andere Geräte vorhanden sind, deren Einträge **nicht überschreiben**. Wenn die Namen bereits für andere Geräte verwendet werden, vergib für den Gaszähler eigene Namen und ändere in der Geräte-YAML die entsprechenden `!secret`-Verweise. Über den Secrets-Editor oder einen Datei-Editor geht das ohne Terminal.
4. Verbinde den ESP32 über USB mit deinem Computer, wähle beim neuen Gaszähler in ESPHome **Install** und die USB-Installation. Falls diese Option nicht direkt angeboten wird, lade die Factory-Firmware herunter und installiere sie mit [ESPHome Web](https://web.esphome.io/) über Chrome oder Edge.
5. Warte, bis die Installation fertig ist. Öffne **Logs** (das sind die Meldungen des ESP32). Dort sollte eine erfolgreiche WLAN-Verbindung mit IP-Adresse erscheinen.

Beim ersten Mal muss ESPHome alle benötigten Dateien herunterladen und das Programm erstellen. Das kann etwas länger dauern. Ein ESPHome-Add-on ist nicht bei jeder Home-Assistant-Installationsart verfügbar.

Falls du ESPHome lieber auf deinem Windows-PC, Linux-Rechner oder Mac installieren möchtest, kannst du der [Anleitung für die Kommandozeile](docs/weitere-einstellungen.md#installation-am-computer) folgen. Weitere Informationen findest du in der [offiziellen ESPHome-Anleitung](https://esphome.io/install/getting-started/).

## 4. Sensor testen und anbringen

### Zuerst auf der Werkbank testen

Nähere einen Testmagneten dem losen Reedkontakt, warte deutlich länger als 50 Millisekunden und entferne ihn wieder. In den ESPHome-Logs sollte ein Impuls erscheinen. Wiederhole den Vorgang ein paar Mal. Bei 0,01 m³ je Impuls müssen zehn Betätigungen 0,10 m³ ergeben. Lege den Testmagneten danach weg und verwende niemals einen zusätzlichen Magneten am Gaszähler.

### Anschließend am Gaszähler

Montiere den Sensor erst, wenn du sichergestellt hast, dass der konkrete Standort und die Aufnahme für den Aufbau zulässig sind.

1. Bringe den Sensor außen genau dort an, wo laut Hersteller der Impulsgeber vorgesehen ist. Eine passende abnehmbare Kunststoffhalterung kann dabei helfen. Stelle Elektronik und Netzteil in zulässigem Abstand von der Gasanlage auf.
2. Lass die Anzeige, das Typenschild, die Plomben und den Zugang zum Absperrhahn frei. Sichere die Leitung und bohre, erhitze oder verschraube nichts am Zähler.
3. Vergleiche bei normalem Gasverbrauch die Impulse im Log mit dem echten Zählerstand. Wenn der Zähler um 0,10 m³ steigt, müssen bei einem Pulswert von 0,01 m³ genau zehn Impulse gezählt werden.
4. Stelle den digitalen Zählerstand wie unten beschrieben ein, sobald die Zählung zuverlässig funktioniert. Wenn es Probleme gibt, korrigiere die Position ausschließlich innerhalb der erlaubten Aufnahme oder nutze den passenden Herstellerimpulsgeber bzw. wende dich an einen Fachbetrieb.

## 5. In Home Assistant einrichten

### Zähler hinzufügen

1. Öffne in Home Assistant **Einstellungen → Geräte & Dienste**.
2. Falls Home Assistant den Gaszähler automatisch gefunden hat, wähle **Konfigurieren**. Wähle andernfalls **Integration hinzufügen → ESPHome** und gib die IP-Adresse aus den Logs bzw. dem Router ein (Standardport 6053).
3. Gib den zuvor erzeugten API-Schlüssel ein.

Nun findest du den Gaszähler unter Geräte & Dienste mit seinen Messwerten, Einstellungen und Diagnosewerten. Einzelne davon heißen in HA **Entitäten**.

### Zählerstand und Tarif einstellen

Öffne das neue Gerät. Die folgenden Werte kannst du direkt setzen, ohne den ESP32 erneut zu flashen:

| Einstellung | Woher kommt der Wert? |
|---|---|
| **Gaszählerstand einstellen** | Lies den tatsächlichen Stand inklusive Nachkommastellen ab und runde ihn auf die Impulsgröße. |
| **Gas Grundpreis pro Monat** | Übernimm den monatlichen Grundpreis aus der Gasrechnung. Ist dort ein Jahrespreis angegeben, teile ihn durch 12. |
| **Gas Arbeitspreis** | Trage den Arbeitspreis in EUR/kWh ein. Bei 10 Cent/kWh entspricht das 0,10 EUR/kWh. |
| **Gas Umrechnungsfaktor** | Multipliziere den Brennwert mit der Zustandszahl aus deiner Gasrechnung. Bei 11,0 × 0,95 ergibt sich beispielsweise 10,45 kWh/m³. |
| **Gas Abschlag pro Monat** | Trage deinen monatlichen Abschlag in Euro ein. |

Die in der Firmware hinterlegten Tarifwerte dienen nur als Platzhalter. Trage deine eigenen Werte ein, damit Home Assistant die Kosten schätzen kann. Die tatsächliche Abrechnung erstellt weiterhin dein Versorger.

Wenn du schon weißt, wie viel Gas du heute, diesen Monat oder dieses Jahr verbraucht hast, kannst du auch die entsprechenden Verbrauchswerte einstellen. Unbekannte historische Werte lässt du unverändert.

Für eine Prognose der Jahreskosten und einer möglichen Nachzahlung brauchst du zusätzlich den Abrechnungsbeginn, den damaligen Zählerstand, die bisher geleisteten Zahlungen, die Anzahl der Abschläge und einen Referenzjahresverbrauch. Die [ausführliche Erklärung aller Einstellungen](docs/weitere-einstellungen.md#abrechnung-und-weitere-einstellungen) hilft dir bei der Eingabe. Wenn du Codex verwendest, kann dich der [Gasvertrag-Skill](.agents/skills/gasvertrag-konfigurieren/SKILL.md) dabei unterstützen, die Angaben aus deinem Vertrag oder deiner Rechnung den passenden Einstellungen zuzuordnen. Öffne dazu das geklonte Repository in Codex und rufe `$gasvertrag-konfigurieren` mit deiner Rechnung oder deinem Vertrag auf. Du erhältst eine Liste der einzutragenden Werte. Veröffentliche deine Unterlagen nicht im Repository.

### Energiedashboard nutzen

Öffne in Home Assistant **Energie → Konfiguration → Gas → Gaszähler hinzufügen** und wähle den Sensor **Gaszählerstand** mit der Einheit m³ aus. Der Momentanverbrauch (m³/h) und der Tagesverbrauch sind dafür ungeeignet. Das Dashboard berechnet aus dem fortlaufenden Zählerstand selbst die verbrauchte Gasmenge.

Es kann etwas dauern, bis die ersten Werte im Dashboard erscheinen. Stelle den Zählerstand möglichst vor dem Hinzufügen ein, da eine spätere Korrektur die HA-Statistik beeinflussen kann.

### Benachrichtigungen (optional)

Du kannst dich in Home Assistant per Push-Nachricht informieren lassen, wenn einer der Warnsensoren aktiv wird. Dazu gibt es eine fertige Vorlage. Die [Anleitung für Push-Warnungen und die Offline-Erkennung](docs/weitere-einstellungen.md#warnungen-und-offline-erkennung) zeigt dir, wie du sie einrichtest.

| Warnung | Standardwert (einstellbar) |
|---|---|
| Monatsabschlag fast erreicht / überschritten | Du erhältst eine Vorwarnung ab 80 %. Bei mehr als 100 % wird die Überschreitung gemeldet. |
| Hoher Tagesverbrauch | Die Warnung wird bei mehr als 10 m³ am Tag aktiv. |
| Längerer Verbrauch | Der Sensor meldet wiederkehrende Impulse über mindestens drei Stunden, sofern die Pausen höchstens 120 Sekunden betragen (Standardwert). |
| Schwaches WLAN | Die Warnung wird unter −80 dBm aktiv. |
| Erwartete Nachzahlung | Die Warnung wird bei einer prognostizierten Nachzahlung von mehr als 50 € aktiv. |
| Offline | Der separate HA-Watchdog meldet den Ausfall nach 60 Sekunden ohne Heartbeat. |

Der Heartbeat ist ein regelmäßig gesendetes Lebenszeichen, das der ESP32 auch bei ausgeschalteter Heizung übermittelt. Für einen zuverlässigen Offline-Alarm, der auch bei Stromausfall des ESP32 funktioniert, ist der zusätzliche Home-Assistant-Watchdog vorgesehen.

## Updates

Lade die neueste `gaszaehler.yaml` herunter und übernimm deine bisherigen Board- und Puls-Einstellungen sowie deine Secrets. Sichere vor dem Update die Zählerstände. Wähle im ESPHome Device Builder **Install → Wirelessly** und lass den ESP32 während des Updates am Strom. Überprüfe anschließend den Zählerstand und die Verbindung.

Bei einem Wechsel von einer alten ungeschützten Installation auf die öffentliche Version kann einmal USB statt WLAN nötig sein. In der [Anleitung zu Updates und Datensicherung](docs/weitere-einstellungen.md#updates-und-datensicherung) findest du auch die Befehle für die Kommandozeile.

## Wenn etwas nicht funktioniert

| Problem | Erst mal prüfen |
|---|---|
| PC erkennt ESP32 nicht | Probiere ein anderes USB-Datenkabel oder einen anderen USB-Anschluss. |
| Gerät verbindet sich nicht mit WLAN | Kontrolliere den WLAN-Namen, das Passwort und ob der ESP32 genügend Empfang im 2,4-GHz-Netz hat. |
| HA findet das Gerät nicht | Prüfe die IP-Adresse und den API-Schlüssel. |
| Zähler zählt nicht | Prüfe auf der Werkbank die Anschlüsse GPIO4 und GND. Vergleiche auch den Impulsabgriff mit der Zählwerksvariante. |
| Falscher Verbrauch | Vergleiche die Pulsgröße mit dem Zähleraufdruck und kontrolliere mehrere echte Impulse. |
| Falsche Kosten | Kontrolliere, ob du den Preis in EUR statt Cent eingegeben hast. Prüfe auch den Grundpreis und den Umrechnungsfaktor. |
| Letzte Änderung vor Stunden | Wenn kein Gas fließt, ändert sich der Verbrauch nicht. Sieh auf den Heartbeat. |

Wenn du den Fehler damit nicht findest, hilft dir die [ausführliche Fehlerbehebung](docs/weitere-einstellungen.md#fehlerbehebung) weiter.

Bei Stromausfall verpasst der Leser Impulse; auch bei einem unerwarteten Neustart können noch nicht gespeicherte Impulse verloren gehen. Vergleiche den digitalen Stand regelmäßig mit dem echten Zähler. Bei Tarifänderungen werden angezeigte Kosten anhand des neuen Tarifs neu berechnet. Wenn du in den Wintermonaten mehr verbrauchst, als dein Abschlag abdeckt, heißt das nicht automatisch, dass du am Jahresende nachzahlen musst. In den [Details zu Berechnung und Messgrenzen](docs/weitere-einstellungen.md#wie-werden-verbrauch-und-kosten-berechnet) steht, wie die Werte zustande kommen.

## Feedback und Lizenz

Bei Codeänderungen prüft die [automatische ESPHome-CI](https://github.com/Ben1991/homeassistant-gaszaehler/actions/workflows/ci.yml) beide unterstützten Pulsgrößen und kompiliert die Firmware. Dazu verwendet sie eine festgelegte ESPHome-Version und fiktive Zugangsdaten. Die Prüfung ersetzt keinen Test am echten Zähler. Dependabot schlägt Updates für die CI-Abhängigkeiten vor.

Für die Weiterentwicklung mit KI-Assistenten enthält das Repository eine [AGENTS.md](AGENTS.md) mit Projektregeln und Hinweisen zur Prüfung von Änderungen.

Wenn du den Leser an einem anderen Zählermodell ausprobiert hast, freue ich mich über deine Erfahrungen in den [GitHub Issues](https://github.com/Ben1991/homeassistant-gaszaehler/issues). Nenne dabei bitte den Zählertyp, den Pulswert, die ESPHome-Version und gegebenenfalls anonymisierte Logs. Poste keine Seriennummern, Adressen, Passwörter oder privaten Vertragsdaten.

Der Quellcode steht wie beim [HVV-Anzeiger](https://github.com/Ben1991/hvv-anzeiger) unter **GPL-3.0-only mit Commons Clause v1.0** ([LICENSE](LICENSE)). Wegen der Verkaufsbeschränkung handelt es sich formal um *Source Available*, nicht um Open Source im [OSI-Sinn](https://opensource.org/definition). Kommerzielle Lizenzierung kann mit Ben1991 vereinbart werden; bei Code-Beiträgen gilt die [CLA](CLA.md), die manuell geprüft wird. Drittkomponenten behalten ihre eigenen Lizenzen.

Es gibt keine Garantie für Messgenauigkeit, Verfügbarkeit, Kompatibilität oder Prognosen. Für die Abrechnung sind der mechanische Gaszähler und die Rechnung des Versorgers maßgeblich.

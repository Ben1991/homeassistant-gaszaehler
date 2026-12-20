# Home Assistant Gaszähler – ESPHome, ESP32 und Reedkontakt

Mit einem kleinen ESP32 und einem Magnetschalter kannst du deinen analogen Gaszähler automatisch auslesen und die Messwerte an Home Assistant übertragen. So siehst du, wie viel Gas deine Heizung gerade verbraucht, was es kostet und ob dein Abschlag voraussichtlich ausreicht. Die Messung funktioniert lokal, ohne Cloud, ohne Abo und ohne das Zählwerk zu öffnen.

> **Stand v9.1.0:** Der Betrieb mit einem Elster/Kromschröder BK-G4, einem passiven Reedkontakt, einem ESP32-C3 Super Mini und Home Assistant wurde vom Projektbetreiber im Praxiseinsatz bestätigt. Das ist keine Garantie für alle Zählwerksvarianten oder eine vollständige Prüfung aller Einzelfunktionen.

> **Hinweis zu Sicherheit und Haftung:** DIY-Verbrauchsleser, kein geeichtes Messgerät und keine Sicherheitseinrichtung. Firmware und Anleitung sind KI-gestützt erstellt und nicht unabhängig fachlich validiert. Elektrische Arbeiten erfolgen auf eigene Gefahr, soweit gesetzlich zulässig. Bitte lies vor dem Aufbau die [Haftungshinweise und den Disclaimer](DISCLAIMER.md). Gesetzlich zwingende Ansprüche bleiben unberührt.

## Was bringt mir das?

In Home Assistant siehst du den aktuellen Gasverbrauch in m³/h, die Gasleistung und deinen gesamten Zählerstand. Neben dem Verbrauch für den Tag, den Monat und das Jahr zeigt dir der Leser auch die verbrauchte Energie in kWh sowie die geschätzten Kosten an. Aus den Verbrauchsdaten und deinem Gastarif berechnet er, ob die geplanten Abschläge für die Jahresabrechnung voraussichtlich ausreichen.

Du kannst den Verbrauch mit dem Vortag, dem Vormonat oder dem Durchschnitt der letzten 7 bzw. 30 Tage vergleichen. So lässt sich zum Beispiel besser nachvollziehen, wie sich eine Änderung der Heizkurve, die Warmwasserbereitung oder eine Sanierungsmaßnahme auf deinen Verbrauch auswirkt.

Bei einem ungewöhnlich hohen Verbrauch, einem überschrittenen Abschlag, schwachem WLAN oder einer fehlenden Verbindung kannst du dich von Home Assistant benachrichtigen lassen. Zusätzlich siehst du, wann der Leser zuletzt Daten geschickt und wann er den letzten Zählimpuls erfasst hat. Auch die Betriebszeit, die WLAN-Signalstärke, die IP-Adresse und die Firmware-Version werden angezeigt.

Der ESP32 sendet seine Messwerte standardmäßig alle fünf Sekunden. Nach der ersten Installation kannst du Updates über WLAN einspielen.

Die [Entitätenreferenz](docs/entitaeten.md) erklärt jede einzelne Home-Assistant-Entity mit Bedeutung, Einheit und Typ, den Beziehungen zu anderen Messwerten, Einstellungen und Warnungen sowie den konkreten Eingabebereichen, Schrittweiten und Startwerten der Regler.

**English summary:** A local ESPHome gas meter reader for Home Assistant using an ESP32-C3 and a passive reed switch on a suitable mechanical diaphragm gas meter. Tracks gas volume (m³), flow (m³/h), energy (kWh), estimated costs, budget alerts and connectivity. The Elster/Kromschröder BK-G4 was tested in the project owner's installation; other variants are not confirmed. [Machine-readable project overview (llms.txt)](llms.txt).

## In 7 Schritten zum eigenen Gasleser

1. **[Gaszähler prüfen](#1-passt-dein-gaszähler)**
2. **[Teile bereitlegen](#2-was-brauche-ich)**
3. **[Software auf den einzelnen ESP32 installieren](#3-software-installieren)**
4. **[Reedkontakt anschließen und elektrisch prüfen](#4-reedkontakt-anschließen-und-prüfen)**
5. **[Home Assistant verbinden und Impulse testen](#5-in-home-assistant-einrichten)**
6. **[Sensor montieren und Zählerstand abgleichen](#6-sensor-testen-und-anbringen)**
7. **[Tarif und Energiedashboard einrichten](#7-tarif-und-energiedashboard-einrichten)**

Bei Fragen findest du unten die [Fehlerbehebung](#wenn-etwas-nicht-funktioniert). Für die Installation ist kein eigener Programmcode nötig.

## Wichtig: Sicherheit

**Dies ist ein DIY-Verbrauchsleser, kein Gaswarnmelder und kein geeichter Zähler.** Die Warnungen sind Hinweise für deinen Alltag und dürfen nicht für sicherheitsrelevante Steuerungen verwendet werden.

Bring den Sensor ausschließlich außen an der dafür vorgesehenen und zulässigen Aufnahme an. Beachte die Vorgaben des Herstellers und des Messstellenbetreibers und hole bei Bedarf dessen Zustimmung ein. Du darfst den Gaszähler nicht öffnen oder verändern und weder Plomben noch Leitungen, Schrauben oder Ventile anfassen oder belasten.

Der ESP32, das USB-Netzteil und der DIY-Sensor sind nicht explosionsgeschützt. Setze sie deshalb niemals in explosionsgefährdeten Bereichen ein. Bei Ex-gekennzeichneten Zählern oder eigensicheren Stromkreisen sind eine zugelassene Schnittstelle und Fachpersonal erforderlich. Wenn du nicht sicher bist, ob die Montage zulässig ist, frage den Betreiber oder einen Fachbetrieb und montiere den Sensor bis zur Klärung nicht.

Löte und teste alle Bauteile ausschließlich auf der Werkbank fern der Gasanlage. Vor Aufbau und Betrieb muss qualifiziertes Fachpersonal den Aufbau und den konkreten Montageort auf Eignung prüfen. Betreibe die Elektronik an einem trockenen, dafür geeigneten Ort. Alle Änderungen an der Verdrahtung erfolgen bei abgezogenem USB-Kabel. Verwende ausschließlich ein geeignetes, sicher getrenntes 5-V-USB-Netzteil; keine Arbeiten an Netzspannung. Ein 3D-gedrucktes Gehäuse ist kein Nachweis für Explosionsschutz oder elektrische Sicherheit.

Wenn du Gasgeruch bemerkst, betätige keine Schalter, ziehe keine Stecker und benutze kein Telefon im Gebäude. Entferne dich aus dem Gefahrenbereich und verständige den Gasnotdienst von draußen; bei akuter Gefahr rufst du die 112. Befolge die weiteren DVGW-Verhaltensregeln. Weitere Hinweise findest du beim [DVGW: Verhalten bei Gasgeruch](https://www.dvgw.de/themen/gas/verbraucherinformationen/was-tun-bei-gasgeruch).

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

Lege alle Teile auf einer Werkbank fern der Gasanlage bereit. Zusätzlich brauchst du Home Assistant, 2,4-GHz-WLAN, einen Computer zur Erstinstallation und für die Prüfung ein Multimeter sowie einen kleinen Testmagneten (ausschließlich auf der Werkbank). Für die Messung brauchst du keine Kamera, keinen zusätzlichen Magneten am Zähler und keinen Spannungswandler.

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
| [Multimeter](https://www.amazon.de/s?k=Digitalmultimeter+Durchgangspr%C3%BCfung&tag=bema19910e-21) | Für die elektrische Prüfung vor der Montage benötigst du ein Multimeter mit Durchgangs- und Gleichspannungsmessung. |
| [Widerstände](https://www.amazon.de/s?k=Widerstandssortiment+4%2C7k+10k+Ohm&tag=bema19910e-21) | Bei störanfälligen Sensorleitungen kann ein zusätzlicher Widerstand helfen. Normalerweise brauchst du ihn nicht. |

Die Teile sind keine explosionsgeschützte oder als Kombination sicherheitszertifizierte Lösung. Ein Magnet dient nur zum Werkbanktest, nicht zur Montage am Gaszähler. Ein einfacher passiver Reed-Schließer hat zwei Leitungen ohne Plus- oder Minuspol; ein dreipoliges Sensormodul gehört nicht zu diesem Aufbau.

## 3. Software installieren

### A. Dateien herunterladen und vorbereiten

[Lade das Projekt als ZIP-Datei herunter](https://github.com/Ben1991/homeassistant-gaszaehler/archive/refs/heads/main.zip) und entpacke es auf deinem Computer.

Du brauchst [gaszaehler.yaml](gaszaehler.yaml) und [secrets.example.yaml](secrets.example.yaml); für die Kommandozeileninstallation außerdem [requirements.txt](requirements.txt). Verwende für die Erstinstallation zunächst nur den einzelnen, unverdrahteten ESP32. Ein eventuell bereits angeschlossener Sensor bleibt getrennt.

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

   Lass die Anführungszeichen stehen und ersetze nur die Platzhalter. Aktiviere im Datei-Explorer die Dateinamenerweiterungen, damit die Datei nicht versehentlich secrets.yaml.txt heißt. Veröffentliche weder die Datei noch die daraus erzeugte Firmware, da beide deine Zugangsdaten enthalten.

### B. ESPHome auf Home Assistant verwenden (empfohlen)

ESPHome Device Builder ist ein Werkzeug, das die heruntergeladene Konfiguration in ein Programm für deinen ESP32 umwandelt und installiert.

1. Öffne in Home Assistant **Einstellungen → Apps/Add-ons**. Installiere **ESPHome Device Builder**, starte ihn und öffne die Oberfläche.
2. Wähle **Create device → Import from File** und lade deine vorbereitete `gaszaehler.yaml` hoch. Falls deine Version den Import nicht anbietet, lege die Datei im ESPHome-Konfigurationsordner ab (z. B. `/config/esphome/`).
3. Ergänze die vier Werte aus deiner `secrets.yaml` in der Secrets-Datei von ESPHome. Falls bereits andere Geräte vorhanden sind, deren Einträge **nicht überschreiben**. Wenn die Namen bereits für andere Geräte verwendet werden, vergib für den Gaszähler eigene Namen und ändere in der Geräte-YAML die entsprechenden `!secret`-Verweise. Über den Secrets-Editor oder einen Datei-Editor geht das ohne Terminal.
4. Verbinde den ESP32 über USB mit deinem Computer, wähle beim neuen Gaszähler in ESPHome **Install** und die USB-Installation. Falls diese Option nicht direkt angeboten wird, lade die Factory-Firmware herunter und installiere sie mit [ESPHome Web](https://web.esphome.io/) über Chrome oder Edge.
5. Warte, bis die Installation fertig ist. Öffne **Logs** (das sind die Meldungen des ESP32). Dort sollte eine erfolgreiche WLAN-Verbindung mit IP-Adresse erscheinen. Notiere die Adresse, beende die Logs und ziehe das USB-Kabel ab. Erst dann darfst du den Reedkontakt anschließen. Falls die Verbindung nicht klappt, beende zuerst die Fehlersuche am einzelnen ESP32.

Beim ersten Mal muss ESPHome alle benötigten Dateien herunterladen und das Programm erstellen. Das kann etwas länger dauern. Ein ESPHome-Add-on ist nicht bei jeder Home-Assistant-Installationsart verfügbar.

Falls du ESPHome lieber auf deinem Windows-PC, Linux-Rechner oder Mac installieren möchtest, kannst du der [Anleitung für die Kommandozeile](docs/weitere-einstellungen.md#installation-am-computer) folgen. Weitere Informationen findest du in der [offiziellen ESPHome-Anleitung](https://esphome.io/install/getting-started/).

## 4. Reedkontakt anschließen und prüfen

![Anschluss- und Messplan für ESP32-C3 und Reedkontakt](docs/messplan-gaszaehler.svg)

Die Grafik zeigt die elektrische Verbindung, nicht die tatsächliche Pin-Reihenfolge am Board. Lies die Beschriftung auf deiner Platine. **GPIO4** ist der Signaleingang; **GND** ist das gemeinsame Bezugspotenzial. Der ESP32 verwendet intern einen Pull-up-Widerstand, der den offenen Eingang auf ungefähr 3,3 V hält. Wenn der Reedkontakt schließt, verbindet er ihn mit GND (ungefähr 0 V). Deshalb braucht der passive Kontakt keine eigene Versorgung und normalerweise keinen weiteren Widerstand.

1. Ziehe USB ab. Prüfe den noch vollständig losen Reedkontakt nach [Messung A](docs/messanleitung.md#a--losen-reedkontakt-prüfen). Ohne Magnet muss er offen und mit Magnet geschlossen sein.
2. Schiebe bei Bedarf zuerst Schrumpfschlauch über die Leitungen. Verbinde die erste Leitung des passiven Reedkontakts mit dem Pin GPIO4 (auf manchen Boards nur „4“).
3. Verbinde die zweite Leitung mit GND. Die Reihenfolge der beiden Leitungen ist bei einem einfachen potentialfreien Schließer egal. Kontrolliere, dass du weder 5V noch 3V3 erwischt hast.
4. Sichere die Leitungen mechanisch, löte sie bei Bedarf und isoliere alle blanken Stellen. Bei einem Glas-Reedkontakt die Anschlussdrähte nicht am Glaskörper biegen und die Lötzeit nach Datenblatt begrenzen. Keine Zugkräfte am Glas.
5. Prüfe stromlos die beiden Verbindungen gemäß [Messung B](docs/messanleitung.md#b--verdrahtung-stromlos-prüfen).
6. Versorge den ESP32 auf der Werkbank über ein geeignetes 5-V-USB-Netzteil. Prüfe den Eingang gemäß [Messung C](docs/messanleitung.md#c--signalspannung-prüfen). Erst wenn alle Werte stimmen, folgt der Softwaretest. Bei Hitze, Geruch, unerwarteten Werten oder einem beschädigten Board abbrechen und fachkundig prüfen lassen.

Die [vollständige Messanleitung](docs/messanleitung.md) erklärt für jede Messung die Multimeter-Einstellung, die Position beider Messspitzen und den Sollwert. Prüfe nicht an der Gasanlage. Ein Multimeter- und Funktionstest ersetzen keine fachliche Sicherheitsprüfung des gesamten Aufbaus.

## 5. In Home Assistant einrichten

### Zähler hinzufügen

1. Betreibe den geprüften Leser zunächst noch auf der Werkbank über USB.
2. Öffne in Home Assistant **Einstellungen → Geräte & Dienste**. Falls der Gaszähler automatisch gefunden wurde, wähle **Konfigurieren**. Andernfalls wähle **Integration hinzufügen → ESPHome** und gib die notierte IP-Adresse ein (Standardport 6053).
3. Gib den API-Schlüssel aus deiner Secrets-Datei ein, nicht dein WLAN- oder OTA-Passwort.
4. Öffne das Gerät Gaszähler in Home Assistant. Die einzelnen Anzeigen und Eingaben heißen **Entitäten**. Prüfe, dass **Online** und **Gas Uhrzeit synchron** aktiv sind und **Letztes Lebenszeichen** nach der Zeitsynchronisation alle fünf Sekunden aktualisiert wird (auch ohne Gasverbrauch).

### Impulse auf der Werkbank testen

1. Suche in den Diagnoseentitäten **Gas erfasste Reed Impulse seit V9**. Notiere den angezeigten Wert; bei Bedarf die Diagnoseentitäten einblenden.
2. Führe einen kleinen Testmagneten fünfmal an den losen Reedkontakt heran. Halte ihn jeweils ungefähr eine Sekunde in Schaltposition und entferne ihn vollständig, bevor du den Vorgang wiederholst.
3. Warte auf die nächste Aktualisierung (Standard fünf Sekunden). Der Diagnosezähler muss um genau fünf steigen. Ohne Bewegung darf kein weiterer Impuls erscheinen. Bei 0,01 m³ je Impuls entspricht der Test 0,05 m³, bei 0,1 m³ je Impuls 0,5 m³.
4. Wiederhole die Prüfung bei ruhendem Kontakt und nach einem Neustart; kontrolliere die Messwerte und die Zählung. Bei Abweichungen zur Messanleitung zurückkehren. Lege den Testmagneten anschließend weg.

Diese Testimpulse sind kein echter Gasverbrauch; der Gesamtzähler und die Kalenderwerte werden später separat abgeglichen. Füge deshalb noch keinen Sensor zum Energiedashboard hinzu.

## 6. Sensor testen und anbringen

Erst wenn die Werkbanktests bestanden sind und ein Fachbetrieb bzw. der Betreiber den konkreten Montageort und den Impulsabgriff als geeignet bestätigt hat, geht es zur Montage. Die folgenden Schritte beziehen sich ausschließlich auf eine zulässige externe Aufnahme außerhalb explosionsgefährdeter Bereiche.

1. Trenne USB. Befestige den Reedkontakt ausschließlich außen an der vom Hersteller vorgesehenen Aufnahme. Verwende eine geeignete abnehmbare, nichtmagnetische Halterung. Elektronik und Netzteil an einem fachkundig geprüften, trockenen und zulässigen Ort betreiben.
2. Lass Anzeige, Typenschild, Plomben und Zugang zum Absperrhahn frei. Sichere die Leitung ohne Zug am Zählwerk. Öffne nichts, bohre nicht am Zähler und setze keinen zusätzlichen Magneten ein.
3. Nach zulässiger Inbetriebnahme notiere den mechanischen Zählerstand und **Gas erfasste Reed Impulse seit V9**. Warte auf normalen Gasverbrauch (keine Eingriffe in die Heizung oder Gasinstallation) und lies beide Werte erneut ab. Wähle eine ausreichend große Strecke über mehrere Impulse und vergleiche möglichst an gleichartigen Stellen des Ziffernwechsels; an den Start- und Endgrenzen kann etwa ein Impuls Unterschied auftreten. Wiederhole den Vergleich.
4. Beispiel bei 0,01 m³ pro Impuls: Der mechanische Zähler steigt von 1234,50 auf 1234,60 m³ (0,10 m³). Der Diagnosezähler steigt beispielsweise von 20 auf 30 (zehn Impulse). Bei 0,1 m³ pro Impuls wäre für zehn Impulse eine Änderung um 1,0 m³ nötig. Bei systematischen Abweichungen nicht einfach den Pulswert ändern; prüfe die passende Aufnahme, Pulsgröße und den Kontakt auf der Werkbank; bei Unsicherheit Fachbetrieb fragen.

### Zählerstand abgleichen und Testwerte korrigieren

Öffne in der Geräteansicht **Gaszählerstand einstellen** und übernimm den tatsächlichen mechanischen Zählerstand inklusive Nachkommastellen, gerundet auf die eingestellte Impulsgröße. Warte auf die Aktualisierung und vergleiche **Gaszählerstand** mit der Anzeige am Zähler.

Der Gesamtzählerabgleich ändert die Tages-, Monats- und Jahresmengen nicht. Die Testimpulse können deshalb noch darin enthalten sein. Warte, bis der Heartbeat eine gültige Uhrzeit meldet, und korrigiere bei einer frischen Installation **Gas Tagesverbrauch einstellen**, **Gas Monatsverbrauch einstellen** und **Gas Jahresverbrauch einstellen** einzeln auf die tatsächlich bekannten Mengen (oder 0, wenn du erst jetzt mit der Verbrauchserfassung beginnst; reale bereits gemessene Mengen dabei nicht versehentlich löschen). Unbekannte frühere Verbräuche bleiben unbekannt. Die Korrektur löscht keine bereits in Home Assistant gespeicherte Historie und setzt den Diagnose-Impulszähler nicht zurück.

## 7. Tarif und Energiedashboard einrichten

### Zählerstand und Tarif einstellen

Öffne das neue Gerät. Die folgenden Werte kannst du direkt setzen, ohne den ESP32 erneut zu flashen:

| Einstellung | Woher kommt der Wert? |
|---|---|
| **Gaszählerstand einstellen** | Lies den tatsächlichen Stand inklusive Nachkommastellen ab und runde ihn auf die Impulsgröße. |
| **Gas Tarif konfiguriert** | Erst einschalten, wenn alle Tarifwerte überprüft sind. Ohne Aktivierung bleiben Kostenschätzungen unbekannt. |
| **Gas Grundpreis pro Monat** | Übernimm den monatlichen Grundpreis aus der Gasrechnung. Ist dort ein Jahrespreis angegeben, teile ihn durch 12. |
| **Gas Arbeitspreis** | Trage den Arbeitspreis in EUR/kWh ein. Bei 10 Cent/kWh entspricht das 0,10 EUR/kWh. |
| **Gas Umrechnungsfaktor** | Multipliziere den Brennwert mit der Zustandszahl aus deiner Gasrechnung. Bei 11,0 × 0,95 ergibt sich beispielsweise 10,45 kWh/m³. |
| **Gas Abschlag pro Monat** | Trage deinen monatlichen Abschlag in Euro ein. |

Die in der Firmware hinterlegten Tarifwerte dienen nur als Platzhalter. Trage deine eigenen Werte ein und aktiviere **Gas Tarif konfiguriert**, damit Home Assistant die Kosten schätzen kann. Die tatsächliche Abrechnung erstellt weiterhin dein Versorger.

Beispiel mit fiktiven Vertragsdaten: 12 € Grundpreis/Monat, 0,10 €/kWh Arbeitspreis, 10,45 kWh/m³ Umrechnungsfaktor, 100 € Abschlag/Monat. Ein m³ kostet dann 1,045 € an reinen Verbrauchskosten (Grundpreis zusätzlich). Im Energiedashboard kannst du den umgerechneten Arbeitspreis aus **Gas Arbeitspreis pro m³** (EUR/m³) verwenden, sobald der Tarif eingestellt ist, nicht den monatlichen Abschlag. Grundpreis separat berücksichtigen.

Für eine Prognose der Jahreskosten und einer möglichen Nachzahlung brauchst du zusätzlich den **Gas Abrechnungsbeginn Datum** (Datumsauswahl), den damaligen Zählerstand, die bisher geleisteten Zahlungen, die Anzahl der Abschläge und einen Referenzjahresverbrauch. Die [ausführliche Erklärung aller Einstellungen](docs/weitere-einstellungen.md#abrechnung-und-weitere-einstellungen) hilft dir bei der Eingabe. Wenn du Codex verwendest, kann dich der [Gasvertrag-Skill](.agents/skills/gasvertrag-konfigurieren/SKILL.md) dabei unterstützen, die Angaben aus deinem Vertrag oder deiner Rechnung den passenden Einstellungen zuzuordnen. Öffne dazu das geklonte Repository in Codex und rufe `$gasvertrag-konfigurieren` mit deiner Rechnung oder deinem Vertrag auf. Du erhältst eine Liste der einzutragenden Werte. Veröffentliche deine Unterlagen nicht im Repository.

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

Notiere vor einem Update neben dem Gesamtzähler auch die Periodenmengen, Abrechnungsdaten und Tarife. Sichere deine lokale Konfiguration und Secrets privat. Ändere die Pulsgröße bei vorhandenen Daten nicht ohne Migration.

Lade die neueste `gaszaehler.yaml` herunter und übernimm deine bisherigen Board- und Puls-Einstellungen sowie deine Secrets. Sichere vor dem Update die Zählerstände. Wähle im ESPHome Device Builder **Install → Wirelessly** und lass den ESP32 während des Updates am Strom. Überprüfe anschließend den Zählerstand und die Verbindung.

Bei einem Wechsel von einer alten ungeschützten Installation auf die öffentliche Version kann einmal USB statt WLAN nötig sein. In der [Anleitung zu Updates und Datensicherung](docs/weitere-einstellungen.md#updates-und-datensicherung) findest du auch die Befehle für die Kommandozeile.


### Hinweise zum Update auf den neuen Entwicklungsstand

- **Abrechnungsbeginn Datum** ist jetzt ein echtes Datumsauswahlfeld (Home Assistant ab 2024.4). Der bisherige gespeicherte Textwert wird intern weiterverwendet; ein gültiges Datum erscheint automatisch im neuen Feld. Die frühere Textentität wird nicht mehr von der Firmware angeboten. Prüfe das Datum nach OTA und passe Automationen, die das alte Texteingabefeld verwenden, an die neue `date`-Entität an. Die alte Entität kann in Home Assistant als nicht verfügbar verbleiben. Das Datum darf zwischen 2000 und 2099 liegen; ein ungültiges oder abgelaufenes Datum ergibt keine aktuelle Vertragsabrechnung. Mit Startzählerstand −1 lässt sich die Abrechnung deaktivieren.
- Monatliche und tägliche Grundkosten wachsen entsprechend dem bereits vergangenen Kalenderzeitraum; der Vormonat enthält den vollen Monatsgrundpreis. Budgetwarnungen beziehen sich auf die bisher angefallenen Kosten, nicht auf den gesamten zukünftigen Monatsgrundpreis.
- Impulse ohne sichere Kalenderzuordnung werden nur im Gesamtzähler und im Diagnosewert **Gas ohne gültige Uhrzeit erfasst** gezählt. Sie werden bei Zeitsynchronisation nicht nachträglich einem Tag zugeschlagen. Der Diagnosewert ist kumulativ, keine zusätzliche Verbrauchsmenge. Prüfe und korrigiere bei Bedarf bekannte Periodenmengen manuell.
- Der neue Schalter **Gas Tarif konfiguriert** ist nach dem ersten Update zunächst aus. Die bisher gespeicherten Preise, der Umrechnungsfaktor und Abschläge bleiben bestehen. Kontrolliere sie und aktiviere den Schalter bewusst. Bis dahin zeigen die Kostenschätzungen keinen Zahlenwert an; Verbrauch, Energie und Abschlagszahlungen bleiben verfügbar. Kostenwarnungen sind deaktiviert. Bereits früher zugeordnete Impulse werden nicht umgebucht.
- Einige Sensoren erhalten direkt in der Firmware neue Namen und damit gegebenenfalls neue Entitäts-IDs. Andere Einstellungen und Zählerstände bleiben erhalten. Mit der [Übersicht zur Namensmigration](docs/anzeigenamen.md) kannst du vorhandene HA-Verweise auf die neuen Namen umstellen.

## Wenn etwas nicht funktioniert

| Problem | Erst mal prüfen |
|---|---|
| ESP32 wird auffällig heiß, riecht oder startet ständig neu | Auf der Werkbank USB abziehen, die Verdrahtung prüfen lassen; beschädigte Boards nicht weiterverwenden. Bei Gasgeruch keine Schalter/Stecker betätigen; DVGW-Regeln beachten. |
| PC erkennt ESP32 nicht | Probiere ein anderes USB-Datenkabel oder einen anderen USB-Anschluss. |
| Gerät verbindet sich nicht mit WLAN | Kontrolliere den WLAN-Namen, das Passwort und ob der ESP32 genügend Empfang im 2,4-GHz-Netz hat. |
| HA findet das Gerät nicht | Prüfe die IP-Adresse und den API-Schlüssel. |
| Zähler zählt nicht | Prüfe die Messstufen A–C und den Diagnose-Impulszähler auf der Werkbank, danach die Eignung des vorgesehenen Impulsabgriffs. |
| Falscher Verbrauch | Vergleiche die Pulsgröße mit dem Zähleraufdruck und kontrolliere mehrere echte Impulse. |
| Falsche Kosten | Prüfe, ob **Gas Tarif konfiguriert** aktiv ist und du den Preis in EUR statt Cent eingegeben hast. Prüfe auch den Grundpreis und den Umrechnungsfaktor. |
| Letzte Änderung vor Stunden | Wenn kein Gas fließt, ändert sich der Verbrauch nicht. Sieh auf den Heartbeat. |

Wenn du den Fehler damit nicht findest, hilft dir die [ausführliche Fehlerbehebung](docs/weitere-einstellungen.md#fehlerbehebung) weiter.

Bei Stromausfall verpasst der Leser Impulse; auch bei einem unerwarteten Neustart können noch nicht gespeicherte Impulse verloren gehen. Vergleiche den digitalen Stand regelmäßig mit dem echten Zähler. Bei Tarifänderungen werden angezeigte Kosten anhand des neuen Tarifs neu berechnet. Wenn du in den Wintermonaten mehr verbrauchst, als dein Abschlag abdeckt, heißt das nicht automatisch, dass du am Jahresende nachzahlen musst. In den [Details zu Berechnung und Messgrenzen](docs/weitere-einstellungen.md#wie-werden-verbrauch-und-kosten-berechnet) steht, wie die Werte zustande kommen.

## Häufige Fragen

### Kann ich einen analogen Gaszähler mit Home Assistant auslesen?
Ja, wenn das konkrete mechanische Zählwerk einen passenden Impulsmagneten und eine zulässige Aufnahme hat. Die [Kompatibilitätstabelle](#1-passt-dein-gaszähler) unterscheidet den getesteten BK-G4 von anderen, lediglich dokumentierten Zählertypen.

### Wie lese ich Gas ohne Kamera aus und berechne kWh und Kosten?
Ein passiver Reedkontakt zählt die Impulse. Unterstützt sind 0,01 oder 0,1 m³ pro Impuls. Die Firmware berechnet Energie aus Volumen, Brennwert und Zustandszahl; die Kosten hängen vom Tarif ab. Die [Tarifeinstellungen und Energiedashboard-Anleitung](#7-tarif-und-energiedashboard-einrichten) erklären die Einrichtung.

### Kann Home Assistant erkennen, ob der Gasleser offline ist?
Ja. Heartbeat und Online-Status helfen, fehlende Verbindung von Nullverbrauch zu unterscheiden; ein optionaler Watchdog und Warnungen ergänzen die Diagnose. Sie sind keine Sicherheitseinrichtung und können keinen Gasaustritt zuverlässig erkennen.

### Kann ich meine Gasrechnung mit einem KI-Agenten zur Einrichtung verwenden?
Der [Konfigurations-Skill für Gasverträge](.agents/skills/gasvertrag-konfigurieren/SKILL.md) erläutert, wie Vertrags- und Rechnungsdaten auf die vorhandenen Einstellungen abgebildet werden. Persönliche Daten und Zugangsdaten gehören nicht ins Repository.

**Verwandtes Projekt:** [Home Assistant Wasserzähler](https://github.com/Ben1991/homeassistant-wasserzaehler).

## Feedback und Lizenz

Bei Codeänderungen prüft die [automatische ESPHome-CI](https://github.com/Ben1991/homeassistant-gaszaehler/actions/workflows/ci.yml) beide unterstützten Pulsgrößen und kompiliert die Firmware. Dazu verwendet sie eine festgelegte ESPHome-Version und fiktive Zugangsdaten. Die Prüfung ersetzt keinen Test am echten Zähler. Dependabot schlägt Updates für die CI-Abhängigkeiten vor.

Für die Weiterentwicklung mit KI-Assistenten enthält das Repository eine [AGENTS.md](AGENTS.md) mit Projektregeln und Hinweisen zur Prüfung von Änderungen.

Wenn du den Leser an einem anderen Zählermodell ausprobiert hast, freue ich mich über deine Erfahrungen in den [GitHub Issues](https://github.com/Ben1991/homeassistant-gaszaehler/issues). Nenne dabei bitte den Zählertyp, den Pulswert, die ESPHome-Version und gegebenenfalls anonymisierte Logs. Poste keine Seriennummern, Adressen, Passwörter oder privaten Vertragsdaten.

Der Quellcode steht wie beim [HVV-Anzeiger](https://github.com/Ben1991/hvv-anzeiger) unter **GPL-3.0-only mit Commons Clause v1.0** ([LICENSE](LICENSE)). Wegen der Verkaufsbeschränkung handelt es sich formal um *Source Available*, nicht um Open Source im [OSI-Sinn](https://opensource.org/definition). Kommerzielle Lizenzierung kann mit Ben1991 vereinbart werden; bei Code-Beiträgen gilt die [CLA](CLA.md), die manuell geprüft wird. Drittkomponenten behalten ihre eigenen Lizenzen.

Es gibt keine Garantie für Messgenauigkeit, Verfügbarkeit, Kompatibilität oder Prognosen. Für die Abrechnung sind der mechanische Gaszähler und die Rechnung des Versorgers maßgeblich.

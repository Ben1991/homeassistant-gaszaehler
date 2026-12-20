# Messanleitung – Gaszähler mit passivem Reedkontakt

[← Zurück zur Einsteigeranleitung](../README.md)

Diese Anleitung gilt ausschließlich für den ESP32-C3 Super Mini mit der Firmware V9.1 und einem potentialfreien Reed-Schließer (NO, zwei Leitungen ohne eigene Spannungsversorgung). Alle Tests finden auf der Werkbank fern der Gasanlage statt. Die Prüfungen sind keine fachliche Sicherheitsfreigabe. Bei Unsicherheit hilft qualifiziertes Fachpersonal. Lies den [Disclaimer](../DISCLAIMER.md).

![Anschluss- und Messplan](messplan-gaszaehler.svg)

## Multimeter vorbereiten

- Schwarzer Stecker in **COM**, roter in **V/Ω** (oft mit weiteren Symbolen). Nicht in A oder mA stecken.
- **Durchgang:** Schallwellen-/Lautsprechersymbol; alternativ Widerstand Ω mit automatischer Bereichswahl oder 200 Ω. Bei offenem Kontakt zeigt der Widerstandsmesser meist OL bzw. Überlauf an.
- **Gleichspannung:** V mit durchgezogener und gestrichelter Linie (DC V), z. B. 20 V oder automatische Bereichswahl. Nicht V~ (Wechselspannung).
- Widerstand und Durchgang ausschließlich stromlos messen. Vor dem Umschalten auf diese Messarten USB und sämtliche anderen Stromquellen abziehen, Entladung abwarten. Bei unklarer Restspannung nicht fortfahren. Spannungsmessungen nur an der vorgesehenen Kleinspannung.
- Vor der ersten Durchgangsmessung die Spitzen aneinanderhalten: Piepen bzw. nahezu 0 Ω. Ohne Kontakt: kein Piepen bzw. OL. So kontrollierst du das Messgerät selbst.

## A – losen Reedkontakt prüfen

Der Reedkontakt darf bei diesen Messungen noch mit keinem ESP32 verbunden sein. Verwende nur einen kleinen Testmagneten fern der Gasanlage.

| Nr. | Messmodus | Schwarz (COM) | Rot (V/Ω) | Sollwert |
|---|---|---|---|---|
| A1 | Durchgang / Ω | M1, Reed-Leitung 1 | M2, Reed-Leitung 2 | Ohne Magnet: kein Piepen / OL. |
| A2 | Durchgang / Ω | M1 | M2 | Mit Magnet: Piepen / nahe 0 Ω. |
| A3 | Durchgang / Ω | M1 | M2 | Magnet entfernt: kein Piepen / OL. |

A2/A3 fünfmal wiederholen. Das Ergebnis muss in jeder Stellung stabil sein. Falls der Kontakt ohne Magnet bereits geschlossen ist, handelt es sich möglicherweise um einen Öffner (NC), eine andere Schaltung oder einen defekten Kontakt. Nicht anschließen, bis die Ausführung geklärt ist. Keine aktiven Module, Fremdspannungen oder unbekannten Anschlussleitungen verwenden.

**Weiter:** Erst nach bestandener Stufe A die beiden Leitungen gemäß [Lötanleitung](../README.md#4-reedkontakt-anschließen-und-prüfen) verbinden.

## B – Verdrahtung stromlos prüfen

USB abziehen. Keine weiteren Spannungsquellen anschließen. Warte, bis die Platine entladen ist; prüfe B1/B2 vor jeder Durchgangsmessung. Kontrolliere die Pin-Beschriftung am tatsächlichen Board, nicht anhand der räumlichen Position in der Zeichnung.

| Nr. | Messmodus | Schwarz (COM) | Rot (V/Ω) | Sollwert |
|---|---|---|---|---|
| B1 | DC V / 20 V | M4, ESP-GND | M3, ESP-GPIO4 | Nahe 0 V, Gerät stromlos. |
| B2 | DC V / 20 V | M4 | M5, ESP-3V3 | Nahe 0 V, Gerät stromlos. |
| B3 | Durchgang / Ω | M1, Reed-Leitung 1 an zugänglicher Lötstelle | M3, GPIO4 | Durchgang der direkten Leitung, nahe 0 Ω. |
| B4 | Durchgang / Ω | M2, Reed-Leitung 2 an zugänglicher Lötstelle | M4, GND | Durchgang der direkten Leitung, nahe 0 Ω. |

Falls die Sensoranschlüsse vollständig isoliert sind, prüfe B3/B4 vor dem Schrumpfen bei abgezogener Versorgung und kontrolliere anschließend die unveränderte Verbindung visuell. Widerstand zwischen GPIO4 und GND bei angebautem ESP32 ist wegen der internen Schaltung kein verlässlicher Nachweis für einen offenen Reedkontakt. Dafür ist Stufe A vorgesehen. Kontrolliere zusätzlich, dass keine Lötbrücke zu einem Nachbarpin, 3V3 oder 5V besteht. Keine blanken Stellen lassen.

## C – Signalspannung prüfen

Die Firmware muss bereits installiert sein; sie schaltet den internen Pull-up am GPIO4 ein. Schließe erst nach bestandener Stufe B das USB-Kabel eines geeigneten 5-V-USB-Netzteils an. Auf der Werkbank bleiben, nicht am Gaszähler messen.

| Nr. | Messmodus | Schwarz (COM) | Rot (V/Ω) | Sollwert |
|---|---|---|---|---|
| C1 | DC V / 20 V | M4, GND | M5, 3V3 | Etwa 3,3 V (3,15–3,45 V als praktischer Prüfbereich). |
| C2 | DC V / 20 V | M4 | M3, GPIO4 | Ohne Magnet: nahe C1, mindestens 2,8 V, nicht höher als C1 abgesehen von Messgerätetoleranz. |
| C3 | DC V / 20 V | M4 | M3 | Mit Magnet: 0 bis 0,3 V. |
| C4 | DC V / 20 V | M4 | M3 | Magnet weg: wieder wie C2. |

C3/C4 fünfmal wiederholen. Die genannten Bereiche sind praktische Richtwerte für diesen Aufbau, keine umfassenden Datenblatt-Grenzwerte. Halte die schwarze Spitze auf GND, berühre mit der roten nur den jeweils genannten Pin. Keine benachbarten Pins überbrücken. Falls kein sicher zugänglicher Messpunkt vorhanden ist, die Versorgung trennen und fachkundige Hilfe hinzuziehen. Bei abweichenden Werten, auffälliger Wärme, Geruch oder instabiler Verbindung sofort auf der Werkbank ausschalten und den Fehler klären; ein beschädigtes Board nicht weiter benutzen.

## D – Home Assistant und Impulsprüfung

Erst wenn A–C plausibel sind, [Home Assistant verbinden und den Impulstest durchführen](../README.md#5-in-home-assistant-einrichten). Fünf langsame vollständige Betätigungen (je eine Sekunde geschlossen und anschließend vollständig öffnen) müssen genau fünf zusätzliche erkannte Impulse ergeben. Ohne weitere Bewegung darf der Zähler nicht weiter steigen. Wiederhole die Prüfung nach Neustart; kontrolliere auch, dass der Heartbeat ohne Impulse weiterläuft. Der Diagnosezähler darf die Testimpulse behalten; korrigiere den echten Zählerstand und Kalenderwerte separat vor Aufnahme ins Energiedashboard.

## Häufige Fehler

| Beobachtung | Mögliche Ursache / nächster Schritt |
|---|---|
| Reedkontakt piept immer | Test mit entferntem Magneten wiederholen; möglichen Öffner, Kurzschluss oder Defekt klären. |
| Reedkontakt piept nie | Prüfe Messgerät, Leitungen, passenden Schließer und Testmagneten; keine externe Spannung anschließen. |
| GPIO4 bleibt bei 0 V | USB abziehen, Verdrahtung auf Kurzschluss prüfen, Stufe A wiederholen. |
| GPIO4 bleibt bei 3,3 V | Reedkontakt schließt nicht, GND fehlt oder Verbindung unterbrochen; Stufe A und B wiederholen. |
| GPIO4 zeigt 5 V oder mehr | Sofort auf der Werkbank abschalten. Fremdspannung oder falscher Pin; ESP32 kann beschädigt sein. |
| Zu viele Impulse | Wackelkontakt oder Störung möglich. Magnet vollständig entfernen, Leitungen prüfen; Filter nicht blind ändern. |
| Kein Ausschlag trotz Montage | Nur normale Zählerbewegung beobachten, zugelassenen Impulsabgriff vom Betreiber/Fachbetrieb prüfen lassen. Kein zusätzlicher Magnet am Gaszähler. |

**Vor der Montage:** Ein Fachbetrieb bzw. der Betreiber muss die Eignung des Aufstellorts und Impulsabgriffs klären; der DIY-Aufbau ist nicht explosionsgeschützt. Ein Multimeter erfasst schnelle Signalspitzen nicht zuverlässig und ersetzt keine Sicherheits-, Dauer- oder Temperaturprüfung. Elektronik nicht allein aufgrund bestandener A–D unüberwacht betreiben.

[ESPHome Pulse Meter](https://esphome.io/components/sensor/pulse_meter/) · [Espressif GPIO-Dokumentation](https://docs.espressif.com/projects/esp-idf/en/latest/esp32c3/api-reference/peripherals/gpio.html) · [DVGW: Gasgeruch](https://www.dvgw.de/themen/gas/verbraucherinformationen/was-tun-bei-gasgeruch/)

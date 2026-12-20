# Entitäten – Gaszähler

Die Tabelle dokumentiert alle von der ESPHome-Konfiguration veröffentlichten Entitäten und die separat installierbaren HA-Watchdog-Helfer. Interne Rohimpulszähler und Variablen werden absichtlich nicht als eigene HA-Entität angeboten. Standardwerte und Einheiten stammen aus der YAML; WLAN-Signal und Betriebszeit bekommen ihre Metadaten vom ESPHome-Plattformstandard.

## Was gehört ins Dashboard?

- **Gesamtzähler:** Gaszählerstand, m³, Geräteklasse `gas`, Zustandsklasse `total_increasing`. Nur diesen fortlaufenden Volumenzähler für den Gas-/Wasserverbrauch im Energiedashboard auswählen. Nach manueller Korrektur ggf. HA-Statistiken prüfen.
- **Momentanwert:** Gasverbrauch aktuell ist ein Durchfluss, keine Verbrauchsmenge. Ein einzelner Impuls genügt nicht für eine genaue Rate. Vor der ersten gültigen Rate kann die Anzeige unbekannt sein; nach dem Timeout wird sie null.
- **Periodenwerte:** Tag, Monat, Jahr und Vertragszeitraum sind bereits aggregierte Werte, die auch manuell korrigiert werden. Sie bekommen bewusst keine `total_increasing`-Statistik. Bei sinkender Kalibrierung würde HA andernfalls einen Reset und zusätzlichen Verbrauch vermuten. Vergangene Perioden, Kosten, Salden und Prognosen sind ebenfalls keine fortlaufenden Summenzähler. Sie sind normale Sensoren; für eine langfristige Verbrauchsstatistik verwende den Gesamtzähler.
- **Preis und Kosten:** EUR ist ein Geldbetrag; EUR/m³, EUR/kWh und EUR/Monat sind Preise bzw. monatliche Sätze und keine Geräteklasse `monetary`. Positive Abrechnungssalden bedeuten rechnerische Nachzahlung, negative Guthaben. Ein empfohlener Abschlag ist der Betrag je geplanter Zahlung (nicht zwingend zwölf Zahlungen).
- **Einstellwerte** sind `number`, das Datum ist derzeit `text`, Warnungen sind `binary_sensor`, Zeitstempel und Versionsangaben sind `text_sensor`, Neustart ist `button`. Ein Datumsauswahlfeld wäre intuitiver, würde aber die bisherige Text-Entität ersetzen und gespeicherte Vertragsdaten migrieren müssen.
- **Online** zeigt API-Verbindung, **Heartbeat** ist ein Zeitstempel und setzt eine gültige Uhrzeit voraus. Die Anzeige des letzten Impulses ist der letzte **zeitlich zuordenbare** Impuls. Bei einer zwischenzeitlich fehlenden Uhrzeit wird der letzte bekannte Zeitstempel beibehalten. Warnungen sind keine Sicherheitseinrichtung.

## Alle Entitäten

`–` = keine Geräte-/Zustandsklasse bzw. keine Einheit; das ist bei Texten, Prognosen und benutzerdefinierten Einheiten häufig beabsichtigt. `config` und `diagnostic` ordnen die Entität in der Geräteansicht ein; ohne Kategorie erscheint sie als regulärer Sensor.

| Entität (Name in Firmware) | HA-Typ | Einheit | Geräteklasse | Zustandsklasse | Kategorie |
|---|---|---|---|---|---|
| Gasverbrauch aktuell | sensor | m³/h | volume_flow_rate | measurement | – |
| Gaszählerstand | sensor | m³ | gas | total_increasing | – |
| Gasverbrauch heute | sensor | m³ | gas | – | – |
| Gasenergie heute | sensor | kWh | energy | – | – |
| Gaskosten heute | sensor | EUR | monetary | – | – |
| Gasverbrauch diesen Monat | sensor | m³ | gas | – | – |
| Gasenergie diesen Monat | sensor | kWh | energy | – | – |
| Gaskosten diesen Monat | sensor | EUR | monetary | – | – |
| Gas Restbudget diesen Monat | sensor | EUR | monetary | – | – |
| Gasverbrauch dieses Jahr | sensor | m³ | gas | – | – |
| Gasenergie dieses Jahr | sensor | kWh | energy | – | – |
| Gasleistung aktuell | sensor | kW | power | measurement | – |
| Gaskosten dieses Jahr | sensor | EUR | monetary | – | – |
| Gasverbrauch gestern | sensor | m³ | gas | – | – |
| Gasverbrauch letzter Monat | sensor | m³ | gas | – | – |
| Gaskosten letzter Monat | sensor | EUR | monetary | – | – |
| Gas Tagesdurchschnitt 7 Tage | sensor | m³/d | – | – | – |
| Gas Tagesdurchschnitt 30 Tage | sensor | m³/d | – | – | – |
| Gas erfasste Tage 7 Tage | sensor | d | – | – | diagnostic |
| Gas erfasste Tage 30 Tage | sensor | d | – | – | diagnostic |
| Gas Arbeitspreis pro m³ | sensor | EUR/m³ | – | measurement | – |
| Gas Monatsbudget ausgeschöpft | sensor | % | – | – | – |
| Gasverbrauch Abrechnungszeitraum | sensor | m³ | gas | – | – |
| Gasenergie Abrechnungszeitraum | sensor | kWh | energy | – | – |
| Gaskosten Abrechnungszeitraum | sensor | EUR | monetary | – | – |
| Gas geleistete Abschläge | sensor | EUR | monetary | – | – |
| Gas geplante Jahresabschläge | sensor | EUR | monetary | – | – |
| Gas erwartete Abschlagssumme | sensor | EUR | monetary | – | – |
| Gas aktueller Abrechnungssaldo | sensor | EUR | monetary | – | – |
| Gas Jahresverbrauch Prognose | sensor | kWh | energy | – | – |
| Gas Jahreskosten Prognose | sensor | EUR | monetary | – | – |
| Gas Nachzahlung Prognose | sensor | EUR | monetary | – | – |
| Gas empfohlener Abschlag | sensor | EUR | monetary | – | – |
| Gas Abrechnungszeitraum Fortschritt | sensor | % | – | – | – |
| Gas erfasste Reed Impulse seit V9 | sensor | Impulse | – | total_increasing | diagnostic |
| Gas ohne gültige Uhrzeit erfasst | sensor | m³ | gas | total_increasing | diagnostic |
| Gas Impulswert | sensor | m³/Impuls | – | – | diagnostic |
| Gas durchgehende Verbrauchsdauer | sensor | h | duration | measurement | diagnostic |
| Gas WLAN Signal | sensor | dBm | signal_strength | measurement | diagnostic |
| Gas Betriebszeit | sensor | s | duration | total_increasing | diagnostic |
| Gas Zählerstand Abrechnungsbeginn | number | m³ | gas | – | config |
| Gas Abschläge pro Abrechnungsjahr | number | Anzahl | – | – | config |
| Gas Anzahl bereits gezahlter Abschläge | number | Anzahl | – | – | config |
| Gas bisher gezahlte Abschläge einstellen | number | EUR | monetary | – | config |
| Gas Referenz Jahresverbrauch | number | kWh | energy | – | config |
| Gas Budget Vorwarnung Schwelle | number | % | – | – | config |
| Gas Tagesverbrauch Alarmschwelle | number | m³ | gas | – | config |
| Gas Dauerverbrauch Alarmschwelle | number | h | duration | – | config |
| Gas WLAN Alarmschwelle | number | dBm | signal_strength | – | config |
| Gas Prognose Nachzahlung Alarmschwelle | number | EUR | monetary | – | config |
| Gas Abschlag pro Monat | number | EUR | monetary | – | config |
| Gas Monatsverbrauch einstellen | number | m³ | gas | – | config |
| Gas Jahresverbrauch einstellen | number | m³ | gas | – | config |
| Gaszählerstand einstellen | number | m³ | gas | – | config |
| Gas Grundpreis pro Monat | number | EUR/Monat | – | – | config |
| Gas Arbeitspreis | number | EUR/kWh | – | – | config |
| Gas Umrechnungsfaktor | number | kWh/m³ | – | – | config |
| Gas Tagesverbrauch einstellen | number | m³ | gas | – | config |
| Gas Meldeintervall | number | s | duration | – | config |
| Gas Durchfluss Timeout | number | s | duration | – | config |
| Online | binary_sensor | – | connectivity | – | diagnostic |
| Gas Uhrzeit synchron | binary_sensor | – | – | – | diagnostic |
| Gas Abschlag überschritten | binary_sensor | – | problem | – | – |
| Gas Abschlag fast erreicht | binary_sensor | – | problem | – | – |
| Gas hoher Tagesverbrauch | binary_sensor | – | problem | – | – |
| Gas Dauerverbrauch auffällig | binary_sensor | – | problem | – | – |
| Gas WLAN schwach | binary_sensor | – | problem | – | – |
| Gas Nachzahlung erwartet | binary_sensor | – | problem | – | – |
| Gas Prognose aus Messwerten | binary_sensor | – | – | – | diagnostic |
| Gas Abrechnung konfiguriert | binary_sensor | – | – | – | diagnostic |
| Heartbeat | sensor | – | timestamp | – | diagnostic |
| Gas Firmware Version | sensor | – | – | – | diagnostic |
| Gas ESPHome Version | sensor | – | – | – | diagnostic |
| Gas IP-Adresse | sensor | – | – | – | diagnostic |
| Gas WLAN Name | sensor | – | – | – | diagnostic |
| Gas letzter Reed Impuls | sensor | – | timestamp | – | diagnostic |
| Gas Abrechnungsbeginn Datum | date | – | – | – | config |
| Gas Tarif konfiguriert | switch | – | – | – | config |
| Gas Neustart | button | – | – | – | diagnostic |

## Optionale Home-Assistant-Entitäten

Diese Entitäten entstehen erst nach Installation des Watchdog-Pakets; sie sind unabhängig von der ESPHome-Firmware.

| Name | HA-Typ | Einheit / Klasse | Zweck |
|---|---|---|---|
| Gas Watchdog Heartbeat Entität | input_text | Entity-ID | Verweis auf tatsächlichen Heartbeat-Sensor |
| Gas Watchdog Offline Schwelle | input_number | s | Ausfallzeit, mindestens 60 Sekunden |
| Gas Watchdog Letzter Kontakt | sensor | timestamp | Letzter bekannter Zeitstempel |
| Gas Watchdog Sekunden seit Kontakt | sensor | s / duration | Zeit seit dem letzten gültigen Zeitstempel |
| Gas Watchdog Offline | binary_sensor | problem | Veralteter oder fehlender Heartbeat bei gesetztem Verweis |

## Verständliche Anzeigenamen ohne Identitätswechsel

ESPHome nutzt den Namen für die Entitätsidentität; eine firmwareseitige Umbenennung kann neue HA-Entitäten erzeugen und bei gespeicherten Komponenten die Zuordnung beeinflussen. Die bisherigen Namen bleiben deshalb erhalten. Bei Bedarf ändere in Home Assistant nur den **Anzeigenamen**, nicht die Entitäts-ID. Empfehlenswerte Präzisierungen:

| Bisher | Vorschlag |
|---|---|
| Gasverbrauch aktuell | Gasdurchfluss aktuell |
| Heartbeat | Letzter Lebenszeichen-Zeitstempel |
| Gas erwartete Abschlagssumme | Gas erwartete Abschlagssumme im Abrechnungsjahr |
| Gas Nachzahlung Prognose | Gas prognostizierter Abrechnungssaldo |
| Gas empfohlener Abschlag | Gas empfohlener Betrag je Abschlagszahlung |
| Gas Abschlag pro Monat | Gas vereinbarter Abschlagsbetrag je Zahlung |
| Gasleistung aktuell | Gas-Eingangsleistung aktuell |
| Gas erfasste Reed Impulse seit V9 | Gas erkannte Impulse seit V9 |
| Gas letzter Reed Impuls | Gas letzter zeitlich zuordenbarer Impuls |

## Gemeinsame Berechnungsregeln und Migration

- Der Tarif-Schalter steuert geschätzte Kosten, Preis pro m³ und kostenbezogene Warnungen. Verbrauch und manuell gepflegte Zahlungen bleiben davon unabhängig.
- Tages-, Monats- und Jahresgrundkosten werden anteilig berechnet; der Vormonat enthält den vollen Grundpreis. Der Vertragszeitraum verwendet weiterhin den zeitanteiligen Jahresgrundpreis.
- Nicht zuordenbare Impulse bleiben im absoluten Zähler und einem kumulativen Diagnosewert erhalten, nicht in Kalenderperioden.
- Das neue Datumsauswahlfeld benutzt den ursprünglichen, intern gespeicherten Textwert weiter. Vorhandene Installationen müssen nach OTA den Wert kontrollieren; das HA-Entitätsformat ändert sich von `text` zu `date`.
- Die Impulsgröße bleibt eine Installationskonstante. Zählerstand und Periodenkalibrierung dürfen nicht ohne passende Datenmigration auf eine andere Impulsgröße umgestellt werden.

Für die Anwendung der empfohlenen Anzeigenamen siehe [Anzeigenamen in Home Assistant](anzeigenamen.md).

## Technischer Review

Die bisherigen YAML-IDs und gespeicherten Werte bleiben erhalten. Nur die alte Abrechnungsbeginn-Textentität wird intern und durch das neue Datumsauswahlfeld ersetzt. Die übrigen Entitätsidentitäten bleiben unverändert. Bestehende Dashboards nach OTA überprüfen. Die Tabellen wurden mit der YAML und den HA-Geräteklassendefinitionen abgeglichen. Die Firmware wird über die GitHub-CI validiert und kompiliert. Die OTA-Migration, Datumsauswahl und neuen Tarifregeln müssen am echten Gerät und in HA noch praktisch überprüft werden.

Referenzen: [HA Sensor device/state classes](https://developers.home-assistant.io/docs/core/entity/sensor/), [HA Number device classes](https://developers.home-assistant.io/docs/core/entity/number/), [ESPHome Text Sensor](https://esphome.io/components/text_sensor/).

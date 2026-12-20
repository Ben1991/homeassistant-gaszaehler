# Entitäten – Gaszähler

Die Tabelle dokumentiert alle von der ESPHome-Konfiguration veröffentlichten Entitäten und die separat installierbaren HA-Watchdog-Helfer. Interne Rohimpulszähler und Variablen werden absichtlich nicht als eigene HA-Entität angeboten. Standardwerte und Einheiten stammen aus der YAML; WLAN-Signal und Betriebszeit bekommen ihre Metadaten vom ESPHome-Plattformstandard.

## Was gehört ins Dashboard?

- **Gesamtzähler:** Gaszählerstand, m³, Geräteklasse `gas`, Zustandsklasse `total_increasing`. Nur diesen fortlaufenden Volumenzähler für den Gas-/Wasserverbrauch im Energiedashboard auswählen. Nach manueller Korrektur ggf. HA-Statistiken prüfen.
- **Momentanwert:** Gasdurchfluss aktuell ist ein Durchfluss, keine Verbrauchsmenge. Ein einzelner Impuls genügt nicht für eine genaue Rate. Vor der ersten gültigen Rate kann die Anzeige unbekannt sein; nach dem Timeout wird sie null.
- **Periodenwerte:** Tag, Monat, Jahr und Vertragszeitraum sind bereits aggregierte Werte, die auch manuell korrigiert werden. Sie bekommen bewusst keine `total_increasing`-Statistik. Bei sinkender Kalibrierung würde HA andernfalls einen Reset und zusätzlichen Verbrauch vermuten. Vergangene Perioden, Kosten, Salden und Prognosen sind ebenfalls keine fortlaufenden Summenzähler. Sie sind normale Sensoren; für eine langfristige Verbrauchsstatistik verwende den Gesamtzähler.
- **Preis und Kosten:** EUR ist ein Geldbetrag; EUR/m³, EUR/kWh und EUR/Monat sind Preise bzw. monatliche Sätze und keine Geräteklasse `monetary`. Positive Abrechnungssalden bedeuten rechnerische Nachzahlung, negative Guthaben. Ein empfohlener Abschlag ist der Betrag je geplanter Zahlung (nicht zwingend zwölf Zahlungen).
- **Einstellwerte** sind `number`, das Datum ist derzeit `text`, Warnungen sind `binary_sensor`, Zeitstempel und Versionsangaben sind `text_sensor`, Neustart ist `button`. Ein Datumsauswahlfeld wäre intuitiver, würde aber die bisherige Text-Entität ersetzen und gespeicherte Vertragsdaten migrieren müssen.
- **Online** zeigt API-Verbindung, **Letztes Lebenszeichen** ist ein Zeitstempel und setzt eine gültige Uhrzeit voraus. Die Anzeige des letzten Impulses ist der letzte **zeitlich zuordenbare** Impuls. Bei einer zwischenzeitlich fehlenden Uhrzeit wird der letzte bekannte Zeitstempel beibehalten. Warnungen sind keine Sicherheitseinrichtung.

## Alle Entitäten

`–` = keine Geräte-/Zustandsklasse bzw. keine Einheit; das ist bei Texten, Prognosen und benutzerdefinierten Einheiten häufig beabsichtigt. `config` und `diagnostic` ordnen die Entität in der Geräteansicht ein; ohne Kategorie erscheint sie als regulärer Sensor.

| Entität (Name in Firmware) | HA-Typ | Einheit | Geräteklasse | Zustandsklasse | Kategorie |
|---|---|---|---|---|---|
| Gasdurchfluss aktuell | sensor | m³/h | volume_flow_rate | measurement | – |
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
| Gas-Eingangsleistung aktuell | sensor | kW | power | measurement | – |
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
| Voraussichtlicher Gas-Jahresverbrauch | sensor | kWh | energy | – | – |
| Gas Jahreskosten Prognose | sensor | EUR | monetary | – | – |
| Voraussichtlicher Gas-Abrechnungssaldo | sensor | EUR | monetary | – | – |
| Empfohlener Betrag je Gas-Abschlagszahlung | sensor | EUR | monetary | – | – |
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
| Letztes Lebenszeichen | sensor | – | timestamp | – | diagnostic |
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
| Gas Watchdog Heartbeat Entität | input_text | Entity-ID | Verweis auf tatsächlichen Sensor Letztes Lebenszeichen |
| Gas Watchdog Offline Schwelle | input_number | s | Ausfallzeit, mindestens 60 Sekunden |
| Gas Watchdog Letzter Kontakt | sensor | timestamp | Letzter bekannter Zeitstempel |
| Gas Watchdog Sekunden seit Kontakt | sensor | s / duration | Zeit seit dem letzten gültigen Zeitstempel |
| Gas Watchdog Offline | binary_sensor | problem | Veralteter oder fehlender Heartbeat bei gesetztem Verweis |

## Geänderte Sensorbezeichnungen

Die folgenden Sensoren wurden in der Firmware umbenannt. Die internen YAML-IDs sind unverändert; Home Assistant kann aber neue Entitäten anlegen. Weitere Hinweise zu alten HA-Entitäten und Verweisen: [Namensmigration](anzeigenamen.md).

| Bisher | Neuer Name |
|---|---|
| Gasverbrauch aktuell | Gasdurchfluss aktuell |
| Gasleistung aktuell | Gas-Eingangsleistung aktuell |
| Heartbeat | Letztes Lebenszeichen |
| Gas Jahresverbrauch Prognose | Voraussichtlicher Gas-Jahresverbrauch |
| Gas Nachzahlung Prognose | Voraussichtlicher Gas-Abrechnungssaldo |
| Gas empfohlener Abschlag | Empfohlener Betrag je Gas-Abschlagszahlung |

## Gemeinsame Berechnungsregeln und Migration

- Der Tarif-Schalter steuert geschätzte Kosten, Preis pro m³ und kostenbezogene Warnungen. Verbrauch und manuell gepflegte Zahlungen bleiben davon unabhängig.
- Tages-, Monats- und Jahresgrundkosten werden anteilig berechnet; der Vormonat enthält den vollen Grundpreis. Der Vertragszeitraum verwendet weiterhin den zeitanteiligen Jahresgrundpreis.
- Nicht zuordenbare Impulse bleiben im absoluten Zähler und einem kumulativen Diagnosewert erhalten, nicht in Kalenderperioden.
- Das neue Datumsauswahlfeld benutzt den ursprünglichen, intern gespeicherten Textwert weiter. Vorhandene Installationen müssen nach OTA den Wert kontrollieren; das HA-Entitätsformat ändert sich von `text` zu `date`.
- Die Impulsgröße bleibt eine Installationskonstante. Zählerstand und Periodenkalibrierung dürfen nicht ohne passende Datenmigration auf eine andere Impulsgröße umgestellt werden.

Für die Migration der neuen Sensornamen siehe [Anzeigenamen in Home Assistant](anzeigenamen.md).

## Technischer Review

Die bisherigen YAML-IDs und gespeicherten Werte bleiben erhalten. Nur die alte Abrechnungsbeginn-Textentität wird intern und durch das neue Datumsauswahlfeld ersetzt. Zusätzlich ändern sich die genannten Sensornamen und damit möglicherweise die HA-Entitätsidentitäten; alle übrigen bleiben unverändert. Bestehende Dashboards nach OTA überprüfen. Die Tabellen wurden mit der YAML und den HA-Geräteklassendefinitionen abgeglichen. Die Firmware wird über die GitHub-CI validiert und kompiliert. Die OTA-Migration, Datumsauswahl und neuen Tarifregeln müssen am echten Gerät und in HA noch praktisch überprüft werden.

Referenzen: [HA Sensor device/state classes](https://developers.home-assistant.io/docs/core/entity/sensor/), [HA Number device classes](https://developers.home-assistant.io/docs/core/entity/number/), [ESPHome Text Sensor](https://esphome.io/components/text_sensor/).


## Bedeutung und Zusammenhang jeder Firmware-Entität

Die folgenden Hinweise ergänzen die Typ- und Metadaten-Tabelle oben. Änderbare Werte liegen in Home Assistant unter den Konfigurations-Entitäten. Die dort angezeigten Grenzen und Schritte werden in `gaszaehler.yaml` festgelegt. Zahlen-Entitäten werden nach Neustarts wiederhergestellt, sofern die YAML `restore_value: true` setzt. Einheiten und Schrittweiten sind Teil der Konfiguration und sollten nicht geändert werden, ohne die zugehörigen Berechnungen zu prüfen.

### Messwerte und Verbrauch

| Entity | Bedeutung, Einstellung und Zusammenhang |
|---|---|
| Gasdurchfluss aktuell | Aus Impulsabständen berechneter momentaner Volumenstrom in m³/h. Benötigt mindestens zwei zeitlich gültige Impulse. Der Durchfluss-Timeout setzt den Wert nach längerer Impulspause auf null. |
| Gaszählerstand | Kumulierte Gasmenge aus allen gültigen Impulsen plus eingestelltem Startwert. Dies ist der fortlaufende Zähler für das Energiedashboard. Die Impulsgröße ist eine Firmware-Substitution und kein HA-Regler. |
| Gasverbrauch heute | Seit dem lokalen Tageswechsel gezählte Menge. Über „Gas Tagesverbrauch einstellen“ korrigierbar. |
| Gasenergie heute | Tagesmenge × Umrechnungsfaktor in kWh. Hängt von Tagesverbrauch und „Gas Umrechnungsfaktor“ ab. |
| Gaskosten heute | Geschätzte Tageskosten aus Energie, Arbeitspreis und zeitanteiligem Grundpreis. Nur bei aktiviertem Tarif belastbar. |
| Gasverbrauch diesen Monat | Seit Monatsbeginn gezählte Menge, manuell über „Gas Monatsverbrauch einstellen“ korrigierbar. |
| Gasenergie diesen Monat | Monatsverbrauch × Umrechnungsfaktor. |
| Gaskosten diesen Monat | Geschätzte Kosten des laufenden Monats aus Energie, Arbeitspreis und anteiligem Grundpreis. |
| Gas Restbudget diesen Monat | Monatsbudget abzüglich geschätzter Monatskosten. Budgetbasis ist „Gas Abschlag pro Monat“ und die konfigurierte Vorwarnschwelle. |
| Gasverbrauch dieses Jahr | Seit Jahresbeginn erfasste Menge, korrigierbar über „Gas Jahresverbrauch einstellen“. |
| Gasenergie dieses Jahr | Jahresverbrauch × Umrechnungsfaktor. |
| Gas-Eingangsleistung aktuell | Aus aktuellem Gasdurchfluss und Umrechnungsfaktor berechnete Leistung in kW. Folgt dem Durchfluss-Timeout. |
| Gaskosten dieses Jahr | Geschätzte Kosten des Kalenderjahres einschließlich anteiligem Grundpreis. |
| Gasverbrauch gestern | Abgeschlossene Tagesmenge des vorherigen lokalen Kalendertags. Wird beim Tageswechsel festgeschrieben. |
| Gasverbrauch letzter Monat | Abgeschlossene Menge des vorherigen Kalendermonats. |
| Gaskosten letzter Monat | Kosten des Vormonats einschließlich des vollen monatlichen Grundpreises. |
| Gas Tagesdurchschnitt 7 Tage | Mittelwert der erfassten Tagesmengen im rollierenden Sieben-Tage-Fenster. „Gas erfasste Tage 7 Tage“ zeigt, wie viele Tage tatsächlich einbezogen wurden. |
| Gas Tagesdurchschnitt 30 Tage | Entsprechender Mittelwert für 30 Tage; die Zahl gültiger Tage steht in „Gas erfasste Tage 30 Tage“. |
| Gas erfasste Tage 7 Tage | Diagnosewert für die Stichprobengröße des Sieben-Tage-Durchschnitts. |
| Gas erfasste Tage 30 Tage | Diagnosewert für die Stichprobengröße des 30-Tage-Durchschnitts. |
| Gas Arbeitspreis pro m³ | Aus Arbeitspreis je kWh × Umrechnungsfaktor abgeleiteter Vergleichspreis je m³. Kein eigener Eingaberegler. |
| Gas Monatsbudget ausgeschöpft | Prozentualer Anteil des Monatsbudgets, den die geschätzten Kosten bereits verbrauchen. |

### Tarif und Abrechnung

| Entity | Bedeutung, Einstellung und Zusammenhang |
|---|---|
| Gasverbrauch Abrechnungszeitraum | Differenz zwischen aktuellem Zählerstand und „Gas Zählerstand Abrechnungsbeginn“. |
| Gasenergie Abrechnungszeitraum | Vertragsverbrauch in m³ × Umrechnungsfaktor. |
| Gaskosten Abrechnungszeitraum | Geschätzte Vertragskosten aus Energie, Arbeitspreis und zeitanteiligem Grundpreis. |
| Gas geleistete Abschläge | Summe der bisher gezahlten Abschläge. Wird durch „Gas bisher gezahlte Abschläge einstellen“ gepflegt. |
| Gas geplante Jahresabschläge | Monatlicher Abschlag × Abschläge pro Abrechnungsjahr. |
| Gas erwartete Abschlagssumme | Bisher gezahlte Abschläge plus noch geplante Zahlungen im laufenden Zeitraum. Hängt von Anzahl gezahlter/geplanter Abschläge ab. |
| Gas aktueller Abrechnungssaldo | Geschätzte Vertragskosten minus bisher geleistete Abschläge. Positiv bedeutet erwartete Nachzahlung, negativ rechnerisches Guthaben. |
| Voraussichtlicher Gas-Jahresverbrauch | Jahresprognose aus Verbrauch im aktuellen Abrechnungszeitraum und Zeitfortschritt; wenn Messdaten dafür fehlen, kann der Referenzverbrauch verwendet werden. |
| Gas Jahreskosten Prognose | Prognostizierter Jahresverbrauch in kWh × Arbeitspreis plus Grundpreis. |
| Voraussichtlicher Gas-Abrechnungssaldo | Prognostizierte Jahreskosten abzüglich erwarteter Abschlagssumme. |
| Empfohlener Betrag je Gas-Abschlagszahlung | Prognostizierter noch ungedeckter Betrag geteilt durch verbleibende Zahlungen. Kein pauschaler Monatswert, wenn die Zahlungsanzahl abweicht. |
| Gas Abrechnungszeitraum Fortschritt | Anteil der Tage zwischen Abrechnungsbeginn und nächstem Abrechnungsjahrestag, der verstrichen ist. |
| Gas Zählerstand Abrechnungsbeginn | Start-Zählerstand des Vertrags. Manuell in m³ setzen. Zusammen mit aktuellem Zählerstand ergibt sich der Zeitraumverbrauch. |
| Gas Abschläge pro Abrechnungsjahr | Anzahl erwarteter Zahlungen im Abrechnungsjahr. Bestimmt geplante Abschläge und die empfohlene Zahlung. |
| Gas Anzahl bereits gezahlter Abschläge | Zahl der im aktuellen Abrechnungszeitraum schon geleisteten Zahlungen. Beeinflusst erwartete Summe und Restzahlungsprognose. |
| Gas bisher gezahlte Abschläge einstellen | Manuell gepflegte Euro-Summe bereits gezahlter Beträge. Diese Eingabe ist die Quelle von „Gas geleistete Abschläge“. |
| Gas Referenz Jahresverbrauch | Manuell gepflegter Vorjahres-/Referenzwert in kWh, der die Prognose stützen kann, wenn aktuelle Daten unzureichend sind. |
| Gas Abschlag pro Monat | Monatliche Zahlung in Euro. Grundlage für Budget, erwartete Zahlungen und Abschlagswarnungen. |
| Gas Grundpreis pro Monat | Monatlicher fixer Tarifanteil. Wird für Kostenwerte zeitanteilig berücksichtigt. |
| Gas Arbeitspreis | Tarifpreis je kWh. Zusammen mit Umrechnungsfaktor werden Energie- und Kostenwerte berechnet. |
| Gas Umrechnungsfaktor | kWh je m³. Muss dem Brennwert × Zustandszahl der Abrechnung entsprechen. Ändert Energie, Leistung und Kosten, nicht den gemessenen m³-Zählerstand. |
| Gas Abrechnungsbeginn Datum | Vertragsstart als Datumsauswahl. Setzen auf den Start des Abrechnungszeitraums; es steuert Zeitraumverbrauch, Fortschritt und Prognosen. |
| Gas Tarif konfiguriert | Schalter zum Aktivieren der Tarifauswertung. Kosten- und tarifbezogene Warnungen hängen davon ab; Impulszählung bleibt aktiv. |

### Kalibrierung, Warnschwellen und Laufzeitoptionen

| Entity | Bedeutung, Einstellung und Zusammenhang |
|---|---|
| Gas Tagesverbrauch einstellen | Korrektur des laufenden Tageswertes in m³. Nur mit synchroner Uhr sinnvoll; beeinflusst Tagesenergie und Tageskosten. |
| Gas Monatsverbrauch einstellen | Korrektur des laufenden Monatswertes. Beeinflusst Monatsenergie, Kosten und Budgetstatus. |
| Gas Jahresverbrauch einstellen | Korrektur des laufenden Kalenderjahres. Beeinflusst Jahresenergie und Kosten. |
| Gaszählerstand einstellen | Setzt den absoluten Zählerstand durch Umrechnung in gespeicherte Impulse. Auf echten Zählerstand abstimmen. |
| Gas Budget Vorwarnung Schwelle | Prozentwert, ab dem „Gas Abschlag fast erreicht“ aktiv wird. Gegen Monatskosten und Monatsbudget ausgewertet. |
| Gas Tagesverbrauch Alarmschwelle | Tagesmenge in m³, ab der „Gas hoher Tagesverbrauch“ gesetzt wird. |
| Gas Dauerverbrauch Alarmschwelle | Dauer in Stunden, ab der ein fortlaufender Gasverbrauch als auffällig gilt. Nutzt die Dauer-Entität und Impulspausenlogik. |
| Gas WLAN Alarmschwelle | Mindest-Signalstärke in dBm. Schwächer als dieser Wert setzt „Gas WLAN schwach“. |
| Gas Prognose Nachzahlung Alarmschwelle | Eurobetrag, ab dem „Gas Nachzahlung erwartet“ ausgelöst wird. Verglichen wird mit dem prognostizierten Saldo. |
| Gas Meldeintervall | Aktualisierungsintervall der ESPHome-Berichte in Sekunden. Kleinere Werte erhöhen Datenverkehr und Updatehäufigkeit. |
| Gas Durchfluss Timeout | Sekunden ohne Impuls, bevor der momentane Durchfluss als null gilt. Beeinflusst auch aktuelle Leistung und Dauerverbrauchserkennung. |



### Konkrete Grenzen und Startwerte der Zahleneingaben

Diese Daten sind aus dem aktuellen YAML übernommen. `restore = ja` bedeutet, dass der zuletzt gespeicherte Wert nach Neustart zurückgeladen wird. Kalibrierfelder ohne expliziten Startwert zeigen den aus der Firmware gespeicherten Messstand. Ein Schritt mit `${pulse_volume}` entspricht dem konfigurierten Volumen je Gasimpuls.

| Entity | Einheit | Minimum | Maximum | Schritt | Startwert | Wiederherstellung |
|---|---:|---:|---:|---:|---:|---|
| Gas Zählerstand Abrechnungsbeginn | m³ | -1 | 99999 | 0.01 | -1 | ja |
| Gas Abschläge pro Abrechnungsjahr | Anzahl | 1 | 12 | 1 | 12 | ja |
| Gas Anzahl bereits gezahlter Abschläge | Anzahl | 0 | 12 | 1 | 0 | ja |
| Gas bisher gezahlte Abschläge einstellen | EUR | 0 | 120000 | 0.01 | 0 | ja |
| Gas Referenz Jahresverbrauch | kWh | 0 | 200000 | 1 | 0 | ja |
| Gas Budget Vorwarnung Schwelle | % | 0 | 100 | 1 | 80 | ja |
| Gas Tagesverbrauch Alarmschwelle | m³ | 0 | 999 | 0.01 | 10 | ja |
| Gas Dauerverbrauch Alarmschwelle | h | 0 | 168 | 0.1 | 3 | ja |
| Gas WLAN Alarmschwelle | dBm | -110 | -30 | 1 | -80 | ja |
| Gas Prognose Nachzahlung Alarmschwelle | EUR | 0 | 10000 | 0.01 | 50 | ja |
| Gas Abschlag pro Monat | EUR | 0 | 10000 | 0.01 | 0 | ja |
| Gas Monatsverbrauch einstellen | m³ | 0 | 99999 | ${pulse_volume} | kein expliziter Startwert | nein |
| Gas Jahresverbrauch einstellen | m³ | 0 | 99999 | ${pulse_volume} | kein expliziter Startwert | nein |
| Gaszählerstand einstellen | m³ | 0 | 99999 | ${pulse_volume} | kein expliziter Startwert | nein |
| Gas Grundpreis pro Monat | EUR/Monat | 0 | 500 | 0.01 | 0 | ja |
| Gas Arbeitspreis | EUR/kWh | 0 | 5 | 0.0001 | 0 | ja |
| Gas Umrechnungsfaktor | kWh/m³ | 1 | 20 | 0.001 | 10.0 | ja |
| Gas Tagesverbrauch einstellen | m³ | 0 | 999 | ${pulse_volume} | kein expliziter Startwert | nein |
| Gas Meldeintervall | s | 1 | 60 | 1 | 5 | ja |
| Gas Durchfluss Timeout | s | 30 | 900 | 1 | 120 | ja |

### Diagnose und Warnungen

| Entity | Bedeutung und Zusammenhang |
|---|---|
| Gas erfasste Reed Impulse seit V9 | Kumulativer Diagnosezähler für Impulse seit der entsprechenden Firmware-Version. Er ist unabhängig von der m³-Anzeige hilfreich beim Verdrahtungs- und Plausibilitätstest. |
| Gas ohne gültige Uhrzeit erfasst | Kumulierte Gasmenge, deren Impulse mangels synchroner Uhr keiner Kalenderperiode zugeordnet werden konnten. Die Menge bleibt im Gesamtzähler erhalten. |
| Gas Impulswert | Tatsächliche m³ je Impuls aus der Firmware-Konfiguration. Nur informativ, nicht in Home Assistant änderbar. |
| Gas durchgehende Verbrauchsdauer | Dauer des laufenden Verbrauchs. Wird durch ausreichend lange Impulspausen zurückgesetzt und mit „Gas Dauerverbrauch Alarmschwelle“ bewertet. |
| Online | Verfügbarkeit der ESPHome-API-Verbindung. Für länger anhaltenden Verbindungsverlust zusätzlich Heartbeat/Watchdog nutzen. |
| Gas Uhrzeit synchron | Zeigt, ob eine gültige Zeitquelle vorliegt. Ohne gültige Uhr werden Kalenderperioden und Zeitstempel eingeschränkt. |
| Gas Abschlag überschritten | Warnung, dass geschätzte laufende Kosten das konfigurierte Abschlags-/Budgetniveau überschreiten. |
| Gas Abschlag fast erreicht | Vorwarnung anhand „Gas Budget Vorwarnung Schwelle“. |
| Gas hoher Tagesverbrauch | Vergleich von Tagesverbrauch und „Gas Tagesverbrauch Alarmschwelle“. |
| Gas Dauerverbrauch auffällig | Vergleich laufender Verbrauchsdauer mit der Dauer-Alarmschwelle. |
| Gas WLAN schwach | Vergleich des WLAN-Signals mit der konfigurierten dBm-Schwelle. |
| Gas Nachzahlung erwartet | Wird anhand des prognostizierten Abrechnungssaldos und der Euro-Alarmschwelle gebildet. |
| Gas Prognose aus Messwerten | Kennzeichnet, ob die Jahresprognose auf genügend aktuellen Messwerten beruht. Bei false kann der Referenzwert relevant sein. |
| Gas Abrechnung konfiguriert | Diagnose, ob Abrechnungsbeginn und erforderliche Abrechnungswerte für eine Vertragsprognose verfügbar sind. |
| Letztes Lebenszeichen | Zeitstempel eines regelmäßigen Firmware-Updates, auch ohne Gasimpuls. Dient als Heartbeat, nicht als Zeitpunkt des letzten Verbrauchs. |
| Gas letzter Reed Impuls | Zeitstempel des letzten mit gültiger Uhrzeit erfassten Impulses. |
| Gas Betriebszeit | Zeit seit dem letzten Start des ESP32. Ein Rückgang weist auf Neustart hin. |
| Gas WLAN Signal | Empfangspegel in dBm. Mit „Gas WLAN Alarmschwelle“ und „Gas WLAN schwach“ verknüpft. |
| Gas Firmware Version | In der YAML hinterlegte Projektversion. |
| Gas ESPHome Version | Version der ESPHome-Laufzeit in der installierten Firmware. |
| Gas IP-Adresse | Aktuelle lokale Netzwerkadresse des ESP32. |
| Gas WLAN Name | SSID des verbundenen WLANs. |
| Gas Neustart | Startet den ESP32 neu. Messwerte und Einstellungen sollten laut Firmware-Speicherung erhalten bleiben. |

### Ergänzende Hinweise

Die optionalen Watchdog-Entitäten in der Tabelle weiter oben sind Home-Assistant-Helfer und keine Firmware-Entities. Sie lesen „Letztes Lebenszeichen“ aus und erzeugen daraus eine Offline-Warnung. Der Tarif-Schalter aktiviert keine geeichte Abrechnung. Alle Verbrauchs-, Kosten- und Alarmwerte sind Näherungen und dienen der Orientierung.

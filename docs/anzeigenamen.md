# Geänderte Entitätsnamen in Home Assistant

Die folgenden Sensoren wurden in der neuen Firmware direkt umbenannt, damit ihre Bedeutung klarer wird. Die internen YAML-IDs, gespeicherten Zählerstände, Tarifwerte und Kalibrierungen bleiben unverändert. ESPHome und Home Assistant können durch die neuen Namen neue Entitäten anlegen; alte Entitäten können weiterhin als nicht verfügbar vorhanden sein. Bereits gespeicherte HA-Verlaufsdaten werden nicht automatisch auf neue IDs übertragen.

| Bisher | Neuer Name |
|---|---|
| Gasverbrauch aktuell | Gasdurchfluss aktuell |
| Gasleistung aktuell | Gas-Eingangsleistung aktuell |
| Heartbeat | Letztes Lebenszeichen |
| Gas Jahresverbrauch Prognose | Voraussichtlicher Gas-Jahresverbrauch |
| Gas Nachzahlung Prognose | Voraussichtlicher Gas-Abrechnungssaldo |
| Gas empfohlener Abschlag | Empfohlener Betrag je Gas-Abschlagszahlung |

## Nach dem Update

1. Notiere vor dem OTA-Update den Zählerstand, die Einstellungen und die tatsächlichen HA-Entitäts-IDs. Sichere die HA-Konfiguration.
2. Öffne nach dem Update das Gerät in **Einstellungen → Geräte & Dienste → ESPHome** und prüfe die neuen Sensoren. Die UI kann den Gerätenamen davor anzeigen.
3. Aktualisiere vorhandene Dashboard-Verweise, Automationen und den optionalen Watchdog auf die neuen tatsächlichen Entitäts-IDs. Beim Watchdog muss insbesondere der Verweis auf den bisherigen Heartbeat-Sensor auf **Letztes Lebenszeichen** gesetzt werden. Der Gesamtzähler für das Energiedashboard wurde nicht umbenannt.
4. Alte nicht verfügbare Entitäten erst entfernen, wenn keine Verweise mehr auf sie bestehen und du die Folgen für deine Historie geprüft hast. Falls du die alte Historie mit der neuen Entität verbinden möchtest, prüfe die Möglichkeiten in deiner HA-Version; keine Entitäten oder Statistikdaten blind löschen.

Der alte Abrechnungsbeginn vom Typ `text` wird außerdem durch **Gas Abrechnungsbeginn Datum** vom Typ `date` ersetzt. Der vorherige Wert wird intern beibehalten. Prüfe ihn nach dem Update.

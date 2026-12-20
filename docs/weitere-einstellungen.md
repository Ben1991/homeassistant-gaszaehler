# Weitere Einstellungen und Hilfe

Die vollständige [Entitätenübersicht](entitaeten.md) erklärt Typen, Einheiten, Zustandsklassen, Diagnose und sinnvolle Anzeigenamen. Bestehende Entitätsnamen und IDs bleiben bei diesem Update erhalten.

[← Zurück zur Einsteigeranleitung](../README.md)

Diese Seite ergänzt die Grundinstallation. Du brauchst die folgenden Abschnitte nur, wenn du den ESP32 am Computer installieren, Warnungen einrichten oder die Berechnungen genauer verstehen möchtest.

## Installation am Computer

Lade zuerst die Dateien aus dem Repository herunter und öffne am PC ein Terminal im entpackten Ordner. Alternativ kannst du die [grafische Installation in Home Assistant](../README.md#3-software-installieren) verwenden.

Installiere [ESPHome](https://esphome.io/install/getting-started/) am besten in einer virtuellen Python-Umgebung. Verwende eine Python-Version, die von deiner ESPHome-Version unterstützt wird. Plane mehrere GB freien Speicher für die ESP-IDF-Entwicklungswerkzeuge ein. Beim ersten Build kann das Herunterladen und Erstellen der Firmware länger dauern.

Wenn du unter Windows arbeitest und deine ESPHome-Version Python 3.12 unterstützt, kannst du in PowerShell die folgenden Befehle verwenden. Erstelle die Secrets-Datei nur, wenn sie noch nicht existiert; vorhandene Zugangsdaten nicht überschreiben. Bearbeite sie vor den folgenden Befehlen. Schließe bei der Erstinstallation nur den einzelnen, unverdrahteten ESP32 über USB an.

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
if (!(Test-Path secrets.yaml)) { Copy-Item secrets.example.yaml secrets.yaml }
# secrets.yaml bearbeiten
.\.venv\Scripts\python.exe -m esphome config gaszaehler.yaml
.\.venv\Scripts\python.exe -m esphome run gaszaehler.yaml --device COM3
```

Ersetze COM3 durch den USB-Port, den dir der Windows-Gerätemanager anzeigt. Alternativ liste die Ports in PowerShell mit `[System.IO.Ports.SerialPort]::GetPortNames()` vor und nach dem Anstecken auf. Unter Linux oder macOS gehst du entsprechend mit den folgenden Befehlen vor. Auch hier bearbeitest du die Secrets-Datei, bevor du die Firmware installierst.

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
test -e secrets.yaml || cp secrets.example.yaml secrets.yaml
# secrets.yaml bearbeiten
.venv/bin/python -m esphome config gaszaehler.yaml
.venv/bin/python -m esphome run gaszaehler.yaml --device /dev/ttyACM0
```

Ermittle unter Linux oder macOS den passenden USB-Port deiner Platine (z. B. `/dev/ttyACM0` oder `/dev/cu.usbmodem…`) und prüfe bei Bedarf die Zugriffsrechte für USB. Falls der ESP32 beim Flashen nicht in den Bootloader wechselt, folge der BOOT-/RESET-Tastenfolge aus der Dokumentation deines Boards. Verwende keine fremden Firmware-Dateien.

In der offiziellen ESPHome-Dokumentation kannst du auch nachlesen, wie die [Native API](https://esphome.io/components/api/), das [OTA-Update](https://esphome.io/components/ota/esphome/) und der [Impulszähler](https://esphome.io/components/sensor/pulse_meter/) funktionieren.

## Abrechnung und weitere Einstellungen

Für die Grundfunktion reicht der abgelesene Zählerstand. Die Kosten- und Jahresprognose braucht zusätzlich Angaben aus deiner Gasrechnung. Alle folgenden Eingaben erfolgen in der Geräteansicht des Gaszählers in Home Assistant. Wenn du nicht weißt, was du eintragen sollst, lass den Wert vorerst unverändert; die Kosten/Prognosen können dann unvollständig sein.

| Konfigurationsentität | Was eintragen? |
|---|---|
| Gaszählerstand einstellen | Lies den aktuellen mechanischen Zählerstand in m³ inklusive Nachkommastellen ab und runde ihn auf den Pulswert. |
| Gas Tagesverbrauch / Gas Monatsverbrauch / Gas Jahresverbrauch einstellen | Trage den bisherigen Verbrauch des jeweiligen Kalenderzeitraums in m³ ein, sofern er aus echten Aufzeichnungen bekannt ist. |
| Gas Grundpreis pro Monat | Trage den monatlichen Grundpreis in Euro ein. Falls er jährlich angegeben ist, teile ihn durch 12. |
| Gas Arbeitspreis | Trage den Preis in EUR/kWh ein. 10 ct/kWh entsprechen beispielsweise 0,10 EUR/kWh. |
| Gas Umrechnungsfaktor | Multipliziere Brennwert und Zustandszahl von deiner aktuellen Rechnung. Das Ergebnis in kWh/m³ ersetzt den Platzhalter 10. |
| Gas Abschlag pro Monat | Trage deinen geplanten Abschlag in Euro ein. Wenn du 0 einstellst, wird der Budgetalarm deaktiviert. |
| Gas Abschläge pro Abrechnungsjahr | Trage die Anzahl der vertraglich vereinbarten Abschläge ein, beispielsweise 11 oder 12. |
| Gas Abrechnungsbeginn Datum | Wähle den Beginn des aktuellen Abrechnungsjahres im Kalender aus, zum Beispiel 2026-01-15. |
| Gas Tarif konfiguriert | Einschalten, wenn die Preise und der Umrechnungsfaktor geprüft sind. |
| Gas Zählerstand Abrechnungsbeginn | Trage den Zählerstand laut Rechnung oder Vertrag zu diesem Datum ein. Mit −1 deaktivierst du die Vertragsabrechnung. |
| Gas bisher gezahlte Abschläge einstellen | Gib die Summe der tatsächlich in diesem Zeitraum gezahlten Abschläge ein. |
| Gas Anzahl bereits gezahlter Abschläge | Trage ein, wie viele Abschläge im aktuellen Zeitraum bereits bezahlt wurden. |
| Gas Referenz Jahresverbrauch | Übernimm den historischen Jahresverbrauch in kWh aus einer repräsentativen Jahresrechnung. Wenn du ihn nicht kennst, belasse den Wert bei 0. |
| Gas Meldeintervall | Lege fest, in welchem Abstand der ESP32 Werte sendet. Der Standard sind fünf Sekunden für Messwerte. Heartbeat und Basisdiagnose arbeiten davon unabhängig. |
| Gas Durchfluss Timeout | Lege fest, nach wie vielen Sekunden ohne Impuls der laufende Verbrauch als beendet gilt. Der Standard sind 120 Sekunden. |
| Alarmgrenzen | Passe bei Bedarf die Grenzen für Vorwarnung, Tagesmenge, Dauer, WLAN-Signal und erwartete Nachzahlung an. Bei optionalen mengen- oder kostenbasierten Warnungen deaktiviert 0 die entsprechende Warnung. |

Die Werkseinstellungen für Tarif, Abschlag und historische Jahresmenge sind neutral (0 EUR bzw. 0 kWh). Trage deshalb deine eigenen Angaben ein, aktiviere nach Prüfung den Tarif-Schalter oder lass dich vom [Gasvertrag-Skill](../.agents/skills/gasvertrag-konfigurieren/SKILL.md) dabei unterstützen. Wenn du den bisherigen Tages-, Monats- oder Jahresverbrauch nicht kennst, trage keine geschätzten historischen Mengen ein. Passe bei einer frischen Installation nach dem Werkbanktest die drei Periodenwerte separat an die tatsächlich bekannten Mengen an; der Gesamtzählerabgleich allein entfernt Testimpulse dort nicht. Die Messreihe beginnt dann mit der Installation. Eine Korrektur des Gesamtzählerstands ist kein neuer Verbrauch, aber die Langzeitstatistik von Home Assistant kann einen Sprung als Verbrauch interpretieren. Stelle den korrekten Stand daher ein, bevor du den Sensor zum Energiedashboard hinzufügst.

### Hilfe zum Energiedashboard

Öffne in Home Assistant **Energie → Konfiguration → Gas → Gaszähler hinzufügen** und wähle den fortlaufenden Sensor **Gaszählerstand** mit `device_class: gas`, `state_class: total_increasing` und der Einheit `m³`. Der aktuelle Durchfluss (m³/h) und der täglich zurückgesetzte Sensor sind dafür ungeeignet. Es kann etwas dauern, bis die Statistiken erscheinen.

Wenn du eine Geräteklasse-Warnung siehst, entferne den irrtümlich gewählten Sensor und füge den Gesamtzähler hinzu. Unter **Entwicklerwerkzeuge → Statistik** kannst du prüfen, ob es Statistikfehler gibt. Wenn du im Energiedashboard einen festen Preis in EUR/m³ verwenden möchtest, multipliziere den Arbeitspreis in EUR/kWh mit dem Umrechnungsfaktor. Alternativ stellt **Gas Arbeitspreis pro m³** diesen Wert direkt als Sensor bereit. Die Firmware berücksichtigt den Grundpreis separat. Trage daher nicht einfach die Zahl aus der Rechnung unverändert als EUR/m³ ein.

## Warnungen und Offline-Erkennung

### Offline-Watchdog (optional, empfohlen)

Lade die [Watchdog-Konfiguration](../homeassistant/packages/gaszaehler_watchdog.yaml) herunter und kopiere sie in den Konfigurationsordner `packages/` von Home Assistant. Falls du die [Packages](https://www.home-assistant.io/docs/configuration/packages/) noch nicht aktiviert hast, ergänze in deiner `configuration.yaml` den folgenden Eintrag. Wenn ein `homeassistant:`-Block bereits existiert, erweitere diesen, statt einen zweiten Block anzulegen.

```yaml
homeassistant:
  packages: !include_dir_named packages
```

Prüfe deine Home-Assistant-Konfiguration und starte Home Assistant danach neu. Im Bereich der Helfer oder Entitäten erscheinen die neuen Einstellungen.

1. Trage bei **Gas Watchdog Heartbeat Entität** die tatsächliche ID deines ESPHome-Sensors „Letztes Lebenszeichen“ ein. Sie kann zum Beispiel `sensor.gaszahler_letztes_lebenszeichen` lauten, du musst aber die ID deines Gerätes verwenden.
2. Lege in **Gas Watchdog Offline Schwelle** fest, nach wie vielen Sekunden ohne Heartbeat der Offline-Alarm ausgelöst werden soll. Du kannst mindestens 60 Sekunden einstellen. Die Schwelle sollte deutlich länger als das Heartbeat-Intervall sein.
3. Füge bei Bedarf **Gas Watchdog Letzter Kontakt**, **Sekunden seit Kontakt** und **Gas Watchdog Offline** deinem Dashboard hinzu.

Der Watchdog behält den letzten gültigen Zeitstempel auch bei Verbindungsverlust und prüft etwa alle fünf Sekunden. Sobald der ESP32 ausfällt, wird HA den Alarm auslösen, solange HA selbst läuft. Ein nie erreichter Sensor kann direkt als offline gelten. Ein ausgeschalteter HA-Server kann keine Nachricht verschicken.

### Push-Warnungen

Kopiere die [Push-Automationsvorlage](../homeassistant/blueprints/automation/gaszaehler/gaszaehler_alarm_blueprint.yaml) in den gleichnamigen Unterordner unter deiner Home-Assistant-Konfiguration und lade die Blueprints neu. Alternativ kannst du die folgende URL in Home Assistant als Blueprint importieren.

```text
https://github.com/Ben1991/homeassistant-gaszaehler/blob/main/homeassistant/blueprints/automation/gaszaehler/gaszaehler_alarm_blueprint.yaml
```

Öffne **Einstellungen → Automatisierungen & Szenen → Blueprints**. Wähle die Vorlage *Gaszähler V9 – Push-Warnungen* und erstelle eine Automation. Wähle die gewünschten Warnsensoren (Binärsensoren) aus und trage deinen Benachrichtigungsdienst `notify.mobile_app_…` ein. Den exakten Dienst findest du unter **Entwicklerwerkzeuge → Aktionen**. Du kannst alternativ selbst eine HA-Automation erstellen, die beim Wechsel eines Warnsensors auf `on` eine Nachricht sendet. Für Push-Nachrichten brauchst du die HA Companion App und musst Benachrichtigungen erlauben. Die [HA Push-Dokumentation](https://companion.home-assistant.io/docs/notifications/notifications-basic/) erklärt die Einrichtung.

| Warnung | Standard |
|---|---|
| Abschlag fast erreicht / überschritten | Ab 80 % erhältst du eine Vorwarnung. Bei mehr als 100 % wird die Überschreitung gemeldet. |
| Hoher Tagesverbrauch | Die Warnung wird bei mehr als 10 m³ am Tag aktiv. |
| Dauerverbrauch auffällig | Die Warnung wird bei mindestens drei Stunden wiederkehrender Impulse ohne längere Unterbrechung aktiv. |
| WLAN schwach | Die Warnung wird unter −80 dBm aktiv. |
| Nachzahlung erwartet | Die Warnung wird bei einer prognostizierten Nachzahlung von mehr als 50 EUR aktiv. |
| Offline | Der HA-Watchdog meldet den Ausfall nach 60 Sekunden ohne Heartbeat. |

Wähle nur die Warnsensoren aus, für die du tatsächlich Nachrichten bekommen möchtest. Wenn ein Sensor erneut aktiv wird, etwa nach einem Neustart oder Verbindungsverlust, kann Home Assistant erneut benachrichtigen. Um die Automation zu testen, kannst du vorübergehend eine Budgetgrenze reduzieren und sie anschließend wieder korrekt einstellen. Führe keine sicherheitsrelevanten Tests an der Gasanlage durch.

## Wie werden Verbrauch und Kosten berechnet?

```text
Volumen = Anzahl Impulse × m³ je Impuls
Durchfluss = Impulse/min × 60 × m³ je Impuls
Energie (kWh) = Volumen (m³) × Brennwert (kWh/m³) × Zustandszahl
Aktuelle Gas-Eingangsleistung (kW) = m³/h × Umrechnungsfaktor
Verbrauchskosten = kWh × EUR/kWh
Monatskosten = bisherige Verbrauchskosten + voller Monatsgrundpreis
```

Die angezeigte Gasleistung beschreibt die zugeführte Brennstoffenergie. Sie gibt nicht an, wie viel Wärme die Heizung tatsächlich abgibt. Bei wenigen Impulsen kann der berechnete Durchfluss stärker schwanken oder erst mit Verzögerung auf null zurückgehen. Für die Tages-, Jahres- und Vertragskosten berücksichtigt die Firmware den Grundpreis anteilig bis zum aktuellen Zeitpunkt. Die Monatskosten enthalten wie beim Wasserprojekt nur den zeitanteiligen Grundpreis bis zum aktuellen Zeitpunkt. Der Vormonat enthält den vollen Grundpreis.

Die Kostensensoren berechnen Schätzwerte zum jeweils hinterlegten Tarif. Wenn du den Tarif änderst, werden die angezeigten Verbrauchsmengen mit den neuen Preisen berechnet. Frühere Preiszeiträume werden dabei nicht separat abgerechnet. Der Abschlag ist eine Zahlung an den Versorger. Deshalb können die Verbrauchskosten im Winter den Abschlag übersteigen, ohne dass am Jahresende eine Nachzahlung entsteht.

Der Abrechnungszeitraum umfasst ein Jahr ab dem eingegebenen Startdatum. Verbrauch ergibt sich aus der Differenz des aktuellen physischen Zählerstands zum Startwert. Der saisonale Schätzwert nutzt ein vereinfachtes Monatsprofil (keine Wetterdaten). Solange weniger als 30 Tage bzw. weniger als 20 % des modellierten Jahresverbrauchs vergangen sind, verwendet die Firmware den eingetragenen historischen Jahresverbrauch. Ohne Referenz bleibt die Prognose bis zu ausreichenden Daten unbekannt. Später wird der bereits erfasste Verbrauch saisonal hochgerechnet. Prognostizierter Saldo = erwartete Jahreskosten − (bereits gezahlte Summe + verbleibende Anzahl geplanter Abschläge × aktueller Abschlag). Positive Werte bedeuten erwartete Nachzahlung, negative Erstattung.

Wenn eine neue Rechnung beginnt, aktualisiere das Startdatum, den Startzählerstand, die gezahlte Summe und die Anzahl der Zahlungen. Nach Ablauf des vorherigen Zeitraums zeigt die Firmware erst dann wieder eine Vertragsprognose an, wenn du diese Daten neu gesetzt hast. Die Zähler für das Kalenderjahr, den Monat und den Tag wechseln automatisch in der Zeitzone Europe/Berlin.

Solange der ESP32 läuft, zählt er unabhängig von seinem fünfsekündigen Meldeintervall jeden erkannten Impuls. Bei einem Stromausfall kann er keine Impulse erfassen. Zusätzlich können Impulse verloren gehen, die noch nicht im Flash-Speicher gesichert waren, denn die Firmware schreibt derzeit einmal pro Minute. Wenn der ESP32 nach einem Neustart keine gültige Uhrzeit kennt, kann er Impulse keinem Kalendertag sicher zuordnen. Solche Impulse bleiben im Gesamtzähler enthalten und werden zusätzlich kumulativ im Diagnosewert Gas ohne gültige Uhrzeit erfasst angezeigt. Sie werden nach Synchronisation nicht einer Kalenderperiode zugeschlagen. Bereits nach früherer Logik zugeordnete Impulse werden nicht rückwirkend umgebucht. Historische Vergleiche entstehen erst während des Betriebs. Fehlende Tage sind keine gemessenen Nulltage und unvollständige Tage nach Installation oder Ausfällen können Mittelwerte verzerren. Vergleiche die Werte deshalb regelmäßig mit dem mechanischen Zähler.

## Updates und Datensicherung

Lade für ein OTA-Update die aktuelle YAML-Datei herunter. Übernimm deine bisherigen Anpassungen, die Board-Einstellungen, die Pulsgröße und deine unveränderten Secrets. Starte das Update im ESPHome Device Builder über **Install → Wirelessly** oder verwende die folgenden Befehle in der Kommandozeile.

```shell
esphome config gaszaehler.yaml
esphome run gaszaehler.yaml --device gaszaehler.local
esphome logs gaszaehler.yaml --device gaszaehler.local
```

Aktiviere gegebenenfalls deine virtuelle Python-Umgebung oder nutze wie oben `python -m esphome`. Falls der Name `gaszaehler.local` nicht erreichbar ist, verwende stattdessen die echte IP-Adresse aus dem Router oder den Logs. Sichere vor dem Update die Anfangs- und Endzählerstände sowie die Home-Assistant-Konfiguration. Unterbrich das Update nicht und kontrolliere danach Logs, Heartbeat und Zählerstand. Normale OTA-Updates löschen die gespeicherten Daten üblicherweise nicht. Ein vollständiges Löschen des Flash-Speichers setzt dagegen die Zählhistorie zurück. Falls du zuvor einen Prototyp ohne API- oder OTA-Schutz verwendet hast, benötigst du beim Wechsel auf diese öffentliche Version möglicherweise eine USB-Installation. Verbinde Home Assistant anschließend gegebenenfalls mit dem neuen API-Schlüssel.

## Fehlerbehebung

| Problem | Prüfen / Lösung |
|---|---|
| Kein COM-Port | Prüfe, ob dein Kabel Daten überträgt, probiere einen anderen USB-Port und kontrolliere den Gerätemanager bzw. die USB-Zugriffsrechte. |
| Compilerfehler / fehlende Dateien | Prüfe zuerst den freien Speicher und die konkrete Fehlermeldung. Bei einem beschädigten Build kannst du `esphome clean gaszaehler.yaml` ausführen und erneut bauen. Installiere bei einer beschädigten Toolchain nur die betroffenen Komponenten neu, statt wahllos Dateien zu löschen. |
| Upload fehlgeschlagen | Wähle den richtigen Port und schließe andere Programme, die ihn verwenden. Beachte die BOOT-/RESET-Tastenfolge deines Boards und probiere gegebenenfalls USB statt OTA. |
| WLAN Authentication Failed | Kontrolliere WLAN-Name und Passwort einschließlich Leerzeichen sowie das 2,4-GHz-Netz, den Empfang und die WLAN-Sicherheit. |
| HA findet Gerät nicht | Suche die IP im Router oder in den Logs und prüfe TCP-Port 6053 im lokalen Netz, den API-Schlüssel und die HA-Integration. Leite den Port nicht ins Internet weiter. |
| Kein Impuls auf der Werkbank | Gehe zuerst die [Messanleitung A–D](messanleitung.md) durch. Prüfe den GPIO4-Anschluss, den Pull-up, den passiven NO-Kontakt und den Durchgang. Teste mit einem Magneten ausschließlich fern vom Gaszähler. |
| Prüftest okay, Zähler liefert keine Impulse | Warte auf die normale Änderung der Ziffern und vergleiche die Sensorposition und Zählwerksvariante mit der Herstellerdokumentation. Öffne keine Plombe. |
| Zu viele/zu wenige Impulse | Vergleiche den Pulswert am Zähler mit der Konfiguration und suche nach Wackelkontakten, Kontaktprellen oder Signalstörungen. Ändere die Filtergröße nur auf der Werkbank nach Prüfung der Signalzeiten. |
| „Vor Stunden“ bei HA-Entität | Diese Anzeige kann bedeuten, dass sich der Messwert zuletzt vor Stunden geändert hat. Prüfe deshalb den Heartbeat und den HA-Watchdog. |
| Tages-/Monatswerte unbekannt | Prüfe die HA-Verbindung und ob die Uhrzeit synchronisiert ist. |
| Falsche Kosten | Kontrolliere EUR statt Cent, den monatlichen Grundpreis, den Umrechnungsfaktor aus Brennwert und Zustandszahl sowie die Pulsgröße und Startwerte. |
| Prognose fehlt | Prüfe das Vertragsdatum, den Startzählerstand, den Referenzverbrauch und den Abschlag. Stelle die Werte nach Vertragsablauf neu ein. |
| Offline-Alarm trotz WLAN | Prüfe die tatsächliche Heartbeat-Entitäts-ID, den letzten Kontakt, die HA-Zeitzone, die API-Verbindung und die eingestellte Watchdog-Schwelle. |

Für dauerhaften Betrieb empfiehlt sich eine stabile Versorgung und gute WLAN-Verbindung. Weder ESPHome noch HA benötigen für das Auslesen eine Cloud; Push-Nachrichten können je nach Mobile-App-Konfiguration Internetzugriff verwenden.

### Bei Störungen am Reedkontakt

Die Standardverdrahtung braucht keinen zusätzlichen Widerstand. Erst wenn die [Messanleitung](messanleitung.md) auf der Werkbank durchgeführt wurde und Signalstörungen fachkundig bestätigt wurden, kann bei störanfälligen langen Leitungen ein Pull-up-Widerstand von 4,7–10 kΩ zwischen GPIO4 und 3,3 V helfen. Schließe ihn ausschließlich auf der Werkbank stromlos und fern von der Gasanlage an. Wiederhole nach einer Änderung sämtliche Werkbankprüfungen. Mit einem Multimeter kannst du den nicht angeschlossenen Kontakt prüfen. Ohne Testmagnet muss der Schließerkontakt offen sein, bei Annäherung muss er sich schließen. Schließe kein Fremdspannungssignal am ESP32 an.

Für alle Montagearbeiten gilt der [Sicherheitshinweis der Einsteigeranleitung](../README.md#wichtig-sicherheit).

[← Zurück zur Einsteigeranleitung](../README.md)


### Hinweise zum Update auf den neuen Entwicklungsstand

- **Abrechnungsbeginn Datum** ist jetzt ein echtes Datumsauswahlfeld (Home Assistant ab 2024.4). Der bisherige gespeicherte Textwert wird intern weiterverwendet; ein gültiges Datum erscheint automatisch im neuen Feld. Die frühere Textentität wird nicht mehr von der Firmware angeboten. Prüfe das Datum nach OTA und passe Automationen, die das alte Texteingabefeld verwenden, an die neue `date`-Entität an. Die alte Entität kann in Home Assistant als nicht verfügbar verbleiben. Das Datum darf zwischen 2000 und 2099 liegen; ein ungültiges oder abgelaufenes Datum ergibt keine aktuelle Vertragsabrechnung. Mit Startzählerstand −1 lässt sich die Abrechnung deaktivieren.
- Monatliche und tägliche Grundkosten wachsen entsprechend dem bereits vergangenen Kalenderzeitraum; der Vormonat enthält den vollen Monatsgrundpreis. Budgetwarnungen beziehen sich auf die bisher angefallenen Kosten, nicht auf den gesamten zukünftigen Monatsgrundpreis.
- Impulse ohne sichere Kalenderzuordnung werden nur im Gesamtzähler und im Diagnosewert **Gas ohne gültige Uhrzeit erfasst** gezählt. Sie werden bei Zeitsynchronisation nicht nachträglich einem Tag zugeschlagen. Der Diagnosewert ist kumulativ, keine zusätzliche Verbrauchsmenge. Prüfe und korrigiere bei Bedarf bekannte Periodenmengen manuell.
- Der neue Schalter **Gas Tarif konfiguriert** ist nach dem ersten Update zunächst aus. Die bisher gespeicherten Preise, der Umrechnungsfaktor und Abschläge bleiben bestehen. Kontrolliere sie und aktiviere den Schalter bewusst. Bis dahin zeigen die Kostenschätzungen keinen Zahlenwert an; Verbrauch, Energie und Abschlagszahlungen bleiben verfügbar. Kostenwarnungen sind deaktiviert. Bereits früher zugeordnete Impulse werden nicht umgebucht.
- Einige Sensoren erhalten direkt in der Firmware neue Namen und damit gegebenenfalls neue Entitäts-IDs. Andere Einstellungen und Zählerstände bleiben erhalten. Mit der [Übersicht zur Namensmigration](anzeigenamen.md) kannst du vorhandene HA-Verweise auf die neuen Namen umstellen.


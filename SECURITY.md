# Sicherheitsrichtlinie

## Unterstützte Versionen

Sicherheitskorrekturen werden nach Möglichkeit für den aktuellen Stand auf `main` bereitgestellt. Ältere Firmwarestände werden nicht zwingend separat gepflegt. Prüfe vor einem Update die Anleitung und sichere deine Zählerstände.

## Schwachstellen vertraulich melden

Bitte melde mögliche Sicherheitslücken über [GitHub Private Vulnerability Reporting](https://github.com/Ben1991/homeassistant-gaszaehler/security/advisories/new), nicht in einem öffentlichen Issue.

Beschreibe die betroffene Version, die Voraussetzungen, die Auswirkungen, eine nachvollziehbare Reproduktion und gegebenenfalls mögliche Gegenmaßnahmen. Entferne persönliche Daten, reale Zugangsdaten, IP-Adressen und Vertragsinformationen aus Anhängen und Logs. Teste nur auf eigenen Geräten oder mit ausdrücklicher Erlaubnis.

Der Maintainer kann die Meldung prüfen und eine Korrektur abstimmen. Bitte veröffentliche keine ausnutzbaren Details, solange die Prüfung und eine verantwortungsvolle Veröffentlichung noch ausstehen. Das Projekt ist ein Freizeitprojekt; feste Reaktionszeiten können nicht garantiert werden.

## Sicherer Betrieb

Verwende ein individuelles WLAN-Passwort, einen individuellen ESPHome-API-Schlüssel und ein starkes OTA-Passwort. Veröffentliche niemals `secrets.yaml`, individuelle Firmware-Binaries oder private Konfigurationen. Leite ESPHome-Dienste nicht ungeprüft ins Internet weiter.

Der Leser dient ausschließlich der Verbrauchserfassung. Er ist kein Gaswarnmelder und keine Sicherheitseinrichtung. Bei Fragen zur sicheren Montage gelten die Hinweise in der [README](README.md) und die Vorgaben des Messstellenbetreibers bzw. Herstellers.

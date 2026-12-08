# Event-Preisliste – Dokumentation

Event-Preisliste ist eine selbst gehostete, mobilfreundliche Preisliste für Adventmärkte, Feuerwehrfeste, Vereinsfeste und andere Veranstaltungen. Für jedes Event entstehen eine öffentliche Seite, Standansichten, QR-Codes und optional ein interaktiver Lageplan.

- **Aktuelle Version:** 1.3.0
- [Gemeinsame Projektübersicht](https://thoms263.github.io/)
- [Live-Sandbox mit Beispieldaten](https://thoms263.github.io/event-preisliste/)
- [Quellcode und Releases](https://github.com/ThomS263/event-preisliste)
- [Offizielle HACS-Aufnahme](https://github.com/hacs/default/pull/15143)
- Lizenz: GNU AGPL v3.0

![Veranstaltungsübersicht](https://raw.githubusercontent.com/ThomS263/event-preisliste/main/docs/screenshots/veranstaltungen.png)

## Funktionen

- Mehrere Veranstaltungen und Stände getrennt verwalten
- Kategorien, Preise, Allergene, Kennzeichnungen und Ausverkauft-Status
- Deutsche und englische Texte
- Öffnungszeiten, Kontakte, Favoriten und Stand-QR-Codes
- Interaktiver Lageplan mit Stand-, WC-, Eingangs- und Erste-Hilfe-Punkten
- Zeitgesteuerte Veröffentlichung und Eventvorlagen
- CSV-Import/-Export, ZIP-Backup und automatische Sicherungen
- Kassenmodus ohne Zahlungsabwicklung, zeitgesteuerte Angebote und Offline-Ansicht
- A4-Druckansicht sowie eigene QR-Plakate pro Stand
- Installierbare PWA mit für Handys optimierter Oberfläche
- Nur lesbare Home-Assistant-Integration über HACS
- Eingeschränkte Standbetreiberkonten, die ausschließlich den zugewiesenen Stand bearbeiten
- Artikelbilder, nachvollziehbarer Preisverlauf und datensparsame Besucherstatistik ohne IP-Speicherung

## Schnellstart mit CasaOS

1. [CasaOS-YAML für Version 1.3.0](https://raw.githubusercontent.com/ThomS263/event-preisliste/v1.3.0/Apps/EventPreisliste/docker-compose.yml) vollständig kopieren.
2. In CasaOS **App Store → Custom Install → Import** öffnen.
3. YAML einfügen und installieren.
4. Die Kachel auf Port `8090` öffnen und beim ersten Start ein Adminpasswort festlegen.
5. Veranstaltung, Stände und Preise anlegen und anschließend veröffentlichen.

## Dokumentation

- [Installation und Aktualisierung](Installation-und-Aktualisierung)
- [Bedienung und Lageplan](Bedienung-und-Lageplan)
- [Home Assistant und HACS](Home-Assistant-und-HACS)
- [Sicherheit und Backup](Sicherheit-und-Backup)
- [Fehlerbehebung](Fehlerbehebung)

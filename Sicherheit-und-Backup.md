# Sicherheit und Backup

## Empfehlungen

- Ein langes, eigenes Adminpasswort verwenden.
- Für Internetzugriff ausschließlich HTTPS über einen vertrauenswürdigen Reverse Proxy oder Tunnel verwenden.
- Den Dienst nur öffentlich freigeben, wenn dies wirklich nötig ist.
- Vor Updates und größeren Änderungen ein Backup herunterladen.
- Das Datenverzeichnis zusätzlich auf einen zweiten Datenträger sichern.

Die Anwendung verwendet Login-Ratenbegrenzung, Same-Origin-Prüfung, Sicherheitsheader, eingeschränkte Containerrechte und validiert hochgeladene Planbilder sowie Wiederherstellungsarchive.

## Sicherungen

In **Verwaltung → Sicherheit & Backup** kann eine ZIP-Sicherung heruntergeladen werden. Automatische Sicherungen werden regelmäßig erstellt und vor der Bereitstellung geprüft.

Eine Wiederherstellung überschreibt Anwendungsdaten. Deshalb vorher immer ein zusätzliches Backup herunterladen und das Archiv zuerst mit der eingebauten Prüfung kontrollieren.

## Home-Assistant-Token

Für Home Assistant wird ein eigenes, nur lesbares Statustoken verwendet. Niemals das Adminpasswort oder einen GitHub-Token in Home Assistant eintragen. Das Statustoken kann in der Verwaltung erneuert werden.

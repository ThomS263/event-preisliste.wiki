# Home Assistant und HACS

Event-Preisliste ist im offiziellen HACS-Standardkatalog enthalten. Die Integration liest ausschließlich zusammengefasste Statusdaten und verändert keine Veranstaltungen oder Preise.

1. In der Event-Verwaltung den **Statustoken** kopieren. Das ist weder das Adminpasswort noch ein GitHub-Token.
2. In HACS nach **Event-Preisliste** suchen und installieren.
3. Home Assistant neu starten.
4. Unter **Einstellungen → Geräte & Dienste → Integration hinzufügen** nach „Event-Preisliste“ suchen.
5. Serveradresse, beispielsweise `http://192.168.1.20:8090`, und Statustoken eintragen.

Die Integration zeigt Erreichbarkeit, Version, Veranstaltungen, Angebote, Stände, Kartenpunkte und ausverkaufte Angebote.

Wird das Statustoken in der Event-Verwaltung erneuert, ist das alte Token sofort ungültig. In Home Assistant muss dann das neue Token eingetragen werden.

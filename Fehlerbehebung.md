# Fehlerbehebung

## Container startet nicht: Port belegt

Nur den Host-Port links vom Doppelpunkt ändern, beispielsweise von `8090:8080` auf `8091:8080`. Der interne Container-Port bleibt `8080`.

```bash
docker compose ps
docker compose logs --tail 100 event-preisliste
```

## QR-Code öffnet eine falsche Adresse

`EVENT_PUBLIC_URL` muss auf die tatsächlich erreichbare Basisadresse zeigen, ohne zusätzlichen Pfad. Für Zugriff aus dem Internet HTTPS verwenden. Nach einer Änderung den Container neu erstellen und den QR-Code erneut herunterladen.

## CasaOS-Kachel funktioniert nicht

In den CasaOS-Einstellungen kontrollieren:

- Host-Port `8090` oder ein anderer freier Port
- Container-Port `8080`
- Web-UI-Pfad `/`
- Datenpfad `/DATA/AppData/event-preisliste/data` nach `/data`

## Home Assistant meldet ungültige Anmeldung

Das Statustoken aus der Verwaltung verwenden, nicht das Adminpasswort und nicht einen GitHub-Token. Falls das Token erneuert wurde, die Integration mit dem neuen Token erneut authentifizieren.

## Status prüfen

`http://SERVER-IP:8090/health` muss eine erfolgreiche Antwort mit Versionsnummer liefern. Bei Fehlern zuerst Containerstatus, Protokoll und freien Speicher kontrollieren.

# Installation und Aktualisierung

## CasaOS

1. [Importdatei öffnen](https://raw.githubusercontent.com/ThomS263/event-preisliste/v1.3.0/Apps/EventPreisliste/docker-compose.yml) und vollständig kopieren.
2. In CasaOS **App Store → Custom Install → Import** wählen.
3. YAML einfügen und installieren.
4. Optional `EVENT_PUBLIC_URL` auf eine öffentlich erreichbare HTTPS-Adresse setzen.
5. Die Kachel öffnen und beim ersten Start ein starkes Adminpasswort festlegen.

Die Daten liegen dauerhaft unter `/DATA/AppData/event-preisliste/data`. Der Host-Port ist `8090`, der interne Container-Port bleibt `8080`.

## Docker Compose

```bash
git clone https://github.com/ThomS263/event-preisliste.git
cd event-preisliste
cp .env.example .env
docker compose up -d --build --wait
```

Danach `http://SERVER-IP:8090/admin/login` öffnen. Für öffentliche QR-Codes in `.env` eine erreichbare HTTPS-Adresse als `EVENT_PUBLIC_URL` eintragen.

## Aktualisieren

Vorher in der Verwaltung ein Backup herunterladen. Bei CasaOS anschließend den Image-Tag auf die [neueste Version](https://github.com/ThomS263/event-preisliste/releases/latest) ändern und den Container neu erstellen. Diese Werte nicht verändern:

- Datenpfad: `/DATA/AppData/event-preisliste/data`
- Container-Pfad: `/data`
- Container-Port: `8080`

Bei einer Git-Installation:

```bash
cd event-preisliste
git pull --ff-only origin main
docker compose up -d --build --wait
```

`http://SERVER-IP:8090/health` zeigt danach die aktive Version.

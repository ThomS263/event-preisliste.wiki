# Bedienung und Lageplan

## Veranstaltung erstellen

1. `/admin/login` öffnen und anmelden.
2. Im Dashboard eine Veranstaltung anlegen.
3. Titel, Untertitel, Datum, Ort, Farbe und Veröffentlichungszeit festlegen.
4. Stände hinzufügen und jedem Stand Artikel, Öffnungszeiten und Kontaktdaten zuordnen.
5. Vorschau und QR-Code prüfen, danach das Event veröffentlichen.

Artikel unterstützen Kategorien, Beschreibung, Europreis, Allergene, Kennzeichnungen wie `vegan` und einen Ausverkauft-Status. Deutsche und englische Bezeichnungen können getrennt gepflegt werden.

## Standbetreiber und Rollen

Administratoren können für jeden Stand ein eigenes Betreiberkonto anlegen. Ein Betreiber meldet sich auf derselben Loginseite mit Benutzername und Passwort an, sieht danach aber ausschließlich den zugewiesenen Stand. Er darf dort Öffnungsstatus, Preise und Ausverkauft-Status ändern. Events, andere Stände, Konten, Sicherungen und globale Einstellungen bleiben gesperrt. Konten können deaktiviert, mit einem neuen Passwort versehen oder gelöscht werden.

## Artikelbilder, Preisverlauf und Statistik

- Pro Artikel kann ein PNG-, JPEG- oder WebP-Bild hochgeladen werden. Der Server prüft Dateityp und Pixelgrenzen und speichert eine optimierte WebP-Version.
- Jede Preisänderung wird mit altem Preis, neuem Preis, Zeitpunkt und Rolle protokolliert. Der Verlauf erscheint in der Verwaltung.
- Ein öffentlicher Eventbesuch wird höchstens einmal pro Sitzung, Kalendertag und Event gezählt. Dabei werden keine IP-Adressen oder Gerätekennungen gespeichert.

## Interaktiver Lageplan

1. Die Veranstaltung in der Verwaltung öffnen.
2. Unter **Interaktiver Plan** ein PNG-, JPEG- oder WebP-Bild bis 2 MB hochladen.
3. Die gewünschte Position im Plan antippen.
4. Name, Art und Beschreibung eingeben und **Punkt hinzufügen** wählen.
5. Bei Standpunkten den passenden Stand verknüpfen.

Gäste können die Punkte anschließend antippen und direkt zur jeweiligen Standansicht wechseln. Zusätzlich stehen Punkte für Essen, Getränke, WC, Eingang, Information und Erste Hilfe zur Verfügung.

## QR-Codes

Der Event-QR-Code verwendet `EVENT_PUBLIC_URL`. Vor dem Drucken immer mit einem Handy testen, das nicht mit dem Server-WLAN verbunden ist. Für einzelne Stände können eigene QR-Codes und Schilder erzeugt werden.

## Kassenmodus, Offline und Druck

Im Kassenmodus werden Artikel angetippt, Mengen angepasst und die Gesamtsumme berechnet. Es werden keine Zahlungsdaten erfasst oder verarbeitet. Zeitfenster steuern automatisch, ob Frühstücks-, Mittags- oder Abendangebote sichtbar sind.

Die Besucheransicht hält zuletzt geladene Preislisten und den Lageplan für schwache Verbindungen im Browsercache bereit. Für Papierausgaben gibt es eine eventweite A4-Preisübersicht sowie ein QR-Plakat pro Stand. Der vollständige CSV-Import und -Export enthält deutsche und englische Texte, Sichtbarkeit, Ausverkauft-Status und Zeitfenster.

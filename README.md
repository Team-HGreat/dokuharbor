# HGreat's DokuHarbor (Beta)

> **Beta:** DokuHarbor ist neu. Prüfe bitte ab und zu, ob alle wichtigen Dokumente angekommen sind, und melde Fehler gern über die Issues.

**Rechnungen und Dokumente aus deinen Mail-Postfächern automatisch sortiert ablegen.**
DokuHarbor liest deine Postfächer, erkennt Rechnungen, Verträge, Versicherungen, Garantien und andere wichtige Dokumente und legt sie mit sauberem Dateinamen in Ordnern ab – auf deinem PC oder deinem eigenen Server.

![Dokumente mit Vorschau](bilder/dokumente.png)

## ⚠️ Das Gerät muss eingeschaltet sein

| Fassung | Damit automatisch archiviert wird, … |
|---|---|
| **Windows / Linux** | … muss der PC eingeschaltet sein und DokuHarbor laufen (auch im Hintergrund, Symbol im Infobereich). Im Ruhezustand passiert nichts. |
| **Docker** | … muss der Server oder das NAS laufen. Dein PC darf aus sein. |

War das Gerät zur geplanten Zeit aus, holt DokuHarbor den Lauf beim nächsten Start nach. Unter „Einstellungen → Programm“ kannst du DokuHarbor mit dem PC starten lassen. Wer den PC selten an hat, ist mit der Docker-Fassung besser bedient.

## Funktionen

- Gmail, GMX, WEB.DE, iCloud, Yahoo, AOL, T-Online, A1, freenet, IONOS, STRATO, Posteo, mailbox.org, Fastmail, Orange, Free, La Poste, Libero und jeder andere Anbieter mit IMAP; mehrere Konten möglich
- täglich, wöchentlich oder monatlich, dazu „Jetzt prüfen“
- Dokumente in der App durchsuchen, mit Vorschau ansehen, öffnen und herunterladen
- Nicht zuordenbare Dokumente kommen in einen eigenen Ordner und lassen sich mit einem Klick zuordnen, auf Wunsch gleich für alle künftigen Mails des Absenders
- Excel-Übersicht über alle abgelegten Dokumente
- Deutsch, English, Español, Français, Italiano

**Outlook, Hotmail und Microsoft 365 funktionieren derzeit nicht.** Microsoft verlangt dafür eine eigene Freigabe, die noch fehlt.

## Installation

**Windows:** `DokuHarbor-Setup-x.y.z.exe` aus dem [neuesten Release](https://github.com/Team-HGreat/dokuharbor/releases/latest) – aktualisiert sich selbst. Ohne Installation: `DokuHarbor-Portable-x.y.z.exe`. Die Programme sind nicht signiert; Windows zeigt beim ersten Start deshalb eine SmartScreen-Warnung („Weitere Informationen → Trotzdem ausführen“).

**Linux:** AppImage (aktualisiert sich selbst) oder `.deb`.

**Server / NAS (Docker):** [`docker-compose.yml`](docker-compose.yml) in einen Ordner legen, dann

```sh
docker compose up -d
docker logs dokuharbor    # zeigt den Einrichtungscode für den ersten Start
```

und im Browser `http://<server>:8577` öffnen.

## Datenschutz und Sicherheit

- Mails werden nur gelesen: nie verändert, gelöscht oder als gelesen markiert. Abgelegte Dokumente werden nie überschrieben.
- Alles bleibt auf deinem Gerät. DokuHarbor verbindet sich nur mit deinen Mail-Anbietern; die PC-Fassung sucht zusätzlich auf GitHub nach Updates.
- Verwende App-Passwörter. Sie werden verschlüsselt gespeichert. Der Schlüssel liegt auf demselben Gerät (in der installierten Windows-Fassung an dein Windows-Konto gebunden) – schütze also den Zugang zum Gerät und zu deinen Sicherungen.
- Docker: Wer das Passwort der Oberfläche kennt, sieht die Dokumente aller Konten. Nicht ungeschützt ins Internet stellen; hinter einem HTTPS-Proxy `HTTPS_ONLY: "1"` setzen.

---

## English

**Files invoices and documents from your mailboxes automatically – on your PC or your own server.**

> **⚠️ The device must be switched on.** Windows/Linux: the PC must be on and DokuHarbor must be running (background is fine). Docker: the server must be running, your PC may be off. If the device was off at the scheduled time, the run is made up for at the next start.

Works with Gmail, GMX, iCloud, Yahoo and any other IMAP provider. **Outlook, Hotmail and Microsoft 365 do not work at the moment.** Emails are only read, never changed. Downloads: [latest release](https://github.com/Team-HGreat/dokuharbor/releases/latest); for Docker use [`docker-compose.yml`](docker-compose.yml) and read the setup code with `docker logs dokuharbor`.

---

Ein Hafen, viele Werkzeuge. **[Mehr aus der Harbor-Familie →](https://harbor.team-hgreat.com.de/)**

© 2026 Team HGreat

# EE-Messenger - Windows Build & Update-Anleitung

## Voraussetzungen (Build-PC)

- Node.js 18+ (https://nodejs.org)
- Yarn: `npm install -g yarn`
- Windows (fuer den Windows-Build)

## App bauen

```bash
# 1. Abhaengigkeiten installieren
yarn install

# 2. Element Web herunterladen
yarn run fetch

# 3. Windows .exe + Update-Pakete erstellen
yarn run build:64
```

Ergebnis im `dist/`-Ordner:
```
dist/
  EE-MessengerSetup.exe          <- Installer zum Weitergeben
  EE-Messenger-1.11.105-full.nupkg
  RELEASES
```

## Update-Server einrichten (einmalig auf bico.elektroehinger.de)

### 1. Verzeichnisstruktur anlegen
```bash
mkdir -p /var/www/html/ee-messenger-updates/win32/x64
```

### 2. Nginx-Konfiguration (Ausschnitt)
```nginx
location /ee-messenger-updates/ {
    root /var/www/html;
    autoindex on;
}
```

### 3. Icon hochladen
```bash
cp build/icons/icon.ico /var/www/html/ee-messenger-updates/icon.ico
```

## Neue Version veroeffentlichen (nach jedem Build)

```bash
# Update-Dateien auf den Server hochladen
scp dist/RELEASES                           user@bico.elektroehinger.de:/var/www/html/ee-messenger-updates/win32/x64/
scp dist/*-full.nupkg                       user@bico.elektroehinger.de:/var/www/html/ee-messenger-updates/win32/x64/
```

Der neue Installer `EE-MessengerSetup.exe` wird an Nutzer weitergegeben.
Bereits installierte Versionen aktualisieren sich automatisch (Pruefung stuendlich).

## Update-Ablauf fuer Nutzer

1. App prueft stuendlich `https://bico.elektroehinger.de/ee-messenger-updates/win32/x64/RELEASES`
2. Wenn neue Version vorhanden: Download im Hintergrund
3. Nach Download: Nutzer wird gefragt ob er neu starten moechte
4. Nach Neustart: neue Version aktiv

## Angepasste Einstellungen

| Einstellung       | Wert                                                          |
|-------------------|---------------------------------------------------------------|
| Standard-Server   | bico.elektroehinger.de                                        |
| App-Name          | EE-Messenger                                                  |
| Theme             | EE Gelb (#F5A623)                                             |
| Nachrichtenlayout | Message Bubbles                                               |
| Update-Server     | https://bico.elektroehinger.de/ee-messenger-updates/          |

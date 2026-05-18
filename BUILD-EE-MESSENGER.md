# EE-Messenger – Windows Build-Anleitung

## Voraussetzungen

- Node.js 18+ (https://nodejs.org)
- Yarn: `npm install -g yarn`
- Git
- Windows oder Linux mit Wine (für Cross-Kompilierung)

## Build-Schritte

### 1. Abhängigkeiten installieren
```bash
yarn install
```

### 2. Element Web-Paket herunterladen (webapp.asar)
```bash
yarn run fetch
```

### 3. TypeScript kompilieren & Ressourcen kopieren
```bash
yarn run build:ts
yarn run build:res
```

### 4. Windows .exe erstellen (auf Windows)
```bash
yarn run build:64
```

Die fertige `.exe` liegt danach im `dist/` Ordner.

## Angepasste Einstellungen

| Einstellung        | Wert                          |
|--------------------|-------------------------------|
| Standard-Server    | bico.elektroehinger.de        |
| App-Name           | EE-Messenger                  |
| Theme              | EE Gelb (gelb statt grün)     |
| Nachrichtenlayout  | Message Bubbles               |

## Hinweis zu Updates

Diese App enthält keine eigene Update-URL, da Anpassungen sonst durch
einen Element-Update überschrieben werden würden. Um auf eine neue Version
zu aktualisieren, muss die App neu gebaut und neu verteilt werden.

# Discord Moderation Bot

Ein moderner Discord-Bot auf Basis von [discord.js](https://discord.js.org/), mit Slash Commands, eingebettetem Logging, Moderationsfunktionen und übersichtlicher Struktur. Alle Nachrichten werden im Embed-Stil gesendet (kein Reply).

## Features

- **Slash Commands:** Alle Befehle sind als Slash-Commands verfügbar.
- **Embed Style:** Jede Nachricht wird als Embed im Chat gepostet.
- **Kein Reply:** Der Bot antwortet direkt im Channel, nicht als Reply.
- **Zentrales Logging:** Alle Aktionen und Nachrichten werden in einem festgelegten Channel protokolliert.
- **Moderationsfunktionen:**
  - `/delete [Anzahl]` – Löscht Nachrichten im Channel.
  - `/ban [User]` – Bannt einen Nutzer.
  - `/kick [User]` – Kickt einen Nutzer.
  - `/mute [User]` – Stummt einen Nutzer (Mute-Rolle erforderlich).
  - `/unmute [User]` – Entstummt einen Nutzer.
- **Ping Command:** Zum Testen der Verbindung.

## Struktur

```
src/
├── commands/
│   ├── ban.js
│   ├── delete.js
│   ├── kick.js
│   ├── mute.js
│   ├── ping.js
│   └── unmute.js
├── events/
│   ├── interactionCreate.js
│   └── messageCreate.js
├── utils/
│   └── logger.js
└── index.js
.env
package.json
README.md
```

## Installation

1. **Bot erstellen:**  
   Gehe auf [Discord Developer Portal](https://discord.com/developers/applications), erstelle eine neue Applikation, füge einen Bot hinzu und kopiere den Token.

2. **Bot einladen:**  
   Generiere einen Invite-Link mit den benötigten Berechtigungen (`applications.commands`, `Manage Messages`, `Ban Members`, `Kick Members`, `Manage Roles`).

3. **Repository klonen:**
   ```
   git clone <repo-url>
   cd discordjs-moderation-bot
   ```

4. **Abhängigkeiten installieren:**
   ```
   npm install
   ```

5. **Konfiguration (.env):**
   ```
   TOKEN=DEIN_BOT_TOKEN
   LOG_CHANNEL_ID=DEINE_LOG_CHANNEL_ID
   ```

6. **Bot starten:**
   ```
   npm start
   ```

7. **Slash Commands registrieren:**  
   Beim ersten Start werden die Slash Commands automatisch erkannt und im Discord-Client bereitgestellt.

## Hinweise

- Die Moderationsbefehle erfordern entsprechende Rechte auf dem Server.
- Die Mute-Funktion setzt voraus, dass eine Rolle namens `Mute` existiert, die das Schreiben in Channels verhindert.
- Der Logging-Channel muss im .env hinterlegt sein. Der Bot sendet alle Logs dort als Embed.

## Erweiterung

- Neue Commands können einfach in `src/commands/` als Modul hinzugefügt werden.
- Event-Handling findet in `src/events/` statt.
- Utility-Funktionen können in `src/utils/` ausgelagert werden.

---

**Viel Spaß beim Moderieren!**
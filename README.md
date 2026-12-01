# ChronoPlay Website & Remote Cross-Promo Feed (`chronoplay-games.github.io`)

Dieser Ordner enthält deine komplette, fix-und-fertige GitHub-Pages-Website:
- `index.html` – Offizielle ChronoPlay Studio-Landingpage mit allen 5 Wear-OS-Apps & Play-Store-Links
- `privacy.html` – Zweisprachige Datenschutzerklärung (EN/DE) für **alle 5 Apps** (URL für Google Play Console: `https://chronoplay-games.github.io/privacy.html`)
- `catalog.json` – Live-Katalogdatei für den „Mehr Spiele / 4-in-1 Paket“-Screen in allen 4 Einzelspielen (`https://chronoplay-games.github.io/catalog.json`)
- `assets/icon-*.png` – Alle 5 abgestimmten 512×512 App-Icons
- `.nojekyll` – Aktiviert sofortige statische Auslieferung auf GitHub Pages

## In 60 Sekunden live schalten (ohne Git-Kenntnisse!)
1. Melde dich bei GitHub als **`chronoplay-games`** an.
2. Erstelle ein neues **Public Repository** mit dem exakten Namen: **`chronoplay-games.github.io`**.
3. Klicke auf **„Add file → Upload files“** und ziehe den gesamten Inhalt dieses Ordners (`index.html`, `privacy.html`, `catalog.json`, `.nojekyll` und den Ordner `assets/`) hinein → **Commit changes**.
4. Gehe zu **Settings → Pages → Build and deployment → Branch: `main` / `/ (root)` → Save**.
5. Nach ca. 1–2 Minuten sind alle URLs weltweit per HTTPS erreichbar:
   - Website: `https://chronoplay-games.github.io/`
   - Datenschutz (für alle 5 Play-Console-Einträge): `https://chronoplay-games.github.io/privacy.html`
   - Cross-Promo-JSON (automatisch in allen Apps verknüpft): `https://chronoplay-games.github.io/catalog.json`

## Tipp: Spiele einzeln live schalten ohne App-Update
Falls du z. B. erst **ArcSlice** veröffentlichst und die anderen 3 Spiele ein paar Tage später folgen:
Bearbeite einfach direkt auf GitHub die Datei `catalog.json` und setze bei den noch nicht veröffentlichten Apps `"live": false`. Sobald ein Spiel im Play Store freigegeben ist, ändere es auf `"live": true` — alle bereits installierten Apps aktualisieren sich beim nächsten Öffnen automatisch!

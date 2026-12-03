# ChronoPlay Website & Remote Cross-Promo Feed (`chronoplay-games.github.io`)

Dieser Ordner enthält deine komplette, fix-und-fertige GitHub-Pages-Website für **alle 6 ChronoPlay Wear-OS-Apps** (5 Einzelspiele + 5-in-1 Bundle):
- `index.html` – Offizielle ChronoPlay Studio-Landingpage mit allen 6 Wear-OS-Apps, Play-Store-Links & Support-Kontakt (`chronoplay.support@gmail.com`)
- `privacy.html` – Zweisprachige Datenschutzerklärung (EN/DE) für **alle 6 Apps** inkl. Pflichtangaben & Entwickler-E-Mail (URL für Google Play Console: `https://chronoplay-games.github.io/privacy.html`)
- `catalog.json` – Live-Katalogdatei für den „Mehr Spiele / 5-in-1 Paket“-Screen in allen 5 Einzelspielen (`https://chronoplay-games.github.io/catalog.json`)
- `assets/icon-*.png` – Alle 6 abgestimmten 512×512 App-Icons (`arcslice`, `gemring`, `orbitbreak`, `timeroll`, `pinpulse`, `arcade`)
- `.nojekyll` – Aktiviert sofortige statische Auslieferung auf GitHub Pages

## In 60 Sekunden live schalten (oder aktualisieren!)
1. Melde dich bei GitHub als **`chronoplay-games`** an.
2. Öffne (oder erstelle) das **Public Repository** mit dem exakten Namen: **`chronoplay-games.github.io`**.
3. Klicke auf **„Add file → Upload files“** und ziehe den gesamten Inhalt dieses Ordners (`index.html`, `privacy.html`, `catalog.json`, `.nojekyll` und den Ordner `assets/`) hinein → **Commit changes**.
4. Falls noch nicht aktiv: **Settings → Pages → Build and deployment → Branch: `main` / `/ (root)` → Save**.
5. Nach ca. 1–2 Minuten sind alle URLs weltweit per HTTPS erreichbar:
   - Website: `https://chronoplay-games.github.io/`
   - Datenschutz (für alle 6 Play-Console-Einträge): `https://chronoplay-games.github.io/privacy.html`
   - Cross-Promo-JSON (automatisch in allen 5 Einzel-Apps verknüpft): `https://chronoplay-games.github.io/catalog.json`
   - Support-E-Mail: `chronoplay.support@gmail.com`

## Tipp: Spiele einzeln live schalten ohne App-Update
Falls du z. B. erst **ArcSlice** und **PinPulse** veröffentlichst und die anderen Apps ein paar Tage später folgen:
Bearbeite einfach direkt auf GitHub die Datei `catalog.json` und setze bei den noch nicht veröffentlichten Apps `"live": false`. Sobald ein Spiel im Play Store freigegeben ist, ändere es auf `"live": true` — alle bereits installierten Apps aktualisieren sich beim nächsten Öffnen automatisch!

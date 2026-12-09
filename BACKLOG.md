# Backlog

Offene Punkte dieses Projekts.

## Docker-Regeln für den Laptop in AGENTS.md aufnehmen (Vorgabe Nico, 09.12.2026)

- [ ] **[P2] Docker-Verhalten auf dem Laptop festschreiben.** Der Laptop hat 16 GB RAM. Docker Desktop ist auf 6 GB
      und 4 Kerne begrenzt und lagert trotzdem stark aus: Die VM behält ihren Speicher, solange auch nur ein Container
      läuft. Der Agent dieses Projekts arbeitet die folgenden Regeln in die `AGENTS.md` ein (gibt es keine, in die
      `CLAUDE.md`), passt sie an dieses Projekt an (welche Compose-Dateien, welche Befehle), setzt um, was im Projekt
      selbst zu ändern ist, und hakt diesen Punkt dann ab.
      1. **Schwere Läufe nur über die Sperre:** Build, Tests, `docker compose up/build`, `docker build` immer als
         `schwerlast run <projekt> -- <befehl …>` (gilt laptopweit seit 09.12.2026; Status: `schwerlast status`).
         Lange Läufe im Hintergrund mit `SCHWERLAST_WARTEN=3600`. Leichtes (git, Lesen, ssh) braucht keine Sperre.
      2. **Stacks nach Gebrauch beenden:** `docker compose down` (Bind-Mounts und Volumes bleiben erhalten). Nichts
         dauerhaft „für später“ laufen lassen, damit Docker Desktop in den Ruhemodus (Resource Saver) gehen und den
         Speicher der VM an macOS zurückgeben kann.
      3. **Kein `restart: always` in lokalen Entwicklungs-Stacks:** stattdessen `unless-stopped` oder gar keine
         Neustart-Regel. Sonst startet jeder Start von Docker Desktop den Stack ungefragt wieder. Prod-Overlays und
         Box-Deployments dürfen `always` behalten.
      4. **Keine Einzeldateien einbinden, die erst zur Laufzeit entstehen** (Zertifikate, generierte Konfiguration):
         Fehlt die Datei beim Start, legt Docker an ihrer Stelle einen leeren Ordner an, und der Dienst scheitert
         dauerhaft. Den Ordner einbinden (Beispiel und Vorfall: `ITZ18069/loki` → `backlog.md` → M-3).
      5. **Nach Umzug oder Umbenennung des Repo-Ordners die alten Container entfernen.** Compose-Container hängen am
         alten Pfad. Startet Docker sie neu, bindet es dort leer angelegte Ordner ein, und die Dienste laufen mit
         leeren Daten (so geschehen am 09.12.2026 mit LOKI/LIAM nach dem Umzug ins Zielbild `<projekt>/<projekt>`).
      6. **Ab und zu aufräumen:** `docker image prune` und `docker builder prune` (der Build-Cache wächst auf
         zweistellige GB). Testläufe so auslegen, dass sie in 6 GB passen.

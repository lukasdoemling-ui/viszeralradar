# Viszeral Radar – automatischer Feed

Gleicher Aufbau wie O&U Radar, Fach Allgemein- und Viszeralchirurgie. Jeden Tag läuft hier automatisch ein Ablauf (`.github/workflows/update.yml`):

1. **PubMed:** Für alle viszeralchirurgischen Teilbereiche werden neue RCTs, Meta-Analysen und Leitlinien gesucht.
2. **AWMF-Register:** Leitlinien der Deutschen Gesellschaft für Allgemein- und Viszeralchirurgie (Register 088) werden täglich direkt gelesen.
3. **Zusammenfassung:** Studien werden von Claude strikt anhand des Abstracts auf Deutsch zusammengefasst und Satz für Satz gegengeprüft.
4. **Ergebnis:** `feed.json`, öffentlich unter `https://lukasdoemling-ui.github.io/viszeralradar/feed.json`. Die App lädt diese Datei.

**API-Schlüssel:** Settings → Secrets and variables → Actions → Secret `ANTHROPIC_API_KEY`.
**Manuell starten:** Reiter Actions → „Feed aktualisieren“ → Run workflow.
**Eintrag sperren:** `id` in `blocked.json` unter `ids` eintragen und aus `feed.json` löschen.

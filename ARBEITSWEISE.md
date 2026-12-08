# Arbeitsweise – APEX Trading Bot

Die allgemeinen Regeln zur Zusammenarbeit stehen nur noch an einer Stelle: in der globalen `~/.claude/CLAUDE.md` und im Skill `arbeitsweise-christian`. Diese Datei enthält nur, was in diesem Projekt zusätzlich gilt.

Falls die globalen Regeln nicht geladen sind (zum Beispiel in einem Cloud-Lauf), gilt als Kurzfassung:

- Deutsch, kurz, Ergebnis zuerst, Fachbegriffe erklären.
- Erst selbst nachschauen. Kurze Rückfragen sind erlaubt, wenn sie schneller oder sicherer sind als Raten.
- In autonomen Läufen nicht blockieren: mit der wahrscheinlichsten Annahme arbeiten und sie im Ergebnis nennen.
- Zerstörende oder nach außen wirkende Aktionen vorher bestätigen lassen.
- Projektdoku (FORTSCHRITT.md, TODO.md, ERKENNTNISSE.md) ohne Aufforderung pflegen.

## Besonderheiten dieses Projekts

- **Trading-Bot:** Änderungen können echtes Geld kosten. Immer doppelt prüfen.
- **Live-System:** Der Bot läuft über Cron-Jobs. Änderungen an Skripten betreffen laufende Trades.
- **Risk Management:** Nie die Risiko-Parameter lockern ohne ausdrückliche Freigabe.
- **Strategie-Änderungen:** Nur nach Rücksprache mit Christian.

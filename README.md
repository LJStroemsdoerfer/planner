# Ziele 2027

Persönlicher Planer für Jahresziele: Ziele anlegen, in Wochen-Meilensteine, Challenges und Aufgaben zerlegen, Fortschritt eintragen und wöchentliche Reviews schreiben. Claude schlägt Wochen-Schritte und Fahrpläne vor und gibt Feedback zu Reviews.

- `index.html` ist die komplette App (eine Datei, kein Build).
- Läuft als privates Claude-Artefakt: https://claude.ai/artifact/VLAVGvE62qKWWUNWnt5Ua9
- Persistenz: Artefakt-Datenbank (`db`) mit den Collections `goals`, `items`, `logs`, `reviews`; nur der Owner darf lesen und schreiben. Ohne Datenbank fällt die Seite auf `localStorage` zurück.
- Claude-Funktionen nutzen die `sample`-Capability.

## Datenmodell

| Collection | Felder |
|---|---|
| goals | title, why, area, due, metric, color, progress (0–100), created |
| items | title, goalId, kind (task, milestone, challenge), week (YYYY-Www), done, doneAt, src (me, claude), why, created |
| logs | goalId, date, progress, note, created |
| reviews (id = Woche) | week, wins, block, learn, next, mood (1–5), claude, updated |

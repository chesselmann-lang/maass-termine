# maass-termine

Öffentliche Veranstaltungstermine im Umkreis von 10 km um die Gaststätte Maaß (Am Neutor 1, 46535 Dinslaken).

Die Datei `region-feed.json` wird alle zwei Tage automatisch durch eine Terminrecherche aktualisiert.
Die Website [maass-dinslaken.de](https://www.maass-dinslaken.de/veranstaltungen-dinslaken) liest sie stündlich ein.

- Nur öffentliche Veranstaltungen, nur Fakten (Titel, Datum, Uhrzeit, Ort, Veranstalter, Link).
- Keine Texte oder Bilder der Veranstalter; Details stehen jeweils auf der verlinkten Originalseite.
- Fehler oder Änderungswünsche: info@maass-dinslaken.de

## Format

```json
{"events":[{"id":"quelle:titel-2026-12-05","title":"…","start":"YYYY-MM-DD HH:MM","end":"YYYY-MM-DD HH:MM","time_known":true,
  "venue":"…","street":"…","zip":"…","city":"…","lat":51.0,"lng":6.0,"organizer":"…",
  "category":"Musik|Märkte & Feste|Familie|Kultur|Sport|Sonstiges","url":"https://…","price":"…",
  "status":"scheduled|cancelled|postponed|soldout","source_name":"…"}]}
```

Die `id` bleibt für denselben Termin immer gleich, dann wird er aktualisiert statt doppelt angelegt.

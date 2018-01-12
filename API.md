### /api/tops

Anfrage der Tagesordnungspunkte

**Return:** Kategorie, Name, TOP Bezeichner, Title

**Beispiel:**
   ```{
  "data": [
    {
      "session": {
        "date": "Tue, 22 Oct 2013 00:00:00 GMT",
        "sitzung": 1,
        "wahlperiode": 18
      },
      "tops": [
        {
          "categories": [],
          "name": "Sitzungser\u00f6ffnung",
          "session_identifier": "TOP ZP",
          "title": "TOP ZP  Sitzungser\u00f6ffnung"
        },
        {
          "categories": [],
          "name": "Sitzungser\u00f6ffnung durch den Alterspr\u00e4sidenten",
          "session_identifier": "TOP 1",
          "title": "TOP 1 Sitzungser\u00f6ffnung durch den Alterspr\u00e4sidenten"
        },
        {
          "categories": [
            "Staat und Verwaltung"
          ],
          "name": "Wahl des Bundestagspr\u00e4sidenten",
          "session_identifier": "TOP 2",
          "title": "TOP 2 Wahl des Bundestagspr\u00e4sidenten"
        }
      ]
   }
 ]
```

### /api/speakers

Anfrage alle MdBs die in den Protokollen auftauchen

**Return:** Alter, Beruf, Bild (URL von [bundestag.de](http://bundestag.de/abgeordnete)), Name, Fraktion
**Beispiel:**
```
{
  "data": [
    {
      "age": 58,
      "education": "Diplom-Soziologe",
      "picture": "https://www.bundestag.de/blueprint/servlet/image/241440/Hochformat__2x3/177/265/ee8a7dc2b26a3d8a47e48999a8402f03/VW/post_achim_gross.jpg",
      "speaker_cleaned": "Achim Post",
      "speaker_fp": "achim-post",
      "speaker_name": "Achim Post (Minden) (SPD)",
      "speaker_party": "spd"
    },
    {
      "age": 32,
      "education": "Studium der Politikwissenschaft, des \u00d6ffentlichen Rechts und der Philosophie (M.A.)",
      "picture": "https://www.bundestag.de/blueprint/servlet/image/240812/Hochformat__2x3/177/265/6a2506c3f22c50ecd983b78c3a9d64a9/In/brugger_agnieszka_gross.jpg",
      "speaker_cleaned": "Agnieszka Brugger",
      "speaker_fp": "agnieszka-brugger",
      "speaker_name": "Agnieszka Brugger (B\u00dcNDNIS 90/DIE GR\u00dcNEN)",
      "speaker_party": "gruene"
    },
    ...
```

### /api/session/<int:session_id>

Alle Redebeiträge einer Sitzung



### /api/categories

Alle Kategorien die mindestens in einem Tagesordnungspunkt vergeben sind

### /api/tops/category_sum

### /api/tops/category_count

### /api/utterances/by_gender_category

### /api/utterances/by_birth_category

### /api/utterances/by_profession_category

### /api/utterances/by_election_list_category

### /api/mdb

### /api/mdb/speech_by_category

### /api/mdb/speech_sum

### /api/mdb/aggregated

### /api/mdb/aggregated/age
# SurveyPanel
En webbaserad panel för att hantera och analysera enkätsvar. Lägg till respondenter och frågor, fyll i betyg på en skala från 1 till 10 och följ sammanställningar som uppdateras när data ändras.  All data sparas lokalt i webbläsarens IndexedDB. Du kan även exportera och importera data som JSON.

![GUI av enkätsystem](survey1.png)
![GUI av enkätsystem](survey2.png)

## Funktioner

- Visa respondenter i rader och frågor i kolumner.
- Lägg till, redigera och ta bort respondenter och frågor.
- Ange svar som heltal mellan 1 och 10 eller lämna dem obesvarade.
- Ångra den senaste raderingen av en respondent eller fråga.
- Sök bland respondenter efter namn.
- Filtrera respondenter efter svar:
  - minst ett lågt svar (1–4)
  - minst ett mellansvar (5–7)
  - minst ett högt svar (8–10)
  - minst en obesvarad fråga
- Se nyckeltal för de respondenter som visas efter sökning och filtrering:
  - antal respondenter
  - antal frågor
  - genomsnittligt betyg
  - svarsfrekvens
- Visa genomsnitt per fråga och fördelningen av ifyllda betyg.
- Importera och exportera enkätsvar som JSON.
- Anpassat för mindre skärmar och tangentbordsnavigering.

## Kom igång

Projektet består av en fristående HTML-fil. Ingen byggprocess, server eller externa paket behövs.

1. Spara koden som `index.html`.
2. Öppna filen i en modern webbläsare.
3. Redigera exempeldata direkt i tabellen eller importera en egen JSON-fil.

För att publicera projektet kan du lägga upp `index.html` i ett GitHub-repository och aktivera GitHub Pages i repositoryts inställningar.

## Användning

- Välj **Lägg till person** för att skapa en respondent. Namnet och svaren kan redigeras direkt i tabellen.
- Välj **Lägg till fråga** för att skapa en fråga. Frågetexten redigeras i tabellhuvudet.
- Fyll i svar som heltal mellan 1 och 10. Lämna fältet tomt om svaret saknas.
- Använd sökfältet och filtret för att begränsa vilka respondenter som visas. Nyckeltal och diagram baseras på den synliga gruppen.
- Raderingar kräver bekräftelse. Den senaste raderingen kan återställas med **Ångra radering**.
- Välj **Exportera JSON** för att hämta en säkerhetskopia. Välj **Importera JSON** för att läsa in en fil.

## JSON-format

Exporterade filer innehåller undersökningens titel, frågor och respondenter. Varje respondents svar kopplas till ett fråge-ID.

```json
{
  "schemaVersion": 1,
  "title": "Kundundersökning",
  "scale": {
    "min": 1,
    "max": 10
  },
  "questions": [
    {
      "id": "q1",
      "text": "Hur nöjd är du med tjänsten?"
    },
    {
      "id": "q2",
      "text": "Hur enkelt var det att komma igång?"
    }
  ],
  "respondents": [
    {
      "id": "p1",
      "name": "Alex",
      "answers": {
        "q1": 9,
        "q2": 7
      }
    },
    {
      "id": "p2",
      "name": "Sam",
      "answers": {
        "q1": 8,
        "q2": ""
      }
    }
  ]
}
```

Obesvarade fält kan anges som `""` eller `null`. Ifyllda svar måste vara heltal från 1 till 10. Fråge- och respondent-ID:n måste vara unika.

Äldre filer med en `responses`-lista stöds också:

```json
{
  "title": "Kundundersökning",
  "responses": [
    {
      "question": "Hur nöjd är du med tjänsten?",
      "respondent": "Alex",
      "value": 9
    },
    {
      "question": "Hur nöjd är du med tjänsten?",
      "respondent": "Sam",
      "value": 8
    }
  ]
}
```

För det äldre formatet grupperas rader med samma frågetext och respondentnamn. Om `respondent` saknas skapas ett respondentnamn automatiskt. En äldre JSON-fil som består av en array av svarsrader stöds också.

## Begränsningar

- Max 500 frågor.
- Max 10 000 respondenter.
- Maximal importfilstorlek är 5 MB.
- Frågetexter begränsas till 500 tecken och respondentnamn till 200 tecken.
- Svar måste vara heltal från 1 till 10.

## Lagring och säkerhetskopiering

Ändringar sparas automatiskt i IndexedDB i den aktuella webbläsaren. Datan är lokal för den webbläsaren och delas inte automatiskt mellan enheter eller webbläsare. Om du rensar webbläsarens webbplatsdata kan den lokala datan försvinna.

Exportera JSON regelbundet om du vill spara en separat kopia eller flytta data till en annan webbläsare. Om IndexedDB inte stöds eller inte går att öppna visas ett meddelande; i det läget sparas ändringar inte automatiskt.

## Teknik

- HTML
- CSS
- JavaScript
- IndexedDB för lokal lagring

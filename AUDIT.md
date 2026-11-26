# AUDIT.md – Granskning av projektet

Projekt: oop-advanced-fullstack-starter (.NET 10 API + React)

Poäng:

- **0** = saknas
- **1** = finns lite
- **2** = bra

## Steg 1: Starta projektet

Här fastnade jag:

1. Jag öppnade projektet i Visual Studio. Där såg jag bara backend.
   Frontend syntes inte. README säger inte vilket program man ska använda.
2. Jag öppnade projektet i VS Code i stället. Där såg jag alla delar.
3. Jag behövde två terminaler: en för backend och en för frontend.
   README säger inte det.

## Steg 2: Checklistan

### Hur koden är byggd

| #   | Punkt                               | Poäng | Kommentar                                                       |
| --- | ----------------------------------- | ----- | --------------------------------------------------------------- |
| 1   | Tunna controllers, logik i services | 2     | Controllern gör lite. Den skickar jobbet till `TodoService`.    |
| 2   | DTOs används                        | 2     | `CreateTodoRequest` och `TodoResponse`. `Todo` skickas inte ut. |
| 3   | Frontend är lätt att hitta i        | 2     | Tydliga mappar: `features/todos/api` och `components`.          |

### Hur koden mår

| #   | Punkt                                 | Poäng | Kommentar                                                                                        |
| --- | ------------------------------------- | ----- | ------------------------------------------------------------------------------------------------ |
| 4   | Tester, ett kommando                  | 1     | Backend har 7 tester. Frontend har bara 2. Man behöver två kommandon: `dotnet test`, `npm test`. |
| 5   | Servern kontrollerar datan            | 2     | Servern säger nej till tom titel och till titel över 200 tecken.                                 |
| 6   | Användaren får bra meddelande vid fel | 1     | Tomt fält ger inget meddelande. Om servern är av när man lägger till, visas inget fel.           |
| 7   | Appen visar "laddar" och "tom lista"  | 2     | Appen visar "Laddar..." och "Inga uppgifter än".                                                 |

### Hur repot fungerar för ett team

| #   | Punkt                              | Poäng | Kommentar                                                                  |
| --- | ---------------------------------- | ----- | -------------------------------------------------------------------------- |
| 8   | README räcker för att starta       | 1     | README säger inte vilket program man ska använda, eller två terminaler.    |
| 9   | bin, obj, node_modules utanför git | 2     | De står i `.gitignore`.                                                    |
| 10  | Inga lösenord eller nycklar        | 2     | Jag hittade inga lösenord i koden eller i historiken.                      |
| 11  | Commit-historiken berättar         | 1     | Det finns bara 1 commit. Man ser inte hur projektet växte.                 |
| 12  | Samma formatering överallt         | 2     | `dotnet format --verify-no-changes` och `npx prettier --check .` är gröna. |

**Totalt: 20 av 24**

## Fynd när jag testade appen

1. Man kan inte klicka på rutan för att markera en uppgift som klar.
   Backend har funktionen (`PUT /api/todos/{id}/done`), men frontend använder den inte.
2. Tomt fält: inget händer och inget meddelande visas.
3. Om servern är av och man lägger till en uppgift, visas inget fel.
4. Man kan inte ta bort en uppgift.

## Mina 5 viktigaste förbättringar

1. Gör så att man kan klicka och markera en uppgift som klar.
2. Visa ett meddelande när något går fel, eller när fältet är tomt.
3. Låt GitHub köra testerna automatiskt (CI).
4. Skriv en bättre README: vilket program, två terminaler, hjälp vid fel.
5. Skriv fler tester för frontend (till exempel för `TodosPage`).

## AI som hjälp

Jag använde AI (ChatGPT och Claude) som hjälp.

- ChatGPT hjälpte mig att starta backend och frontend.
- Claude läste koden och körde testerna och kontrollerna.
  Claude gav förslag på poäng. Jag läste varje punkt och bestämde själv.

Förslag jag höll med om:

- Rutan för "klar" är bara en bild (emoji), inte en knapp.
  Jag testade själv i appen. Inget hände när jag klickade.
- Tomt fält ger inget meddelande. Jag testade själv, och det stämmer.
- Frontend har för få tester. Först såg jag inga frontend-tester alls.
  AI visade mig filen `TodoList.test.tsx`. Den testar bara listan.

Förslag jag inte höll med om, och varför:

- AI föreslog att felmeddelanden från servern ska vara på svenska (nu är de på engelska).
  Jag valde bort det. Det är viktigare att användaren får ett meddelande alls.
- AI föreslog att databasen ska använda migrations i stället för `EnsureCreated()`.
  Jag valde bort det nu. Appen fungerar, och det är inte ett problem för en liten starter.




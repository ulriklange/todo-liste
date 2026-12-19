# Todo-lister (GitHub Pages + Firebase)

Projekt: todo-liste-a9a4b. Appen bruger kun sin egen sti `families/<kode>/lists` i Firestore.

1. Firebase console -> Build -> Firestore Database -> Create database (produktionstilstand, region fx eur3).
2. Firestore -> Rules: indsæt indholdet af `firestore.rules` og tryk Publish.
3. Projektindstillinger -> Dine apps -> tilføj Web-app -> kopiér config ind i `firebase-config.js`.
4. Læg `index.html` og `firebase-config.js` i dit GitHub-repo (rod eller `docs/`).
5. Settings -> Pages: vælg gren og mappe. Åbn adressen, tryk "Kom i gang", og brug "Del" til at sende linket til familien.

Valgfrit: begræns API-nøglen til din GitHub Pages-adresse under API-nøgler i Google Cloud Console.

# KM SK Örnen 2026/2027

`index.html` visar turneringens poängkurva och ställning i mörkt läge.

Sidan läser automatiskt flikarna `Round 1`–`Round 7` från Google Sheets-kalkylarket. För att sidan ska kunna läsa det utan inloggning måste kalkylarket vara delat med **Alla som har länken – Visningsbehörighet**. Resultaten hämtas direkt i webbläsaren och uppdateras varje minut; inga kalkylbladsdata skickas till någon annan server.

GitHub Actions publicerar endast `index.html` till GitHub Pages när kod skickas till `main`. I repots **Settings → Pages**, välj **GitHub Actions** som publiceringskälla. Källkoden kan ligga i ett privat repo medan den publicerade sidan är offentlig, så alla som har sidans URL kan se resultaten. Ändringar publiceras automatiskt efter varje push till `main`.

Grafen är ett bump chart med en startposition och en punkt för varje rond spelaren har ett registrerat resultat i. Ronder utan spelat parti hoppas över, och linjen slutar vid spelarens senaste spelade rond. Varje punkt visar spelarens placering och namn i en liten, färgkodad pill. Avståndet mellan poänggrupper ökar med poängskillnaden. Startpositionerna följer rating/seed. Ledaren markeras med en tjockare linje och kraftigare pillkontur. Mellan pillarna går linjerna rakt ut och in med en S-formad kurva däremellan.

Resultat enligt turneringsarket: `W` ger vit 1 poäng, `L` ger svart 1 poäng, `D` ger båda ½ poäng och `BYE` ger frirondsspelaren 1 poäng. Ospelade partier räknas inte.

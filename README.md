# Skrivkoden – hör ordet och välj rätt stavning

Kotten säger ett ord och du väljer rätt av tre stavningar. Efter varje svar får du regeln: dubbelteckning, sj-ljudet, j-ljudet, ändelser och stumma bokstäver. 15 uppgifter i tre nivåer, upplästa och skrivna.

![Skrivkoden – hör ordet och välj rätt stavning](public/kort.png)

**Spela:** https://skrivkoden.skolappar.org · **På Skolappar:** [skolappar.org/app/skrivkoden](https://www.skolappar.org/app/skrivkoden) · öppen källkod (MIT)

## Om appen

Skrivkoden tränar stavningens regler i svenska åk 7–9 (SV.7-9.1.6). Varje uppgift börjar med att Kotten säger ett ord. Tre stavningar av samma ord står på skärmen och eleven trycker på den som är rätt. Rätt svar ger en stjärna och regeln skriven och uppläst – även när svaret är rätt, eftersom regeln är det som ska fastna. Ett fel kostar ingen stjärna: eleven får höra ordet igen, och efter två försök pulserar rätt stavning med en ledtråd.

Nivå 1 tar dubbelteckning efter kort vokal (glass, katt, boll, full, nummer). Nivå 2 tar sj-ljudet och j-ljudet, där samma ljud stavas sj, skj, stj, lj eller hj (sjuk, skjorta, stjärna, ljus, hjälp). Nivå 3 tar ändelser och stumma bokstäver (frihet, vänlig, station, hjärta, leende). 15 uppgifter, 15 stjärnor, cirka fem minuter.

Allt ritas och skrivs i appen, inga foton och inga figurer från andra. Rösterna är inlästa på svenska och varje mening som sägs står också skriven, så appen fungerar med ljudet avstängt. Inga konton, ingen reklam, inga länkar ut och inga uppgifter om barn. Källor: Svenska Akademiens ordlista (svenska.se) för stavning och Svenska Akademiens grammatik för ändelserna -ande/-ende.

## Läroplanen

Skrivkoden följer Lgr22 och tränar det här centrala innehållet:

- **Svenska, åk 7–9 – Läsa och skriva:** Språkliga strukturer och normer. Stavning, meningsbyggnad, styckeindelning och olika typer av textbindning. Ordklasser och satsdelar. (SV.7-9.1.6)

## Om Skolappar

Skrivkoden är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Skrivkoden körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Kör lokalt

Vanlig HTML, CSS och JavaScript utan byggsteg. Servera mappen med valfri webbserver:

```bash
cd public && python3 -m http.server 8080
```

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).

# Statistiklabbet

Flytta klossar tills staplarna är lika höga och se vad medelvärdet är. Sortera korten och hitta medianen. Peka på stapeln som visar typvärdet. Tre nivåer, fem uppgifter i varje.

![Statistiklabbet](public/kort.png)

**Spela:** https://statistiklabbet.skolappar.org · **På Skolappar:** [skolappar.org/app/statistiklabbet](https://www.skolappar.org/app/statistiklabbet) · öppen källkod (MIT)

## Om appen

Statistiklabbet tränar de tre lägesmåtten med händerna i stället för med en formel.

Nivå 1 – medelvärde: staplar av klossar. Tryck på en stapel och sedan på en annan, och en kloss flyttar dit. Summan ändras aldrig, och när alla staplar är lika höga är höjden medelvärdet. Barnet ser att medelvärdet är en utjämning, inte ett tal man slår upp.

Nivå 2 – median: en rad kort ligger i oordning. Två tryck byter plats på två kort. När raden är sorterad är mittenkortet medianen – och appen visar varför mitten är mitten.

Nivå 3 – typvärde: staplarna visar hur många gånger varje tal förekommer. Barnet pekar på stapeln för det vanligaste talet, med närliggande tal som lockar.

Femton uppgifter på ungefär fem minuter, en stjärna per löst uppgift, en nivåskärm mellan nivåerna och en slutskärm. Fel svar kostar ingen stjärna: appen säger vad som blev fel och barnet försöker igen, och efter två fel pulserar rätt svar.

Allt ritas i kod, inga bilder eller filer utifrån. Rösten är inläst på svenska (mp3) och varje mening finns också som text, så appen fungerar med ljudet avstängt. Ingen inloggning, ingen reklam, inga länkar ut.

Lgr22, matematik åk 4–6: "Lägesmåtten medelvärde, typvärde och median samt hur de används i statistiska undersökningar."

## Läroplanen

Statistiklabbet följer Lgr22 och tränar det här centrala innehållet:

- **Matematik, åk 4–6 – Sannolikhet och statistik:** Lägesmåtten medelvärde, typvärde och median samt hur de används i statistiska undersökningar. (MA.4-6.4.4)

## Om Skolappar

Statistiklabbet är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Statistiklabbet körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Kör lokalt

Vanlig HTML, CSS och JavaScript utan byggsteg. Servera mappen med valfri webbserver:

```bash
cd public && python3 -m http.server 8080
```

Det finns också en `Dockerfile` för att köra appen i en container.

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).

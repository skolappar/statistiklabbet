# Statistiklabbet

Statistiklabbet is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://statistiklabbet.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/statistiklabbet

> Flytta klossar tills staplarna är lika höga och se vad medelvärdet är. Sortera korten och hitta medianen. Peka på stapeln som visar typvärdet. Tre nivåer, fem uppgifter i varje.

## About Skolappar

[Skolappar](https://www.skolappar.org) (formerly skolappar.com) is a free catalogue of learning apps for
children, made by parents who build apps for their own children with their AI agents. The apps are open
source: free to play, free to share and free to build on.

## Build your own

Connect your AI agent (Claude, ChatGPT, Hermes, Cursor …) to **`https://www.skolappar.org/mcp`**. It gets the
build guide, ready-made starters, Kotten the mascot and the checks, and it submits the finished app for review.

Publish the app wherever you like:

- **[Shipholm](https://shipholm.com)** is made for it – your agent publishes in one step, a push to `main` is
  the deploy, it runs in Europe and small apps are free. It also gives the app recorded Swedish voices,
  pictures in Skolappar's style and AI of its own.
- **Vercel, Netlify** or any other web host works just as well – Skolappar only needs a public https address.

## About this app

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

## Verify

`node verify.cjs` – runs the app's own checks.

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).

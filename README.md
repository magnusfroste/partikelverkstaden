# Partikelverkstaden

Fast, flytande eller gas? Se hur partiklarna rör sig och vad som händer när ett ämne värms eller kyls. Kemi åk 4–6.

![Partikelverkstaden](public/kort.png)

**Spela:** https://partikelverkstaden.skolappar.org · **På Skolappar:** [skolappar.org/app/partikelverkstaden](https://www.skolappar.org/app/partikelverkstaden) · öppen källkod (MIT)

## Om appen

Partikelverkstaden visar materiens uppbyggnad med tre partikelmodeller som rör sig på riktigt. I fast form sitter partiklarna på fasta platser och vibrerar, i flytande form ligger de nära varandra och glider, och i gasform far de omkring och fyller hela utrymmet. Nivå 1: ett ämne visas (is, honung, ånga) och eleven väljer rätt modell. Nivå 2: modellen visas och eleven väljer vilket ämne den hör till, med trögflytande honung och gasol under tryck som lockbeten. Nivå 3: en modell värms eller kyls och eleven väljer resultatet – smältning, kokning, kondensering eller stelning. Rätt svar ger en förklaring som både skrivs och läses upp; fel svar kostar inget och efter två försök pulserar rätt kort. 18 frågor per runda, upp till 18 stjärnor. Allt ritas i kod, inga bildfiler, ingen inloggning, ingen reklam.

## Läroplanen

Partikelverkstaden följer Lgr22 och tränar det här centrala innehållet:

- **Kemi, åk 4–6 – Kemin i naturen, i samhället och i människokroppen:** Materiens uppbyggnad visualiserad med hjälp av enkla partikelmodeller. (KE.4-6.1.1)
- **Kemi, åk 4–6 – Kemin i naturen, i samhället och i människokroppen:** Vattnets egenskaper och kretslopp. (KE.4-6.1.3)
- **Kemi, åk 4–6 – Kemin i naturen, i samhället och i människokroppen:** Luftens egenskaper och sammansättning. (KE.4-6.1.4)

## Om Skolappar

Partikelverkstaden är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Partikelverkstaden körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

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

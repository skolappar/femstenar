# Fem stenar

Fem stenar is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://femstenar.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/femstenar

> Barnet sveper upp en sten och plockar de andra från bordet medan den är i luften, och fångar sedan den fallande stenen. Övar räkning, öga–hand och tajming i leken gonggi.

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

Koreanskt gonggi (공기) för barn 4–7 år: svep upp en sten, plocka de andra från bordet medan
den är i luften och fånga den fallande stenen. Tre steg — en sten, två stenar, tre stenar i
taget — sedan fest.

Live: https://spel.shipholm.dev/femstenar/

## Filer

- `index.html` — canvas, manifest, Lgr22-märke
- `app.js` — hela spelet (layout, fysik, ritning, ljud)
- `kotten.js` — maskoten (från `verktyg/kotten/`)
- `sma-ljud.js` — tyst pet när ett tryck annars är stumt
- `ljud/` — röst från Shipholm (`roster.txt` → `rost.py`), `lines.js`, `rosten.js`
- `larare.html` — målgrupp, lärandemål, Lgr22, spelguide

## Så fungerar det

- Ett svep uppåt (var som helst på bordet) kastar en sten. Lufttiden är `1,9 + 0,85 × antal`
  sekunder, så det finns tid att plocka.
- Varje sten som plockas flyger ner i skålen och räknas högt ("Ett", "Två").
- Den kastade stenen kan alltid fångas med ett tryck (träffytan är generös och räknar med var
  stenen var nyss). När rätt antal är plockat lyser en gul ring runt den; fångas den då hamnar
  den också i skålen. Fångas den för tidigt ligger de plockade kvar i skålen, stenen läggs
  tillbaka på bordet och man kastar igen. Fångas den inte studsar den på bordet och kastet görs
  om — inget tas bort, inga poäng dras.
- Tre nivåer ger tre stjärnor, sedan fri lek. Inget förlusttillstånd finns.

## Testkrok

`window.__fs` med `state()`, `level(n)`, `toss()`, `pick(i)`, `catchFly()`, `tick(n)`,
`fest()`, `rects()`. `tick(n)` stegar simuleringen deterministiskt (0,033 s per steg), vilket
behövs eftersom `requestAnimationFrame` stryps i en bakgrundsflik.

## AI

Texten, röstens meningar och spelets uppbyggnad skrevs med AI när spelet byggdes och ligger
färdiga i appen. Inget skickas till någon AI när barnet spelar, inget barns data lämnar enheten
och barnet kan inte få ett oväntat svar.

## Källa

Gonggi/공기: fem stenar, nivåer där man plockar en, två och tre åt gången
(Wikipedia "Gonggi"; korea.lablob.com; gonggigame.org). Fysisk lek — digitaliserad med svep
och tryck; regeln att man förlorar sin tur är utbytt mot att kastet görs om.

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).

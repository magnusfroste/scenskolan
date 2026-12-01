# Scenskolan 🏫

Scenskolan är en kompis för unga skådespelare som ska lära sig sina repliker. Ladda upp
eller klistra in ett manus, välj din roll och öva med bara dina repliker, med stickorden
före dem eller med hela manuset.

**Spela:** https://scenskolan.skolappar.org · En del av [Skolappar](https://www.skolappar.org) – pedagogiska appar av föräldrar · öppen källkod (MIT)

![Scenskolan](public/kort.png)

Körs fristående.

## Vad du kan göra

- **Välj manus**: ladda upp en `.txt`-fil, klistra in text eller prova ett av nio exempelmanus.
- **Välj din roll** bland karaktärerna i manuset.
- **Tre övningslägen**:
  - *Full*: hela manuset med alla repliker.
  - *Stickord*: dina repliker och repliken före varje.
  - *Repliker*: bara dina egna repliker.
- **Scener**: hoppa mellan scenerna i sidomenyn eller visa alla.
- **Uppspelning**: webbläsarens röst läser de synliga replikerna i tur och ordning.
- **Kontroll av manus**: fel och varningar visas innan manuset läses in.
- **Konvertera format**: gör om manuset till ett enkelt eller teaterformat (med eller utan
  rollista och Markdown). Resultatet kan kopieras eller laddas ner.
- **Dela**: kopiera en länk där hela manuset ligger i adressen, så att någon annan kan öppna det.
- **Instruktioner** för hur ett manus ska skrivas: `SCEN 1`, `Pippi: Hej alla!`, `(springer in)`.
- Kan installeras som app på mobilen eller surfplattan (PWA).

## Kom igång

```bash
npm install
npm run dev        # utvecklingsserver på port 8080
npm run build      # produktionsbygge till dist/
npm run build:dev  # bygge i utvecklingsläge
npm run preview    # förhandsgranska bygget
npm run lint       # eslint
```

Repot har ingen Dockerfile. `dist/` är en statisk sajt som kan läggas på valfri webbserver.

## Integritet

- Inget konto, ingen inloggning, inga kakor och ingen analys.
- Manus och inställningar sparas bara i `localStorage`:
  - `scenskolan-saved-script`: det senast inlästa manuset
  - `scenskolan-settings`: övningsläge, vald roll och scen
- Delningslänken lägger hela manuset base64-kodat i parametern `?script=` i adressen.
  Den som får länken kan läsa manuset.
- Uppspelningen använder webbläsarens inbyggda talsyntes (`speechSynthesis`).
- Typsnittet Playfair Display hämtas från Google Fonts (`fonts.googleapis.com`). Det är
  appens enda anrop till en extern server. Brödtexten använder systemets typsnitt.

## Struktur

```
src/
  pages/Index.tsx               startsida, val av manus och roll, delning
  components/ScriptDisplay.tsx  manus, övningslägen, uppspelning
  components/AppSidebar.tsx     scener och konvertering
  components/ScriptConverterDialog.tsx   konvertera format
  components/ScriptValidationDialog.tsx  fel och varningar i manuset
  hooks/useScript.ts            inläst manus (localStorage)
  hooks/useSettings.ts          inställningar (localStorage)
  hooks/useScriptPlayback.ts    uppläsning med webbläsarens röst
  utils/scriptParser.ts         tolkar manus till scener, roller och repliker
  utils/scriptValidator.ts      kontrollerar manus
  utils/scriptConverter.ts      byter format
  utils/scriptSharing.ts        delningslänkar
  data/sampleScripts.ts         exempelmanus
vite.config.ts                  Vite och PWA-inställningar
```

## Licens

MIT – se [LICENSE](LICENSE).

## Play it

**https://scenskolan.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/847f8be6-920c-4d15-a95f-c893b7f184ef

> Digitalt replikverktyg för framtida skådespelare: ladda upp manuset, välj karaktär och träna replikerna i tur och ordning.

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

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).

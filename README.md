# Scenskolan

Digitalt replikverktyg för framtida skådespelare: ladda upp manuset, välj karaktär och träna replikerna i tur och ordning.

![Scenskolan](public/kort.png)

**Spela:** https://scenskolan.skolappar.org · **På Skolappar:** [skolappar.org/app/scenskolan](https://www.skolappar.org/app/scenskolan) · öppen källkod (MIT)

## Läroplanen

Scenskolan följer Lgr22 och tränar det här centrala innehållet:

- **Svenska, åk 7–9 – Tala, lyssna och samtala:** Muntliga presentationer och muntligt berättande för olika mottagare. Anpassning av språk, innehåll och disposition till syfte, mottagare och sammanhang. Talmanus och olika verktyg för att planera och genomföra muntliga presentationer, såväl med som utan digital teknik. (SV.7-9.2.3)

## Om Skolappar

Scenskolan är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Scenskolan körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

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

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).

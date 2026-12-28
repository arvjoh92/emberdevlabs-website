# emberdevlabs.com

Statisk sajt. Sex sidor på två språk, en stilmall, inget bygge och inga
beroenden — ladda upp filerna som de är.

| Fil | URL | Används till |
|---|---|---|
| `index.html` | `/` | Startsida |
| `integritetspolicy.html` | `/integritetspolicy.html` | **App Store: Privacy Policy URL** (svenska) |
| `privacy.html` | `/privacy.html` | Samma på engelska — den granskaren läser |
| `support.html` | `/support.html` | **App Store: Support URL (sv)** |
| `en/index.html` | `/en/` | Startsida på engelska |
| `en/support.html` | `/en/support.html` | **App Store: Support URL (en)** |
| `style.css` | — | Delad stilmall, Embers egna färger |
| `bilder/` | — | Nedskalade skärmbilder; `1-hem.png` sitter i hjältebilden |
| `CNAME` | — | GitHub Pages läser domänen härifrån — **ta inte bort** |
| `.nojekyll` | — | Stänger av Jekyll; sajten är ren HTML och ska inte byggas |

Språkväxlaren ligger i topplisten och i sidfoten. Policysidorna ligger kvar på
ROTEN, inte under `/en/`, eftersom `AppConfig.privacyPolicyURL` och App Store
Connect pekar på de adresserna — flytta dem inte.

Startsidans telefon är en RIKTIG skärmbild sedan 2026-12-28 — `bilder/1-hem.png`
i en CSS-ram. HTML-illustrationen som satt där tidigare är borta, och med den
`.phone`-reglerna för hexagoner, rader och etiketter.

`bilder/` innehåller fem rena telefonbilder, 900 px breda, nedskalade ur
`appstore/skarmbilder/ra/` och tagna 2026-12-07 med ett bebott testhushåll.
Samma råbilder bär App Store-bilderna, så byter man ut den ena uppsättningen
ska den andra byggas om.

Två saker att veta om ramen: skärmbilderna har RAKA hörn, så rundningen sitter
på både ramen och bilden — annars sticker bildens hörn ut genom ramen. Och
`.phone` har ingen `aspect-ratio`; bilden bestämmer höjden själv, så en ny
telefonmodell med annat mått varken beskärs eller sträcks.

**Den ENGELSKA sidan visar appen på SVENSKA.** Det är medvetet och inte
förbisett: skärmbilderna är tagna i ett svenskt testhushåll, och innehållet —
varunamn, uppgifter, middagar — är svenskt oavsett vilket språk appen står på.
En engelsk skärmbild hade alltså krävt ett engelskt hushåll, inte bara ett
språkbyte i simulatorn. Vill man ha det är det den vägen som gäller.

## Innan sidan publiceras

1. **Juridiskt namn, organisationsnummer och postadress** i avsnitt 1 på BÅDA
   policysidorna. GDPR kräver att den personuppgiftsansvarige går att
   identifiera; platshållaren är markerad i texten.
2. **Skapa e-postadresserna** `privacy@emberdevlabs.com` och
   `support@emberdevlabs.com` i Google Workspace (alias på det befintliga kontot
   räcker). Båda står i texten och i App Store-posten.

## Så här ligger domänen idag

Domänen är registrerad via **Loopia** (`ns1/ns2.loopia.se`), apex och `www`
pekar på Loopias servrar (`194.9.94.85/86`), och e-posten går till Google
Workspace (`MX → smtp.google.com`) — den ska stå orörd.

**Det finns inget webbhotell.** `https://emberdevlabs.com/` svarar 200, men med
Loopias PARKERINGSSIDA (nginx, PHP, Google Tag Manager) — det är vad en domän
utan webbhotell visar. Certifikatet som finns är Loopias eget och följer inte
med någon annanstans. En tidigare version av den här filen rekommenderade att
ladda upp till `/public_html/`; den mappen finns inte.

## Hosting: GitHub Pages (beslutat 2026-12-06)

Valt för att det är det enda alternativet där **apex-domänen fungerar** och
**MX-posterna aldrig behöver röras**:

- DNS stannar hos Loopia. Bara A-posterna på roten byts, plus en CNAME på `www`.
- Gratis, HTTPS utfärdas automatiskt.
- Sajten blir ett eget PUBLIKT repo — bara den här mappen, inget av appens kod.
  (GitHub Pages på ett privat repo kräver betalplan.)

Bortvalda, med skäl:

- **Loopia webbhotell** — noll DNS-ändringar och certifikatet finns, men kostar
  pengar och filerna måste laddas upp för hand via deras filhanterare.
- **Cloudflare Pages** — gratis och snabbast, men apex kräver att
  namnservrarna flyttas, och då måste MX återskapas för hand. Risk mot
  e-posten för liten vinst.
- **Google Sites** — ingår i Workspace, men fungerar BARA på `www`: en CNAME
  får inte ligga på domänens rot. Sidorna här går inte att ladda upp heller,
  innehållet måste klistras in i deras redigerare.

**Rör inte MX-posterna.**

### Så publiceras den

Sajten bor i den här mappen, i appens PRIVATA repo, och publiceras därifrån
till ett eget PUBLIKT repo — Pages på ett privat repo kräver betalplan. En
andra kopia att hålla i synk vore ett glapp som växer, så ingen sådan finns:
`git subtree push` skickar mappen som den är.

```
git remote add webb https://github.com/<användarnamn>/emberdevlabs-website.git
git subtree push --prefix=website webb main
```

`CNAME` och `.nojekyll` ligger i mappen just för att de ska följa med pushen.
Ligger de bara i GitHubs inställningar försvinner domänen nästa gång något
skriver över grenen.

**Ordningen spelar roll:** lägg in domänen i repots Pages-inställningar FÖRE
DNS:en ändras — det är GitHubs egen rekommendation, och deras sida visar då de
poster du ska föra in hos Loopia.

Apex (`@`) ska peka på GitHubs fyra adresser i stället för Loopias
`194.9.94.85/86`, och `www` blir en CNAME till `<användarnamn>.github.io.`
GitHub skapar omdirigeringen mellan apex och `www` själv. TXT-posterna (SPF,
Firebase, Google) och MX står orörda.

GitHub avråder uttryckligen från **wildcard-poster**, och domänen har en `*`
som pekar på Loopia. Den krockar inte med apex eller `www`, men den låter vem
som helst peka en subdomän mot sin egen Pages-sajt. Värd att ta bort när inget
använder den.

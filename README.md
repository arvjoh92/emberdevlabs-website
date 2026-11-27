# emberdevlabs.com

Statisk sajt. Fyra sidor, ett stilmall, inget bygge och inga beroenden —
ladda upp filerna som de är.

| Fil | URL | Används till |
|---|---|---|
| `index.html` | `/` | Startsida |
| `integritetspolicy.html` | `/integritetspolicy.html` | **App Store: Privacy Policy URL** (svenska) |
| `privacy.html` | `/privacy.html` | Samma på engelska — den granskaren läser |
| `support.html` | `/support.html` | **App Store: Support URL** |
| `style.css` | — | Delad stilmall, Embers egna färger |

## Innan sidan publiceras

1. **Juridiskt namn, organisationsnummer och postadress** i avsnitt 1 på BÅDA
   policysidorna. GDPR kräver att den personuppgiftsansvarige går att
   identifiera; platshållaren är markerad i texten.
2. **Skapa e-postadresserna** `privacy@emberdevlabs.com` och
   `support@emberdevlabs.com` i Google Workspace (alias på det befintliga kontot
   räcker). Båda står i texten och i App Store-posten.

## Så här ligger domänen idag

Domänen är registrerad via **Loopia** (`ns1/ns2.loopia.se`), apex och `www`
pekar på Loopias servrar, och Let's Encrypt-certifikatet för
`emberdevlabs.com` är redan utfärdat. E-posten går till Google Workspace
(`MX → smtp.google.com`) — den ska stå orörd.

**Alternativ A — Loopia webbhotell (rekommenderas).** Ladda upp filerna till
`/public_html/` via Loopias filhanterare eller FTP. Då fungerar
`https://emberdevlabs.com/integritetspolicy.html` direkt, apex och allt, med
certifikatet som redan finns.

**Alternativ B — Google Sites** (ingår i Workspace). Fungerar, men bara på en
**underdomän**: `www.emberdevlabs.com` med `CNAME → ghs.googlehosted.com`.
Apex-domänen går inte att mappa, eftersom en CNAME inte får ligga på roten.
Google utfärdar certifikatet automatiskt. Sidorna här går inte att ladda upp
som de är — innehållet får i så fall klistras in i Sites redigerare.

Rör inte MX-posterna i något av fallen.

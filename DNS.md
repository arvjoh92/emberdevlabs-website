# DNS för emberdevlabs.com

Zonen som den står efter att sajten lagts om till GitHub Pages
**2026-12-28**. Avläst mot `ns1.loopia.se` och verifierad mot 1.1.1.1,
8.8.8.8 och 9.9.9.9 — alla gav samma svar.

Domänen är registrerad hos **Loopia** och använder deras namnservrar. Allt
nedan redigeras i **Kundzon → DNS-editorn**, med ETT undantag som har ett eget
avsnitt längst ner och som är värt att läsa innan något ändras.

## Posterna

### `@` (roten)

| Typ | TTL | Data | Varför |
|---|---|---|---|
| A | 3600 | `185.199.108.153` | GitHub Pages |
| A | 3600 | `185.199.109.153` | GitHub Pages |
| A | 3600 | `185.199.110.153` | GitHub Pages |
| A | 3600 | `185.199.111.153` | GitHub Pages |
| MX | 3600 | `1 SMTP.GOOGLE.COM.` | **Google Workspace — rör aldrig** |
| NS | 3600 | `ns1.loopia.se.`, `ns2.loopia.se.` | Loopias namnservrar |
| TXT | 3600 | `v=spf1 include:_spf.google.com include:_spf.firebasemail.com ~all` | SPF |
| TXT | 3600 | `firebase=projectember-435ef` | Firebases domänverifiering |
| TXT | 3600 | `google-site-verification=Uu6HoThOKEUC3lzogVrQiclUAWsZCBqiATTQQsZJ_7A` | Google Workspace |

**Alla fyra A-posterna ska finnas.** GitHub serverar Pages från fyra adresser
och de är till för redundans; med bara en fungerar sajten, men tappar den
adressen är sajten nere.

**Det får finnas PRECIS EN `v=spf1`-post.** Två ger ett permerror som slår ut
avsändarrätten för BÅDA tjänsterna — alltså både Workspace-mailen och
Firebases lösenordsåterställning. Firebase ber under uppsättningen om en egen
`v=spf1 include:_spf.firebasemail.com ~all`; den ska INTE läggas till, den är
redan hopslagen i raden ovan.

### `www`

| Typ | TTL | Data |
|---|---|---|
| CNAME | 3600 | `arvjoh92.github.io.` |

Punkten på slutet hör till. GitHub gör själv en 301 från `www` till roten.

En CNAME får inte samsas med andra poster på samma namn. Låg det A-poster kvar
här kastar Loopia CNAME:n och serverar A-posterna i stället — editorn visar då
båda, medan namnservrarna svarar med fel sak. Det kostade en halvtimme
2026-12-28.

### `*` (wildcard)

| Typ | TTL | Data |
|---|---|---|
| A | 3600 | `194.9.94.85`, `194.9.94.86` |

Loopias parkeringsservrar. Krockar inte med `@` eller `www` — en explicit post
vinner alltid över wildcarden — men **GitHub avråder uttryckligen från
wildcards**: de låter vem som helst peka en subdomän mot sin egen Pages-sajt.
Värd att ta bort när inget använder den.

### DKIM-nycklarna

| Namn | Typ | Data |
|---|---|---|
| `google._domainkey` | TXT | `v=DKIM1;k=rsa;p=MIIBIjANBgkqhkiG9w0…` (Workspace) |
| `firebase1._domainkey` | CNAME | `mail-emberdevlabs-com.dkim1._domainkey.firebasemail.com.` |
| `firebase2._domainkey` | CNAME | `mail-emberdevlabs-com.dkim2._domainkey.firebasemail.com.` |

De två Firebase-posterna bär den egna avsändardomänen för
lösenordsåterställningsmailen (Firebase Console → Authentication → Templates →
Customize domain). Utan dem faller mailen tillbaka på Firebases egen adress.

## Fällan: "Konfigurering" ligger UTANFÖR DNS-editorn

**Kundzon → Inställningar för emberdevlabs.com → Konfigurering** har en ruta
som heter `DNS`, med ett fält **Mål**, en kryssruta **"Synkronisera
domännamnet och subdomänen www"** och **Typ av pekning**.

Den rutan hanterar `@` och `www` med ETT enda mål, och den går FÖRE det som
står i DNS-editorn. Resultatet när de säger emot varandra är lömskt: editorn
visar dina poster, zonens serienummer uppdateras när du sparar — och
namnservrarna svarar ändå med Loopias adresser. Det ser ut som att sparningen
inte går igenom, och det gör den alltså.

Så ser du det: lägg in posterna, vänta några minuter, och jämför
`dig +short emberdevlabs.com A @ns1.loopia.se` med vad editorn visar.

Idag pekar Mål på `185.199.108.153`, alltså en av GitHubs adresser, och då
drar den åt samma håll som zonen. **Tryck inte "Spara" i den rutan med
kryssrutan ibockad** — då skrivs `www` om till en A-post och CNAME:n ovan
försvinner. Ska Loopia sluta lägga sig i helt är valet **"Inga inställningar"**,
som är det Loopias egna guider använder när DNS sköts någon annanstans. Deras
dokumentation varnar samtidigt för att ett byte av konfigurationen kan påverka
zonen, så ta en kopia av posterna innan.

## Kontrollera zonen

```bash
for ns in ns1.loopia.se ns2.loopia.se 1.1.1.1; do
  echo "=== $ns ==="
  dig +short emberdevlabs.com A @$ns | sort
  dig +short www.emberdevlabs.com CNAME @$ns
  dig +short emberdevlabs.com MX @$ns
  dig +short emberdevlabs.com TXT @$ns
done
```

Båda Loopias namnservrar ska ge samma svar. Gör de inte det har zonen inte
pushats färdigt — vänta, i stället för att ändra i poster som är rätt. Det
hände under uppsättningen av Firebase-verifieringen: `firebase=`-posten syntes
på ns2 men inte på ns1 i flera minuter.

TTL:en är 3600, så en resolver som redan slagit upp ett gammalt värde kan
hålla kvar det i upp till en timme. Att GitHubs domänkontroll klagar en stund
efter en ändring är alltså normalt.

---
name: budmal-fran-lonsamhet
description: Sätter eller ser över mål-ROAS/COS i Google Ads (PMax, Shopping, Search) utifrån orderns lönsamhet i stället för känsla eller historik. Använd när någon frågar "vilket ROAS-mål ska vi ha", "går vi med vinst", "vad är vår breakeven" eller vill justera budmål i en e-handel.
---

# Sätt budmål i Google Ads från lönsamhet

Du hjälper en e-handlare att sätta budmål som bygger på vad en order faktiskt tjänar, inte på vad som "brukar fungera". Plattformsdata styr, egen data kontrollerar, tester bevisar.

## Begrepp

- **GM1**: bruttovinst per order efter inköp och returer.
- **GM2**: GM1 minus kostnader för att leverera ordern (plock, frakt, betalning, returhantering).
- **GM3**: GM2 minus annonskostnaden. Det är det som blir kvar.
- **Tillförd andel**: hur stor del av försäljningen som annonsen faktiskt skapar, och som inte hade kommit ändå. Kallas ofta inkrementalitet.

## 1. Samla underlag

Fråga efter det som saknas. Gissa aldrig tyst.

| Underlag | Exempel | Källa |
|---|---|---|
| Snittorder (AOV) | 900 kr | Google Ads eller ordersystem |
| Är Googles konverteringsvärde inkl eller exkl moms? | Inkl | Fråga alltid |
| Momsfaktor | 1,25 | Land |
| Produktmarginal (efter inköp) | 40 % | Ekonomi |
| Returgrad | 22 % | Ekonomi/BI |
| Kostnader per order: plock/pack, frakt ut, betalning | 10 + 42 + 6 kr | Ekonomi/logistik |
| Returhantering per returnerad order | 60 kr | Logistik |
| Fraktintäkt per order | 15 kr | Ekonomi |
| Tillförd andel per kampanjtyp | se nedan | Test, annars standard |
| Nuvarande mål-ROAS per kampanj/segment | 5,5 | Google Ads |

Standardvärden för tillförd andel om inget test finns (märk alltid som antagande): Search brand 20 %, PMax 70 %, Search generisk 80 %, Demand Gen/Video 80 %.

## 2. Räkna (allt exkl moms)

1. AOV exkl moms = AOV ÷ momsfaktor (om värdet är inkl moms).
2. GM1 per order = AOV exkl moms × (1 − returgrad) × produktmarginal.
3. GM2 per order = GM1 − plock/pack − frakt − betalning − returhantering × returgrad + fraktintäkt.
4. Breakeven-ROAS = AOV exkl moms ÷ GM2. (Breakeven-COS = 1 ÷ breakeven-ROAS.)
5. Rekommenderad mål-ROAS = breakeven-ROAS ÷ tillförd andel.
6. Mål i Google = rekommenderad mål-ROAS × momsfaktor (bara om Googles värde är inkl moms).

Räkna i kod eller visa uträkningen steg för steg. Räkna aldrig i huvudet.

Om GM2 ≤ 0: stoppa. Produkten eller segmentet går inte att annonsera lönsamt. Säg det rakt ut.

## 3. Jämför och föreslå

- Jämför nuvarande mål i Google med målet i steg 6.
- Föreslå ändringar på högst ±20 % per gång. Är skillnaden större: föreslå första steget och när nästa kan tas (efter 1–2 veckor med stabil data).
- Flagga rött om nuvarande mål ligger under breakeven i Googles valuta. Då köper kontot förlust.
- Per segment (t ex hög, mellan och låg marginal, eller egna märken): räkna med segmentets egen marginal och snittorder om de finns. Egna märken har ofta högre marginal, alltså lägre breakeven, och tål ett lägre mål. Jämför dem i GM3-kronor, inte i ROAS.

## 4. Kontroller innan du svarar

- [ ] Moms: är det klart om Googles värde är inkl eller exkl moms? Om det är oklart, fråga och visa båda varianterna.
- [ ] Returer är med i både GM1 och GM2.
- [ ] Tillförd andel är märkt som test eller antagande.
- [ ] Inga mål är kopierade från ett annat företag eller konto.
- [ ] Ingen ändring är större än ±20 % i ett steg.

## 5. Så redovisar du

1. Börja med svaret på en rad: vilket mål som rekommenderas och om nuvarande mål går med vinst.
2. En tabell per kampanj/segment: AOV exkl moms, GM2 per order, breakeven-ROAS, tillförd andel, rekommenderat mål (exkl moms), mål i Google, nuvarande mål, föreslagen ändring.
3. Två–tre meningar om varför, i klartext.
4. **Vad vi behöver veta bättre**: vilka antaganden som bör testas (oftast tillförd andel, via geo- eller holdout-test).

## Exempel

AOV 1 125 kr inkl moms → 900 kr exkl moms.
GM1 = 900 × 0,78 × 0,40 = 281 kr.
GM2 = 281 − 58 − 13 + 15 = 225 kr.
Breakeven-ROAS = 900 ÷ 225 = 4,0 (COS 25 %).
PMax med 70 % tillförd andel: 4,0 ÷ 0,7 = 5,7 exkl moms → 7,2 i Google (inkl moms).

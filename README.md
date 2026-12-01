# Lönsamma Google Ads

Skills för Claude som hjälper en e-handel att styra Google Ads mot vinst i stället för mot ROAS från magkänsla.

En skill är en instruktion som lär en AI-assistent ett arbetssätt. Då blir svaret lika bra varje gång, i stället för att var och en skriver sina egna prompter.

## Innehåll

| Skill | När du använder den | Vad du får |
|---|---|---|
| budmal-fran-lonsamhet | När mål-ROAS eller COS ska sättas eller ses över | Breakeven per order, rekommenderat budmål per kampanjtyp och hur stora steg du bör ändra i |

## Kom igång

1. Ladda ner mappen för den skill du vill använda (under `skills/`).
2. Lägg till den som skill i Claude (Inställningar → Skills), eller lägg mappen i `.claude/skills/` om du använder Claude Code.
3. Skriv som vanligt, till exempel "vilket ROAS-mål ska vi ha i PMax?". Claude väljer rätt skill själv.

## Tankarna bakom

- **Lönsamhet före ROAS.** Ett ROAS-mål säger inget förrän du vet vad en order tjänar efter inköp, frakt och returer.
- **Inga påhittade siffror.** Skillen ber om dina egna siffror och märker tydligt ut det som är antaganden.
- **Små steg.** Budmålen ändras högst ±20 % åt gången, så att Googles budgivning hinner anpassa sig.
- **Testa det du antar.** Hur mycket försäljning annonserna faktiskt skapar är det största antagandet. Det bör prövas med geo- eller holdout-test.
- **Allmän.** Här finns inga företagsspecifika uppgifter. Lägg in dina egna marginaler och kostnader för bäst resultat.

## Bra att veta

Det här är ett personligt projekt utan koppling till någon arbetsgivare. Siffrorna i exemplen är påhittade.

Gjord av [Johan Uhrbom](https://www.johanuhrbom.com).

## In English

A Claude skill in Swedish for e-commerce teams: set Google Ads target ROAS/COS from order profitability (margin, shipping, returns and incrementality) instead of gut feeling or history.

## Licens

MIT, se [LICENSE](LICENSE).

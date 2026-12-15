# Mormorskakan

App för släkttävlingen Mormorskakan. Alla bakar samma recept: en kaka i fem lager, tre bruna i sockerkaka och två ljusa i en smör- och sockerblandning.

## Så fungerar den

1. **Deltagare**: lägg till alla som bakat.
2. **Foto**: fotografera snittytan på varje kaka (kameran öppnas via filväljaren på mobilen).
3. **Bildkvalitet**: en snabb kontroll görs direkt i appen (upplösning, ljus, kontrast, skärpa, utfrätta partier). Claude gör sedan en egen kontroll innan kakan bedöms. Är bilden för dålig föreslås ett nytt kort.
4. **Bedömning**: Claude mäter ut de sex lagergränserna på bilden och sätter poäng på avgränsning, saftighet, smörblandningens textur och färg. Lagerjämnheten räknas ut matematiskt från gränserna (variationskoefficienten mellan lagrens tjocklek). Gränserna går att dra för hand, med zoom, för högsta precision. Alla poäng kan justeras manuellt.
5. **Topplista**: sorteras efter poäng. "Jämför med Claude" visar alla kakor blint bredvid varandra och avgör placeringar där poängen ligger nära. Ordningen kan också flyttas för hand.

## Poäng

| Kriterium | Vikt |
|---|---|
| Lika tjocka lager (uppmätt) | 35 % |
| Tydlig avgränsning | 25 % |
| Saftig sockerkaka | 20 % |
| Slät smörblandning, inte kornig | 10 % |
| Ren färg på smörblandningen | 10 % |

Fel antal lager eller fel ordning ger 10 poängs avdrag. Jämnhetspoäng = 10 − 40 × variationskoefficienten (0 till 10).

## Körning

Appen är en enda fil, `index.html`, och körs som artifact på claude.ai, där den använder `db` (lagring), `assets` (foton) och `sample` (Claudes bildbedömning). Öppnas filen direkt i en webbläsare fungerar mätning och manuell poängsättning, med lagring i webbläsaren.

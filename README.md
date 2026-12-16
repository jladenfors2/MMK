# Mormorskakan

App för släkttävlingen Mormorskakan. Alla bakar samma recept: en kaka i fem lager, tre bruna i sockerkaka och två ljusa i en smör- och sockerblandning.

## Så fungerar den

1. **Deltagare**: lägg till alla som bakat.
2. **Foto**: ta en bit i taget och fotografera den på nära håll, gärna på ett vitt papper (kameran öppnas via filväljaren på mobilen). En bit räcker, två eller tre ger en säkrare bedömning. Kakans poäng är snittet av bitarna.
3. **Bildkvalitet**: en snabb kontroll görs direkt i appen (upplösning, ljus, skärpa, färgstick, kontrast, utfrätta partier). Bedömningen startar med att Claude gör en grov kontroll av hela bilden, läser av nummerlappen och ringar in biten. Går lagren inte att mäta stoppas bedömningen med ett råd till fotografen.
4. **Bedömning**: Claude får ett förstorat utsnitt av biten och drar 2–3 mätlinjer tvärs över lagren på olika ställen längs biten (biten kan ligga åt vilket håll som helst). Lagerjämnheten räknas ut matematiskt från mätlinjerna. Avgränsning, saftighet, smörblandningens textur och färg får poäng med säkerhet. Färgen bedöms mot en vitreferens i bilden, så varmt kvällsljus inte räknas som missfärgning. Mätpunkterna går att dra för hand, med zoom, och alla poäng kan justeras manuellt.
5. **Topplista**: sorteras efter poäng. "Jämför med Claude" visar den bäst fotograferade biten av varje kaka blint bredvid varandra och avgör placeringar där poängen ligger nära. Ordningen kan också flyttas för hand.

## Poäng

| Kriterium | Vikt |
|---|---|
| Lika tjocka lager (uppmätt) | 35 % |
| Tydlig avgränsning | 25 % |
| Saftig sockerkaka | 20 % |
| Slät smörblandning, inte kornig | 10 % |
| Ren färg på smörblandningen | 10 % |

Fel antal lager eller fel ordning ger 10 poängs avdrag. Jämnhetspoäng = 10 × e^(−variationskoefficienten / 0,4), i snitt över mätlinjerna. Ljusa lager två tredjedelar så tjocka som de bruna ger cirka 6,3, hälften cirka 4,7, en tredjedel cirka 3,3 och en fjärdedel cirka 2,7. Kurvan ger aldrig 0, så även kakor med mycket tunna ljusa lager går att rangordna.

## Körning

Appen är en enda fil, `index.html`, och körs som artifact på claude.ai, där den använder `db` (lagring), `assets` (foton) och `sample` (Claudes bildbedömning). Öppnas filen direkt i en webbläsare fungerar mätning och manuell poängsättning, med lagring i webbläsaren.

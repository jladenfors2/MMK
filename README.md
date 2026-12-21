# Mormorskakan

App för släkttävlingen Mormorskakan. Alla bakar samma recept: en kaka i fem lager, tre bruna i sockerkaka och två ljusa i en smör- och sockerblandning.

## Så fungerar den

1. **Deltagare**: lägg till alla som bakat.
2. **Foto**: ta en bit i taget och fotografera den på nära håll, gärna på ett vitt papper (kameran öppnas via filväljaren på mobilen). En bit räcker, två eller tre ger en säkrare bedömning. Kakans poäng är snittet av bitarna.
3. **Bildkvalitet**: en snabb kontroll görs direkt i appen (upplösning, ljus, skärpa, färgstick, kontrast, utfrätta partier). Bedömningen startar med att Claude gör en grov kontroll av hela bilden och ringar in biten. Nummerlappar i bilden används inte. Går lagren inte att mäta stoppas bedömningen med ett råd till fotografen.
4. **Bedömning**: Claude får ett förstorat utsnitt av biten och drar 2–3 mätlinjer tvärs över lagren på olika ställen längs biten (biten kan ligga åt vilket håll som helst). Lagerjämnheten räknas ut matematiskt från mätlinjerna. Avgränsning, saftighet, smörblandningens textur och färg får poäng med säkerhet. Färgen bedöms mot en vitreferens i bilden, så varmt kvällsljus inte räknas som missfärgning. Mätpunkterna går att dra för hand, med zoom, och alla poäng kan justeras manuellt.
5. **Topplista**: sorteras efter poäng. "Jämför med Claude" visar den bäst fotograferade biten av varje kaka blint bredvid varandra och avgör placeringar där poängen ligger nära. Ordningen kan också flyttas för hand.
6. **Så går bedömningen till**: förstasidan förklarar kriterierna och vikterna, hur jämnheten räknas, stegen i bedömningen och vad som görs för att det ska bli rättvist. Innan någon kaka är bedömd ligger förklaringen överst, sedan flyttar den ned under deltagarna.
7. **Inför prisutdelningen**: ett underlag för den som presenterar topp tre, i ordningen trea, tvåa, etta. För varje placering visas kakans styrkor, hur tjocka de ljusa lagren är jämfört med de bruna och vilka kriterier som skilde den från kakan under, med poängskillnaden. Claude kan också skriva en kort text att läsa upp, och underlaget går att kopiera.

## Poäng

| Kriterium | Vikt |
|---|---|
| Jämna lager (uppmätt) | 35 % |
| Tydlig avgränsning | 25 % |
| Saftig sockerkaka | 20 % |
| Slät smörblandning, inte kornig | 10 % |
| Ren färg på smörblandningen | 10 % |

Fel antal lager eller fel ordning ger 10 poängs avdrag. Jämnhetspoängen är snittet av två uträknade delar:

- **Balans**: enligt originalreceptet ska de ljusa lagren vara tunnare än de bruna. Med r = ljusa lagrens tjocklek delat med de brunas ger r mellan 0,35 och 0,7 full poäng, 10. Under 0,35 blir poängen 10 − 20 × (0,35 − r), över 0,7 blir den 10 − 12 × (r − 0,7).
- **Likformighet** = 10 × e^(−u / 0,2), där u är snittet av variationen mellan de bruna lagren, mellan de ljusa lagren och för varje lager mellan mätlinjerna, alltså längs biten.

Med raka, jämna lager ger ljusa lager mellan en tredjedel och två tredjedelar så tjocka som de bruna cirka 9,5–10 i jämnhet, en fjärdedel cirka 8,8, lika tjocka lager cirka 8 och ljusa lager en och en halv gång så tjocka som de bruna cirka 5. Böljande eller avsmalnande lager drar ned likformigheten.

## Körning

Appen är en enda fil, `index.html`, och körs som artifact på claude.ai, där den använder `db` (lagring), `assets` (foton) och `sample` (Claudes bildbedömning). Öppnas filen direkt i en webbläsare fungerar mätning och manuell poängsättning, med lagring i webbläsaren.

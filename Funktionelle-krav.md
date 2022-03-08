
Spilfirmaet Drechsler skal have bygget en online version af det klassiske brætspil Matador.

I første iteration skal der bygges et **tekstbaseret** spil - ingen grafisk grænseflade. Al interaktion sker gennem konsollen, hvor én bruger registrerer deltagere og foretager valg på vegne af alle.

Spillet skal kunne spilles ad flere omgange. Når programmet fortsættes skal spillet huske hvor spillere stod og hvad de ejede (penge, bygninger, grunde, rederier osv). Men man skal som bruger også have mulighed for at starte et nyt spil, selvom der er et igang.

Der skal være spilleplade med de 40 felter man ser på et klassisk Matador brætspil.


En konto med et startbeløb på 30000kr oprettes for hver spiller. Hver gang en spiller passerer startfeltet indkasseres 4000kr.
Systemet  bestemmer i hvilken rækkefølge deltagerne skal slå med terningen ved at genere en liste med spillernes navne i tilfældig rækkefølge. Når det er en spillers tur, skal der slås med de to terninger. En terning er 6-sidet, så en spiller kan rykke mellem 7 og 12 felter frem ved et slag. Det felt spilleren lander på, er forbundet med nogle konsekvenser for spilleren som vises i grænsefladen. Der skal altid foretages et valg fra brugeren (en accept eller en afvisning), før konsekvensen eksekveres. 
 
Der findes en række forskellige felter: Grund, Fængsel, Parkering, Rederier, Skat, Prøv Lykken osv.  

**Regler forbundet med Grunde:**
Hvis feltet er en grund, skal det undersøges om det ejes og af hvem.  
Hvis feltet ikke ejes af nogen, skal det beregnes om spilleren har råd til at købe grunden, og der skal i de tilfælde vises et tilbud om at købe grunden, som spilleren kan afvise eller acceptere. 
Hvis feltet ejes af en anden skal spilleren forevises et krav om at betale husleje. Dette skal accepteres eller afvises før det eksekveres.
Hvis feltet ejes af spilleren selv, skal spilleren forevises muligheden for at bebygge med enten et hus eller et hotel, som igen enten kan afvises eller accepteres.


Der er tilsvarende regler forbundet med de andre typer af felter, som vi gerne uddyber ved lejlighed.


Senere vil spilfirmaet gerne have at spillet skal kunne spilles online som et multiplayer spil og have en grafisk grænseflade, hvor man ser bræt, terninger, penge og skøder. De har allerede fået lavet en [prototype](https://www.drechslerspil.dk/) på dette.



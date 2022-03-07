Spilfirmaet Drechsler skal have bygget en online version af det klassiske brætspil Matador.

I første iteration skal der bygges et **tekstbaseret** spil - ingen grafisk grænseflade. Al interaktion sker gennem konsollen, hvor brugeren får mulighede for at taste sine valg igennem spillet.

Spillet skal kunne spilles af flere omgange og skal kunne køre på en af spillernes computer. 

Der skal være spilleplade med 40 felter af forskellig slags, spillere,  2 terninger og en bunke lykke kort. Penge er repræsenteret som tal på en konto som hver spiller er associeret med.

En spiller starter med at registrere deltagende spillere.  En konto med et startbeløb på 30000kr oprettes for hver spiller. Hver gang en spiller passerer startfeltet indkasseres yderligere 4000kr.
Systemet  bestemmer hvilken rækkefølge deltagere skal slå med terningen ved at genere en liste med spillernes navne i tilfældig rækkefølge. Spillerne skiftes herefter til at slå med 2 terninger. En terning er 6-sidet. Et slag får systemet til at rykke spilleren frem til det rette felt.

Når en spiller lander på et felt reagerer spillet med en dialog svarende til det felt spilleren er landet på.  
Der findes en række forskellige felter med hver deres indhold: Fængsel, Parkering, Rederier, Skat osv.  Data om disse skal placeres i en konfigurationsfil og indlæses ved spillets begyndelse. Hvis feltet er en grund skal det undersøges om det ejes og af hvem.  Det skal beregnes om spilleren har råd til at købe grunden, og der skal komme tilbud om at købe. Hvis feltet ejes af spilleren selv, skal der udregnes et købstilbud, hvis spilleren har råd til at bebygge med enten huse eller hoteller.

Senere vil spilfirmaet gerne have at spillet skal kunne spilles online som et multiplayer spil og have en grafisk grænseflade, hvor man ser bræt, terninger, penge og skøder. Koden skal i nogen grad tage højde for dette. 



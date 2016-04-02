## Opis aplikacije

V glavnem oknu dva igralca igrata črnobelo. Vsak od igralcev je lahko človek ali računalnik. Človek vnaša poteze s klikom na polje, ki ga želi igrati.

Aplikacija je vedno v enem izmed treh stanj:

**_Začetek_:**

1. Igralec izbere nasprotnika ali igralca:

- človek \- človek (default nastavitev)
- človek \- računalnik (izbiramo lahko med tremi različnimi težavnostmi: naključno, algoritem minimax, algoritem alfabeta)
- računalnik \- računalnik (pomerijo se različne težavnosti računalnika)

2. Igralec izbere velikost igralne plošče:

- 5x5
- 6x6
- 7x7
- 8x8
- 9x9

**_Igra - med igro so v oknu naslednji podatki_:**

- trenutna pozicija
- kdo je trenutno na potezi
- možnost izbire namiga


**_Konec igre - poda zmagovalca_**

**Prehodi med stanji:**

- Prehod iz začetka v igro: sproži ga uporabnik, ko izbere drugega nasprotnika
- Prehod iz igre v konec igre: sproži ga uporabniški vmesnik, ko ugotovi, da je igre konec
- Prehod iz konec igre v začetek : sproži ga uporabnik, ko klikne nova igra

## Struktura aplikacije
Aplikacia je implementriana v Pythonu 3. Ima 2 dela:
- Uporabniški vmesnik: uporablja kjižnico ([tkinter] (https://wiki.python.org/moin/TkInter)).

## Uporabniški vmesnik: 
 - Tkinter, canvas
 - Možnost shranjevanja in odpiranja iger in izbire dimenzije šahovnice
 - Igralec se s programom sporazumeva prek table-šahovnice z NxN polji. Tabela je predstavljena z matriko
 - Ko igralec želi vstaviti krogec na želeno polje, se (če je poteza dovoljena) informacija zapiše v matriko in ga   program na canvasu nariše. V nasprotem primeru program na canvas napiše, da je bila poteza nepravilna

## Igranje računalnika: TBA

## Načrtovanje strukture programa: TBA 
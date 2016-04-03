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
- Uporabniški vmesnik: uporablja kjižnico [tkinter] (https://wiki.python.org/moin/TkInter).
- Računalniški igralec: računalnik izbira svoje poteze z algoritmi minimax, alfa-beta rezanjem ali naključno. 

## Kako zaženemo aplikacijo
Glavni program poženemo z 
`python3 Crnobelo.py`


## Razredi
Razredi so razporejeni v tri datoteke. 

V datoteki `Crnobelo.py`se nahaja grafični vmesnik.

V datoteki `Igralci.py` se nahajajo vse vrste igralcev.

V datoteki `Tabla.py` se nahaja logika igre.

###Razred ``

## Opis aplikacije

V glavnem oknu dva igralca igrata črnobelo. Vsak od igralcev je lahko človek ali računalnik. Človek vnaša poteze s klikom na polje, ki ga želi igrati.

Aplikacija je vedno v enem izmed treh stanj:

**_Začetek_:**

1 Igralec izbere nasprotnika ali igralca:

- človek \- človek (default nastavitev)
- človek \- računalnik (izbiramo lahko med tremi različnimi težavnostmi: naključno, algoritem minimax, algoritem alfabeta)
- računalnik \- računalnik (pomerijo se različne težavnosti računalnika)

2 Igralec izbere velikost igralne plošče:

- 5x5
- 6x6
- 7x7
- 8x8
- 9x9

Izbere lahko tudi barvo ozadja in vklopi ali izklopi zvok.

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

### Razred `Crnobelo`
V razredu Crnobelo je definiran uporabniški vmesnik. Definirane so naslednje metode:
- `zacni_igro(self, beli, crni)` : začni igro z igralcema beli in crni.
- `nova_igra(self, beli, crni, velikost`: začne novo igro s spremenjeno velikostjo in igralcema
- `izberi(self, xy)`: na platnu nariše krogec na xy = (x, y)
- `pobarvaj_namig(self)`: pobarva namig
- `pobravaj_poteze(self)`: pobarva veljavne poteze
- `shrani(self)`: shrani igro v tekstovno datoteko
- `odpri(self)`: odpre igro iz tekstovne datoteke
- `prekini_igralce(self)`: prekine igralca
- `zvok(self, bool)`: izklopi zvok

### Razred `Tabla`
V razredu Tabla je definirana logika igre. Definirane so naslednje metode:
- `dovoljeno(self, x, y)`: preveri, če je poteza (x,y) dovoljena
- `je_konec(self)`: preveri, če je konec
- `kopija(self)`: ustvari kopijo
- `shrani_pozicijo(self)`: shrani pozicijo v zgodovino
- `razveljavi(self)`: razveljavi potezo in se vrne v prejšnje stanje
- `veljavne_poteze(self)`: vrne seznam veljavnih potez
- `spremeni_matriko(self, x, y, n)`: določi možne poteze za (x,y) v matriki
- `povleci_potezo(self, (x,y))`: ob izpolnjenih pogojih pokliče spremeni_matriko(self, x, y, n) in shrani_pozicijo(self).

## Igralci
V Igralcih so različne vrste razredov, vsak za svojega igralca. Vsak ima naslednje metode:
- `__init__(self, Crnobelo)`: konstruktorju podamo objekt Crnobelo, s katerim lahko dostopa do uporabniškega vmesnika in stanja igre
- `igraj(self)`: igra potezo
- `klik(self, event)`: deluje, če je igralec na potezi in je uporabnik kliknil na polje (x,y)(=event) na plošči.

### Razred `Minimax`
Igralec računalnik, ki igra z metodo minimax.

### Razred `Alfabeta`
Igralec računalnik, ki igra z metodo alfa beta rezanjem. 

### Razred `Nakljucno`
Igralec je računalnik, ki potezo odigra naključno.

### Razred `Clovek`
Igralec je človek, potezo dobi s klikom na miško.

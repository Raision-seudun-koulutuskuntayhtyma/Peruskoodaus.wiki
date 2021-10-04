# Muuttujat
Pythonissa muuttujia (variable) ei tarvitse määritellä (define) erikseen. Muuttujan näkyvyys (scope) määräytyy sen mukaan, missä kohtaa ohjelmakoodia muuttujaa käytetään. Muuttujan tietotyypin ratkaisee arvo (value), joka muuttujalle annetaan sijoituslauseessa. Esimerkiksi:

```python
etunimi = 'Kalle' # muuttujan nimi on etunimi ja sen arvoksi annetaan merkkijono (string) Kalle
ika = 33 # muuttujan nimi on ika (ei skandeja) ja sen arvona on kokonaisluku (integer)
keskiarvo = 7.42 # muuttujan nimi on keskiarvo ja arvo on liukuluku (float), huom. desimaalipiste
```
Muuttujat voivat olla yksinkertaisia (simple) tai rakenteellisia (constructed). Yksinkertaiseen muuttujaan voi tallentaa vain yhden arvon kerrallaan. Rakenteelliseen muuttujaan voi tallentaa useita arvoja. Toisin kuin monissa muissa ohjelmointikielissä, Pythonissa rakenteelliseen muuttujaan voi tallentaa eri tietotyyppejä olevia arvoja. Esimerkiksi:

```python
vuosisadat = {'+': 1800, '-': 1900, 'A': 2000} # Sanakirja (dictionary) avain-arvo-parit (key value pair)
```
# Komennot (commands)
Pythonissa voidaan käyttää erilaisia komentoja tietojen muokaamiseen. Komennot voidaan jakaa karkeasti funktioihin (function) ja metodeihin (method)

## Funktiot
Pyhtonissa on valmiita ns. sisäänrakennettuja (built in) funktioita ja käyttäjän itsensä rakentamia (user defined) funktioita.
funktiolla on nimi ja sille voidaan antaa argumentteja (argument). Argumentit tulevat kaarisulkujen sisään ja niitä voi olla useita. Esimerkiksi:

```python
kuukaudet = int(kuukaudet_str) # funktio int muuttaa argumenttina annetun kuukaudet_str:n kokonaisluvuksi
```

## Metodi
Metodi on olioon (object) kuuluva funktio. Pythonissa kaikki tietotyypit ovat myös olioita. Esimerkiksi merkkijonoissa on metodi `upper()`. Esimerkiksi muutetaan teksti isoihin kirjaimiin:

```python
henkilotunnus = henkilotunnus.upper() # Merkkijonomuuttujan (olio) upper-metodia kutsutaan ja tallennetaan tulos samaan muuttujaan
```
# Operaattorit
Kun muuttujalle annetaan arvo, se tehdään sijoitusoperaattorin `=` avulla. Laskennassa käytetään laskuoperaattoreita (`+`, `-`, `*` jne). Samaa operaattoria voi käyttää vain yhteen tarkoitukseen. Esim. `=` on varattu sijoitusoperaattoriksi. Sitä ei voi enää käyttää vertailuoperaattorina tulkittaessa onko muuttujan arvo jotain, vaan tarvitaan toinen operaattori `==`. Esimerkiksi:

```python
if vastaus == 'ei': # Tutkitaan onko vastausmuuttujan arvo ei,
    pass

kuukaudet_str = henkilotunnus[2:4] # Haetaan merkkijonosta kirjaimet 2 - 4, miinus varattu vähennyslaskulle, siksi :
```

## Kolmivaiheinen operaattori (ternary operator)

Pythonissa on mahdollista käyttää yksinkertaisiin if-lausekkeisiin
ns. kolmivaiheista operaattoria. Sen muoto on:
```python
A if EHTO else B
```
Operaattorin lopputulos on A, jos EHTO on tosi, muuten B.

Esim.
```python
sankari_on_vahva = True if on_batman else False
```

# Merkkijonot
Merkkijonot (string) ovat todellisuudessa kirjainvektoreita (character array). Nimensä mukaisesti merkkijonossa on kirjainmerkkejä peräkkäin. Yksittäiseen kirjainmerkkiin viitataan indeksillä (index). Ensimmäinen kirjainmerkki on indeksiltään 0. Indeksin tunnisteena on hakasulut `[]`.

# Modulit ja omat funktiot
Kun ohjelmasta tulee suurempi, toiminnot kannattaa määritellä omissa moduleissa, jotta pääohjelman rivimäärä pysyy järkevänä.
Moduli on tavallinen python-tiedosto. Sinne määritellään ohjelman tarvitsemat toiminnot funktioina:

```Python
def tarkista_hetu(hetu):
    """Tarkistaa, että henkilötunnus on oikein muodostettu
    käyttäen modulo 31 tarkistettta

    Args:
        hetu (string): Suomalainen henkilötunnus merkkijonona

    Returns:
        boolean: True, jos oikein, False, jos väärin
    """
    return oikein
```
Kun olet luonut funktion rungon, lisää `docstring` antamalla kolme kokolainausmerkkiä `"""`

## Modulin funktion käyttäminen muualla
Funktiota voi käyttää toisessa tiedostossa lisäämällä sen alkuun `import`-komennon. Seuraavassa esimerkissä on modulin `hetutarkistus.py` funktion `tarkista_hetu`käyttöön tarvittavat komennot.
```python
# Modulien ja kirjastojen lataukset
import hetutarkistus as ht

# Tarkistetaan onko hetu oikein
oli_oikein = ht.tarkista_hetu(kysytty_hetu)

```

## Dekoraattorit

Dekoraattori on Pythonin ominaisuus, jonka avulla voidaan muuttaa
funktion tai luokan perustoimintaa hieman koodilla, joka ajetaan
dekoroidun funktion yhteydessä.

Alla esimerkki, jossa tehdään dekoraattori, joka mittaa funktion käyttämän
ajan ja tulostaa sen.

```python
import time

def aika_mitattu(funktio):
    def mittaaja(*args, **kwargs):
        print("Aloitettan ajan mittaus")
        t0 = time.time()
        funktio(*args, **kwargs)
        t1 = time.time()
        print("Valmis")
        print("Mitattu aika:", t1 - t0, "sekuntia")
    return mittaaja

@aika_mitattu
def nuku_hyvin(sek):
    print("Nukutaan", sek, "sekuntia")
    time.sleep(sek)

if __name__ == '__main__':
    nuku_hyvin(3)
```


# Suomalainen henkilötunnus
Suomalaisen henkilötunnuksen rakenne ja historia löytyvät [Wikipediasta](https://fi.wikipedia.org/wiki/Henkil%C3%B6tunnus)




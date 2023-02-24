# Jakelun luominen

Python-sovellus vaatii käyttäjältä Python-tulkin toimiakseen. Jos halutaan tehdä ilman tulkkia toimiva sovellus, luodaan asennuspaketti, joka sisältää Python-linkkikirjaston (dll) ja tarvittavat Python-kirjastot ja -modulit sekä muut sovelluksen käyttämät tiedostot. Asennuspaketin lisäksi voidaan luoda asennusohjelma (installer).

## Jakelu Github-repositoriosta

### Työvaiheet
1. Kloonataan repositorio paikalliselle koneelle
2. Luodaan Python-virtuaaliympäristö
3. Päivitetään `pip` uusimpaan versioon
4. Ladataan tarvittavat ulkoiset kirjastot `pip`-komentojen avulla

### Virtuaaliympäristön luominen
Jotta sovelluksen vaatimat kirjastot eivät sotkisi koneen muiden Python-ohjelmien toimintaa, luodaan virtuaaliympäristön, jonka Python-tulkkia käytettään sovelluksen ohjelmoinnissa, ja johon lisäkirjastot asennetaan.
Virtuaaliympäristö luodaan terminaalissa komennolla `python3 -m venv venv`. Komento luo hakemiston `venv`. (Kun avaat vscoden uudestaan ja terminaalissa ei lue venv avaa uusi terminaali)
Jos venv on aktivoitu alhaalla lukee venv.
![Screenshot 2023-02-23 at 10 10 57](https://user-images.githubusercontent.com/122267866/220852990-3ef60bfb-3c6e-4681-8a6d-872692964898.png)

### Kirjastojen lataaminen
Sovellus saattaa käyttää kirjastoja. Python-terminologiassa kaikki Python-tiedostot, joita ohjelma käyttää, ovat moduuleja (module). Yleisesti käytetään kuitenkin termiä kirjasto, kun tarkoitetaan erikseen ladattavaa Python tiedostoa, jonka joku toinen on kirjoittanut yleiseen käyttöön. Kirjasto voi olla ulkoinen kirjasto, joka on otettava käyttöön erikseen asentamalla tai sisäinen kirjasto, joka tulee Python-tulkin mukana.

Esimerkiksi sovellus tarvitsee **Qt**-käyttöliittymän kirjastoja, ne asennetaan komennolla `pip install PyQt6 `(PyQt5 ei toimi omassasi macis). Ennen kirjastojen asennusta kannattaa päivittää kirjastojen asennusohjelma komennolla `pip install --upgrade pip`.
# Jakelun luominen

Python-sovellus vaatii käyttäjältä Python-tulkin toimiakseen. Jos halutaan tehdä ilman tulkkia toimiva sovellus, luodaan asennuspaketti, joka sisältää Python-linkkikirjaston (dll) ja tarvittavat Python-kirjastot ja -modulit sekä muut sovelluksen käyttämät tiedostot. Asennuspaketin lisäksi voidaan luoda asennusohjelma (installer).

## Jakelu Github-repositoriosta

### Työvaiheet
1. Kloonataan repositorio paikalliselle koneelle
2. Luodaan Python-virtuaaliympäristö
3. Päivitetään `pip` uusimpaan versioon
4. Ladataan tarvittavat ulkoiset kirjastot `pip`-komentojen avulla

# Matkustamisen hiilidioksidipäästöt

Ohjelma laskee ja vertailee edestakaisen matkan CO2-päästöjä Oulusta valittuun pääkaupunkiin lentokoneella ja sähköjunalla. Laskelma tehdään yhdelle matkustajalle ja koko Suomen väestölle (5 652 881 henkilöä).

## Ohjelman toiminta
Käyttäjä valitsee listasta pääkaupungin numeron (1-10). Ohjelma hakee matkan pituudet ja laskee päästöt:
- Lentokone: matka * 0,13 kg
- Sähköjuna: matka * 0,02 kg

Lopuksi ohjelma tulostaa kilometrit sekä päästöt kilogrammoina ja tonneina.

## Luokat

**Destination**
- Tallentaa kaupungin nimen sekä lento- ja junamatkan pituudet.
- Funktiot: `getCity()`, `getFlightKm()`, `getTrainKm()`

**EmissionCalculator**
- Sisältää päästökertoimet ja Suomen väkiluvun.
- Funktiot: `personFlightKg()`, `personTrainKg()`, `finlandFlightTonnes()`, `finlandTrainTonnes()`

## Kuvankaappaus (Oslo)



# Relaatiot
Termiltä relaatio tarkoitetaan kaikkea tietokannan sisäistä rakennetta. Useimmin relattiotermiä kuitenkin käytetään silloin kun puhutaan, miten kaksi taulua kytketään toisiinsa perus-viite-avainpari avulla. Pyrkimyksenä on estää virheellisen tiedon tallentaminen tietokantaan. Perus-viite-avainparin avulla voidaan myös rajoittaa tietojen päivittämistä ja poistamista tietokannasta.

Taulujen välisiä relaatioita on esim. seuraavat:

* Yksi-yhteen -> usein turha, taulut voidaan yhdistää yhdeksi tauluksi
* Yksi-moneen -> tavoite
* Monta-moneen -> puretaan välittävän käsitteen (taulun) avulla kahdeksi yksi-moneen-relaatioksi

![javaw_U9TW08eiTx](https://github.com/Sandrowue/MS-SQLServer-Express-asennus/assets/71585959/87ebb28d-19b1-46c9-acb3-a5961e3d7589)

Yllä olevassa kuvassa on yksi-meneen relaatio `Työntekijä`-taulun j `Liittymä`-taulun välillä. Pallo tarkoittaa nollaa, pysyviiva yhtä ja haarukka monta. Relaation tyyppi luetaan "yhellä työntekijällä on nolla, yksi tai monta liittymää". Kuvassa on standardoitu esitystapa. Useimmat tietokannan hallintajärjestelmät esittävät tämän eri tavalla, esim. SQL Server näyttää relaation muodossa:

![kuva](https://github.com/Sandrowue/MS-SQLServer-Express-asennus/assets/71585959/5bfc501a-1b76-498f-ab21-c208e9fb6f1d)

Yhdistämisen jälkeen

![kuva](https://github.com/Sandrowue/MS-SQLServer-Express-asennus/assets/71585959/be3c62f8-7daf-47e5-8601-e127393cfa05)


Avain kuvaa yhtä ja äärettömän merkillä monta.

## Yksi-yhteen relaatio
Seuraavassa esimerkissä yhdellä työntekijälle on yksi työnimike. Relaatio on sallitty, muut turha, sillä taulut voidaan yhdistää.

![javaw_jaQFZncDGr](https://github.com/Sandrowue/MS-SQLServer-Express-asennus/assets/71585959/042b0a3c-d957-4bb0-a159-8f2f3e331d65)

Yhdistämisen jälkeen tilanne on tämä:

![kuva](https://github.com/Sandrowue/MS-SQLServer-Express-asennus/assets/71585959/3a972e78-0cad-45bb-99c8-24bf6fdd7acf)

## Monta-moneen-relaatio
Monta-moneen relaatiot ovat mahdollisia ja jopa sallittua monissa SQL-toteutuksissa. Hyvä tapa on kuitenkin hankkiutua niistä eroon purkamalla relaatio kahdeksi yksi moneen relaatioksi. Esimerkissä työntekijällä voi olla monta puhelinta, mutta yhtä puhelinta ei voi käyttää useampi henkilö.

![kuva](https://github.com/Sandrowue/MS-SQLServer-Express-asennus/assets/71585959/3653f47c-0b2a-4a5f-a6b6-580adb024338)

Kuvassa on määritelty monta-moneen liitos. Todellisuudessa samaa puhelinnumeroa ei voi kirjoittaa `Liittymä`-tauluun toistamiseen, koska se on oltava taulun perusavaintietona ainutkertainen. Yhtenä ratkaisuna voisi tehdä siten, että perusavain muodostuisi puhelinnumerosta ja työntekijänID:stä. Yleisin ratkaisu on kuitenkin tehdä uusi taulu `Liittymänkäyttäjä`, joka käyttää viiteavaimina sekä `Puhelinnumero`a että `TyöntekijäID`:tä.

![kuva](https://github.com/Sandrowue/MS-SQLServer-Express-asennus/assets/71585959/a1aa0ea6-867a-4016-8869-19b2e92f50f1)

Taulussa tiedot ovat viiteavaimia, jolloin alkuperäisten taulujen perusavainrakennetta ei tarvinnut muuttaa. Jos tauluissa on jo syötettyjä tietoja, perusavainmuutokset eivät yleensä enää onnistu.

## Viite-eheys
Relaatioiden avulla on tarkoitus ylläpitää tietojen oikeellisuutta eli viite-eheyttä (referential integrity) tietokannassa. Perusavain-viiteavain-pari estää sellaisen tiedon käyttämisen viiteavaimena, jota ei löyty perusavaimen taulusta. Tämä on terkeää tietoja syötetttäessä (INSERT). Paivitystä (UPDATE) ja poisoja verten voidaan tehdä lisäasetuksia, joiden avulla perusavaimen muutos tai poisto päivittyy automaattisesti viiteavaimeen.

![kuva](https://github.com/Sandrowue/MS-SQLServer-Express-asennus/assets/71585959/cfdd8b2a-1bc8-4596-b2bc-0c5e1334b8f9)

* `Cascade`: (vyörytys): perusavaimen muutokset vaikuttavat viiteavaimeen
* `No Action`: viiteavain jää ennalleen
* `Restrict`: Jos tietoa on käytetty viiteavaimena, sitä ei voi muuttaa tai poistaa
* `Set Null`: Poistetaan viiteavaimen arvo asettamalla se tyhjäksi
* `Set Default`: Asetetaan viiteavaimen arvoksi sille määritelty oletusarvao

Taulun tietojen pakollisuus vaikuttaa oleellisesti siihen, mitä vaihtoehtoja voi valita.

# Liitosehdot
Relaatiot vaikuttavat tietojen syöttöön, päivittämiseen ja poistamiseen. Vastaavasti tietojen hakemiseen (SELECT) halutaan vaikuttaa määrittelemällä liitosehtoja (JOIN). SQL Server luo liitosehtoja automaattisesti relaatioiden perusteella helpottaen ohjelmoijan työtä. Muissa tietokannan hallintajärjestelmissä näin ei tehdä, vaan ohjelmoija joutuu määrittelemään liitosehdot käsin.

* Sisäliitos (INNER JOIN) -> tulee oletuksena perus-viiteavain-parista
* Ristiliitos (CROSS JOIN) -> ehdot puuttuvat kokonaan, kaikki mahdollist kombinaatiot
* Vasen ulkoliitos (LEFT OUTER JOIN) 
* Oikea ulkoliitos (RIGHT OUTER JOIN)
* Täydellinen ulkoliitos (FULL OUTER JOIN)
* Luonnollinen liitos (NATURAL JOIN)

Liitokset voidaan korvata oikean tulosjoukon (Result set) saamiseksi korvat myös spivilla
WHERE-ehdoilla, muuta liitoksia käyttämällä saadaan parempi suorituskyky.

## Ristiliitos
Jos liitosehdot tai WHERE-ehtoja ei määritellä saadaan ristiliitos, jossa on taulujen rivimäärien tulon verran tietoja.

```sql
-- Liitosehto puuttuu -> CROSS JOIN
SELECT Sukunimi, Etunimi, Puhelinnumero 
FROM Tyontekija, Liittyma;
```

## Sisäliitos
Yleisin tyyppi, haluamme tiedot kaikista työntekijöistä, joille on merkitty puhelinnumero `Liittymä`-tauluun.

```sql
-- Sisäliitos taulujen välillä
SELECT Sukunimi, Etunimi, Puhelinnumero 
FROM Tyontekija INNER JOIN Liittyma ON Tyontekija.TyontekijaID = Liittyma.TyontekijaID;
```

Taulujen määrää voi haluttaessa kasvattaa määrittelemäällä lisää liitosehtoja.

Kolmen taulun rakenne:
```sql
-- Sisäliitos kolmen taulujen välillä
SELECT Sukunimi, Etunimi, Puhelinnumero, Liittymatyyppiteksti 
FROM Tyontekija INNER JOIN Liittyma ON Tyontekija.TyontekijaID = Liittyma.TyontekijaID 
INNER JOIN Liittymatyyppi ON Liittyma.LiittymatyyppiID = Liittymatyyppi.LiittymatyyppiID;
```

## Vasen ja oikea ulkoliitos
Sisäliitos näyttää vain ne rivit, joissa vestinkenttien arvot ovat samat. Jos tarvitaan luettelo kaikista työntekijöistä ja heidän numeroistaan, myös puhelittomista se tehtään seuraavasti:

```sql
-- Vasen ulkoliitos
SELECT Sukunimi, Etunimi, Puhelinnumero 
FROM Tyontekija LEFT JOIN Liittyma ON Tyontekija.TyontekijaID = Liittyma.TyontekijaID
```
SQL Server tukee muotoa `LEFT JOIN`, jolloin `OUTER` sanan voi jättää pois. Koska koodissa `Työntekijä`-taulu on `Liittymä`-taulun vasemmalla pulella, käytetään `LEFT JOIN` -liitosta.

## Luonnollinen liitos
SQL Server ei tue luonnollist liitosta. Joissakin muissa SQL-murteissa (esim. PostgreSQL) se on tuettu. Jos tauluissa on saman nimisiä sarakkeita, niistä tulee automaattisesti sisäliitosta vastaava ehto.

```sql
SELECT Sukunimi, Etunimi, Puhelinnumero
FROM Tyontekija NATURAL JOIN Liittyma
```

Luonnollisen liittymän käyttämistä pidetään yleisesti huonona ohjelmointitapana.
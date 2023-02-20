***

## Projektin tavoite ja tarkoitus:

**Asiakas**: Yritys, joka haluaa myydä tuotteitaan verkossa.
### Tavoitteet:
* Yrityksen brändi-imagon kehittäminen (laadukas ja moderni verkkosivusto).
* Markkina-alueen laajentaminen. 
* Asiakasmäärän lisääminen.
* Asiakaspalautteen kerääminen ja käsittely ja sen seurauksena yrityksen toiminnan kehittäminen.

### Vaatimusmäärittely:

### Ei-toiminnalliset vaatimukset (non functional requirements):
* Sivusto on yhteensopiva kaikenlaisissa mobiililaitteissa sekä web-selaimissa (Chrome, Firefox, Edge, Safari).
* Hyväksyttävä sivuston latausnopeus.
* Verkkosivuston suojaus: suojaus luvattomalta käytöltä, varmuuskopioiden luominen.
* Ihmisten luettavissa olevat URL-osoitteet. (esimerkki: https://online-store/kids/shoes).
* Verkkosivuston saavutettavuus (accessibility).

### **Toiminnalliset vaatimukset (functional requirements):**

**Käyttäjä voi:**
* hakea tuotteita
* lisätä tuotteita ostoskoriin
* tarkastella ostoskoria
* rekisteröityä / kirjautua sisään
* antaa palautetta / ottaa yhteyttä

**Admin voi:**
* lisätä ja poistaa tuotteita
* lisätä ja poistaa käyttäjiä 
* muuttaa tuotteita
* tarkastella ja käsitellä tilauksia
<!--* lähettää mainospostia-->


### Käyttötapaukset:
**Käyttäjä rekisteröi**
1. Käyttäjä siirtyy rekisteröintisivulle.
1. Järjestelmä näyttää lomakkeen, jossa on kentät: nimi, salasana, osoite, puhelin, sähköposti.
1. Käyttäjä täyttää lomakkeen tiedot ja painaa Rekisteröidy-painiketta.
1. Järjestelmä ilmoittaa käyttäjälle rekisteröinnin onnistumisesta

**Käyttäjä lisää tuotteen ostoskoriin.**
1. Käyttäjä siirtyy tuotesivulle.
1. Järjestelmä näyttää tuotekategoriat.
1. Käyttäjä löytää halutun kategorian ja tutkii tuotteet.
1. Käyttäjä valitsee haluamasi tuotteen, klikkaa Lisää ostoskoriin-painiketta.
1. Järjestelmä päivittää ostoskorissa olevien tuotteiden määrän ja ilmoittaa, että tuote on lisätty ostoskoriin.

<!--**Käyttäjä tarkastelee omia tilauksia**
1. Käyttäjä siirtyy rekisteröintisivulle.
1. Järjestelmä näyttää lomakkeen, jossa on kentät: sähköposti, salasana.
1. Käyttäjä täyttää lomakkeen tiedot ja painaa Kirjautua sisään-painiketta.
1. Järjestelmä ilmoittaa käyttäjälle kirjautumisen onnistumisesta.
1. Järjestelmä näyttää käyttäjän ostohistoriaa-->

*** 

**Admin kirjautuminen**
1. Admin siirtyy rekisteröintisivulle.
1. Järjestelmä näyttää lomakkeen, jossa on kentät: sähköposti, salasana.
1. Admin täyttää lomakkeen tiedot ja painaa Kirjautua sisään-painiketta.
1. Järjestelmä ilmoittaa käyttäjälle kirjautumisen onnistumisesta.

<!--**Admin tarkastelee / käsittele tilauksia**
1. _Suoritetaan käyttötapaus adminin kirjautuminen._
1. Järjestelmä näyttää ohjauspaneelin, jossa on kaksi osaa: Asiakashallinta ja Tuotehallinta
1. Admin painaa Asiakashallinta-painiketta. 
1. Järjestelmä näyttää kaikki tilaukset.
1. Admin valitsee tilauksen.
1. Järjestelmä näyttää tilaustiedot: id, päivämäärä, asiakastiedot, tilauksen tila.
1. Admin voi päivittää tilauksen tilan klikkaamalla sen vieressä olevaa painiketta.
1. Järjestelmä näyttää mahdolliset tilat avattavassa valikossa.
1. Admin lisäää tuotetta
1. Suoritetaan käyttötapaus adminin kirjautuminen.
1. Järjestelmä näyttää ohjauspaneelin, jossa on kaksi osaa: Asiakashallinta ja Tuotehallinta
1. Admin painaa Tuotehallinta-painiketta. 
1. Järjestelmä näyttää kaikki tuotteet ja Lisää-painike.
1. Admin painaa ja Lisää-painiketta.
1. Järjestelmä näyttää lomakkeen, jossa on kentät: nimi, kuvaus, kuva, hinta.
1. Admin täyttää lomakkeen tiedot ja painaa Tallenna-painiketta.
1. Järjestelmä ilmoittaa, että tuote on lisätty kaupan inventaarioon.-->

**Admin poistaa tuotteen**
1. _Suoritetaan käyttötapaus adminin kirjautuminen._
1. Järjestelmä näyttää ohjauspaneelin, jossa on kaksi osaa: Asiakashallinta ja Tuotehallinta
1. Admin painaa Tuotehallinta-painiketta. 
1. Järjestelmä näyttää kaikki tuotteet ja Lisää-painike.
1. Admin valitsee tuotteen.
1. Järjestelmä näyttää tuotetiedot: id, nimi, kuvaus, kuva, hinta ja kaksi painiketta: Muokkaa ja Poistaa.
1. Admin painaa Poistaa-painiketta.
1. Järjestelmä kysyä ylläpitäjältä “Oletko varma, että haluat poistaa tuotteen?”
1. Admin painaa OK-painiketta.
1. Järjestelmä ilmoittaa, että tuote on poistettu kaupan inventaariosta.

**Admin muuttaa tuotetta**
1. _Suoritetaan käyttötapaus adminin kirjautuminen._
1. Järjestelmä näyttää ohjauspaneelin, jossa on kaksi osaa: Asiakashallinta ja Tuotehallinta
1. Admin painaa Tuotehallinta-painiketta. 
1. Järjestelmä näyttää kaikki tuotteet ja Lisää-painike.
1. Admin valitsee tuotteen.
1. Järjestelmä näyttää tuotetiedot: id, nimi, kuvaus, kuva, hinta ja kaksi painiketta: Muokkaa ja Poistaa.
1. Admin painaa Muokkaa-painiketta.
1. Järjestelmä antaa ylläpitäjälle syöttää uusia tietoja.
1. Admin syöttää uudet tiedot ja painaa Tallenna-painiketta

### Ohjelmointikielet ja -teknologiat:
* **Frontend**: HTML, CSS/SCSS, JavaScript
* **Backend**: PHP
* **Database**: MySQL
* **IDE**: Visual Studio Code
* **Source**: GitHub
* **Testaus**: PHPUnit
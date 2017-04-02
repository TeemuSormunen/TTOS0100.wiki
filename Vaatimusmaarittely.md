# Vaatimusmäärittely
## Sisällysluettelo
* [Johdatus](https://github.com/TeemuSormunen/TTOS0100/wiki/Vaatimusmaarittely#johdatus)
* [Sidosryhmä](https://github.com/TeemuSormunen/TTOS0100/wiki/Vaatimusmaarittely#sidosrym%C3%A4)
* [Asiakasprofiilit](https://github.com/TeemuSormunen/TTOS0100/wiki/Vaatimusmaarittely#asiakasprofiilit)
* [Asiakastarina](https://github.com/TeemuSormunen/TTOS0100/wiki/Vaatimusmaarittely#asiakastarina)
* [Touchpoint](https://github.com/TeemuSormunen/TTOS0100/wiki/Vaatimusmaarittely#touchpoint)
* [Yleiset käyttötapaukset](https://github.com/TeemuSormunen/TTOS0100/wiki/Vaatimusmaarittely#yleiset-k%C3%A4ytt%C3%B6tapaukset-general-use-cases)
* [Toiminnalliset vaatimukset](https://github.com/TeemuSormunen/TTOS0100/wiki/Vaatimusmaarittely#palveluun-liittyv%C3%A4t-toiminnalliset-vaatimukset-functional-requirements)
* [Ei toiminnalliset vaatimukset](https://github.com/TeemuSormunen/TTOS0100/wiki/Vaatimusmaarittely#palveluun-liittyv%C3%A4t-ei-toiminnalliset-vaatimukset-non-functional-requirements)
* [Mockup](https://github.com/TeemuSormunen/TTOS0100/wiki/Vaatimusmaarittely#palvelu-mockup-prototyyppi)
* [Ominaisuudet](https://github.com/TeemuSormunen/TTOS0100/wiki/Vaatimusmaarittely#t%C3%A4rkeimm%C3%A4t-tunnistetut-ominaisuudet-features)
* [Testitapaukset](https://github.com/TeemuSormunen/TTOS0100/wiki/Vaatimusmaarittely#testitapaukset)


## Johdatus

### Palvelukuvaus
Opinnäytetyön arviointityökalu


### Vaatimusmäärittelytyön tilaaja
Karo Saharinen

### Vaatimusmäärittelyn toimittaja
Teemu Sormunen

## Sidosrymä
![](https://i.imgur.com/Jf3Ohng.png)
## Asiakasprofiilit
[Asiakasprofiilit](Asiakasprofiilit)

## Asiakastarina
Opiskelija löytää opinnäytetyön tilaajan ja keksii aiheen, jonka jälkeen hän laittaa aiheen järjestelmään. Koulutusvastaava arvioi aiheen ja jos hyväksyy sen, niin hän määrää työlle kaksi ohjaajaa. Opiskelija tekee opinnäytetyön. Kun työ on valmis hän lisää sen Järjestelmään, jonka jälkeen se arvioidaan : itsearviointi, vertaisarviointi, tilaaja arviointi, ohjaaja1 arvioi ja ohjaaja2 arvioi. Kun työ on hyväksytty opiskelija voi valimistua

## Asiakaspolku(Customer journey)
![](https://github.com/TeemuSormunen/TTOS0100/raw/master/Asiakaspolku.PNG)

## Touchpoint
![](https://github.com/TeemuSormunen/TTOS0100/blob/master/Touchpoint.png)

## Yleiset käyttötapaukset (General Use Cases)
### UseCase 1
![](https://github.com/TeemuSormunen/TTOS0100/blob/master/UseCase1.png)

### UseCase 2
![](https://github.com/TeemuSormunen/TTOS0100/blob/master/UseCase2.png)
## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ001 | Palveluun kirjaudutaan asio tunnuksilla | Mikä osa-alue | Kuka vastaa | 
| REQ002 | Oppilaan pitää pystyä lisäämään tiedostoja palveluun | Mikä osa-alue | Kuka vastaa | 
| REQ003 | Oppilaan  pitää pystyä määrittämään vertaisarvioija | Mikä osa-alue | Kuka vastaa | 
| REQ004 | Käyttäjä voi syöttää kirjallista palautetta palveluun  | Mikä osa-alue | Kuka vastaa | 
| REQ005 | Jos salasana syötetään väärin 3 kertaa 5min aikana estetään palvelun käyttö kyseisestä IP:osoitteesta muutamaksi tunniksi  | Mikä osa-alue | Kuka vastaa | 
| REQ006 | Oppilas voi poistaa työn palvelusta | Mikä osa-alue | Kuka vastaa | 
| REQ007 |  KV voi asettaa työlle arvioijia | Mikä osa-alue | Kuka vastaa | 
| REQ008 | Palvelu lähettää ilmoituksen ohjaajalle kun hänet on määrätty ohjaajaksi työlle | Mikä osa-alue | Kuka vastaa | 
| REQ009 | Näytölle tulee ilmoitus kun tiedosto on ladattu onnistuneesti palveluun | Mikä osa-alue | Kuka vastaa | 
| REQ010 | Palvelu lähettää opiskelijalle ilmoituksen kun työ on arviotu lopullisesti | Mikä osa-alue | Kuka vastaa | 


## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)

| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| REQ01x | Järjestelmän tulee toimia kaikilla yleisimmillä selaimilla |
| REQ02x | Kielivaihtoehdot suomi ja englanti |
| REQ03x | toimii vähintään 250:n yhtäaikaisen käyttäjän käyttäesssä palvelua |
| REQ04x | UTF-8 tuki |
| REQ05x | Järjestelmä lähettää ilmoituksen arvioille ladatusta työstä |


### Suorituskyky? (Performance)

| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| REQ01x | Arviointi sivun luomisen tulee tapahtua alle 4 sekunnin | Suorituskyky | Kuka vastaa | 
| REQ02x | Palvelu ei saa hidastua useista useista yhtäaikaisista latauksista | Suorituskyky | Kuka vastaa |



### Tietoturva?

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ01x | Vain opinnäytetyöhön määrätyt henkilöt näkevät työn |||
| REQ02x | Yhteyden pitää olla salattu | ||
| REQ03x | Jos järjestelmässä ei tehdä mitään 15min, järjestelmä kijautuu automaattisesti ulos | ||



## Palvelun MockUp-prototyyppi
![](https://github.com/TeemuSormunen/TTOS0100/blob/master/mokki.PNG)
[MockUp](https://www.fluidui.com/editor/live/preview/p_CRJUgBeVr92vmJWkDFJFwhILTHggfuzt.1490736311393)

## Tärkeimmät tunnistetut ominaisuudet (Features)

| Ominaisuus | Prioriteetti | Muuta |
| :-: | :-: | :-: |
| Tiedostojen tallennus | Tärkeä | |
| Arviointi | Tärkeä | |
| Kielivalinta | Tärkeä | |
#

## Testitapaukset
* [Testitapaus 1](https://github.com/TeemuSormunen/TTOS0100/wiki/Testitapaus-1)
* [Testitapaus 2](https://github.com/TeemuSormunen/TTOS0100/wiki/Testitapaus-2)
* [Testitapaus 3](https://github.com/TeemuSormunen/TTOS0100/wiki/Testitapaus-3)
* [Testitapaus 4](https://github.com/TeemuSormunen/TTOS0100/wiki/Testitapaus-4)
* [Testitapaus 5](https://github.com/TeemuSormunen/TTOS0100/wiki/Testitapaus-5)
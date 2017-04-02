Testitapaus ID : Testi0003

    Testitapauksen suunnittelija: Teemu Sormunen
    Testitapauksen hyväksyjä: Teemu Sormunen
    Luontipvm : 2.04.2017

Päivityshistoria

    versio 1 - 2.04.2017 - Teemu Sormunen - testitapaus luotu

Testitapauksen kuvaus

Testataan palvelun käytön estäminen liiaan useasti väärin syötetyn salasanan johdosta

Minkä pohjalta testi on suunniteltu?

    REQ005 	Jos salasana syötetään väärin 3 kertaa 5min aikana estetään palvelun käyttö kyseisestä IP:osoitteesta muutamaksi tunniksi

Alkutilanne (Pre-state):

    

Testiaskeleet (Test Steps)

Askel ja odotettu tulos

    Step1:   Syötetään käyttäjätunnus: Ei pitäisi tapahtua mitään

    Step2:   Syötetään väärä salasana: Ei pitäisi tapahtua mitään

    Step3:   Painetaan kirjaudu nappia: Pitäisi tulla ilmoitus väärästä salasanasta

    Step4:   Toistetaan step1-3 3 kertaa:  Palvelun pitäisi ilmoittaa että palvelun käyttö on estetty kyseisetä IP-osoitteesta X:tunniksi
    

   
Testin lopputilanne (End-State)
Testin "tuomio"/tulos (Pass/Fail Criteria):

    PASS: Palvelun käyttö estetty kyseisestä IP-osoitteesta
    FAIL: Palvelun käyttö jatkuu normaalisti

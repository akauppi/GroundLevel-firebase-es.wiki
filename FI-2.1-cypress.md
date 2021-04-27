Hacklab Helsinki `#web-kehitys` kurssi 21.4.2021 -

# 2. Sovellus (front-end)

# Testaus Cypress:lla

[Cypress](https://docs.cypress.io) on web-sivustojen ja sovellusten testaukseen tehty työväline, josta voisi pitää aivan oman kurssinsa.

Kuten muutenkin tällä kurssilla, aloitetaan käytännöllä!

## Ensimmäinen käynnistys

**Linux ja macOS**:

```
$ npx cypress open
...
```

Tämä komento käynnistää Cypress:n työpöytäsovelluksen, jonka kautta testit ajetaan.

Kiinnitä ohjelma Dockiin (macOS) (ikoni > `Valinnat` > `Pidä Dockissa`), josta voit sen seuraavilla kerroilla käynnistää.

Sulje ohjelma (pääte vapautuu). Avaa se uudelleen ikonista.

<!-- tbd. Miten vastaava tehdään Linuxilla?
-->

**Windows 10**: Käynnistä asentamasi Cypress-ohjelmisto.

## Projektin avaus

Avaa projektin `packages/app`-kansio Cypressissa. Pitäisi näyttää tältä:

![](images/part2/cypress-tests-try-again.png)

Jotain selkeästi puuttuu.

Käytämme Cypress-testien ajoon samaa `npm run dev`-serveriä, jota aikaisemmin käytimme selaimen kanssa.

```
$ npm run dev
...
```

Koeta uudelleen. Nyt pitäisi näyttää tältä:

![](images/part2/cypress-tests.png)

Hyvä!

><img src="images/summer-essentials-icon-set/summer/retina/summer-18@2x.png" width=30 /> *Mitä UI:ssa näkyy? Miten ajaisit tällä testejä? Kokeillaan.*

>*Kokeillaan ajaa testit järjestelmän selaimella. Mitä tapahtuu? Miten tämä eroaa Electronilla ajosta? Milloin käyttäisit tätä?*

<!-- vinkit kurssin pitäjälle:
- selainvalinta (ylh.oik.)
-->

## Cypressin TL;DR

Olisi oikeastaan parasta tutustua Cypressiin syvästi. Tässä on joitain kohtia, jotka kurssin pitäjän mielestä (ja tämän repon käytännön osalta) ovat merkityksellisiä:

- [Key differences](https://docs.cypress.io/guides/overview/key-differences#Architecture)

   >Cypress is executed in the same run loop as your application.

   >Cypress ultimately controls the entire automation process from top to bottom, which puts it in the unique position of being able to understand everything happening in and outside of the browser.

- ...

   >Cypress prevents you from being forced to always 'act like a user' to generate the state of a given situation.     

- ...

   >...it automatically waits for elements to become visible, to become enabled, and to stop being covered.



- [Trade-offs](https://docs.cypress.io/guides/references/trade-offs)

   >...Do not test what does not need testing.

- [Best Practises](https://docs.cypress.io/guides/references/best-practices)

   >write partial tests that drive your application step by step, writing your test and application code at the same time.


## Cypressin ainutlaatuisuus

Web-sivujen testialustoja on ollut paljon.

Cypress eroaa aiemmista siinä, että: 

- testit ajetaan browserin sisällä (voit käyttää sen normaaleja kehitystyökaluja, kuten `debugger` keskellä testiä!)
- testeillä on silti pääsy myös suoraan taustajärjestelmiin (`cy`....); voit jopa ajaa komentoja kehityskoneen käyttöjärjestelmätasolla

Cypress automaattisesti odottaa, kunnes testisi kuvaama tilanne tapahtuisi. Sen ei siis tarvitse *heti* olla voimassa. Riittää, että ennen timeout:ia se on *kertaalleen* voimassa. Tämä yksinkertaistaa selaintestien kirjoittamista suunnattomasti! ☀️


Lisäherkkuina Cypress tarjoaa:

- 🍧 aikamatkailun testin askelten yli - näet, mitä ruudulla milloinkin oli!
- 🍰 kuvat tai videot selaimen sisällöstä! (esim. vain testeistä, jotka eivät menneet läpi)


## Testit

Testit on jaettu `cypress`-alihakemistossa "tarinansa" (user story) mukaan:

```
cypress
├── anonymous           # case, jossa käyttäjällä ei ole tunnusta
│   └── guest.spec.js
├── commands
│   └── index.js
├── joe                 # tunnuksella olevan käyttäjän tekemisiä
│   └── signInAs.spec.js
└── users.js
```

`users.js` ja `commands` sisältävät testien suorittamisen yleisiä työkaluja.

>Huom: Tässä mennään eri nimin kuin Cypressin suosittelemalla tavalla. Heidän oletuksenaan testit ovat `cypress/integration`-hakemistossa ja komennot `cypress/support` alaisuudessa. Nimet voi helposti vaihtaa haluamikseen `cypress.json` -asetustiedostossa.

Testejä voi jatkossa olla enemmän. Ajetaan nyt ne, mitkä löytyvät.

### Joe

- Avaa IDE:en `cypress/joe/signInAs.spec.js`

><img src="images/summer-essentials-icon-set/summer/retina/summer-20@2x.png" width=30 /> *Mitä oletat testikoodin perusteella testattavan?*

- Ajetaan testi

![](images/part2/cypress-joe-test.png)

- Tutustutaan time travel:iin (levitoi hiirellä testirivien päällä)
- ..ja tietyn testin kiinnittämiseen (pin down)


### Anonymous

- Sama `cypress/anonymous/guest.spec.js`:lle.

>Tässä testissä on lisäjännitteenä se, että testattava pala on "web component". Miten se vaikuttaa testikoodiin?


## Kaikkien testien ajo kerralla

Testipohjaisessa kehittämisessä sinulla on auki yksi testi, jota (ja sovelluksen koodia) viilaat.

Kokonaan toinen tapa ajaa testit on ajaa ne kaikki kerralla.

```
$ npm test
```

><img src="images/summer-essentials-icon-set/summer/retina/summer-25@2x.png" width=30 /> *Kokeillaan.*

Tätä tapaa käytetään yleensä CI/CD:ssä tarkistamaan, että "tavara on kunnossa" ennen esim. version toimittamista pilveen. Näin kehittäjän testit ja tuotannon testit nivoutuvat yhteen!



## Cypress:in kanssa varottavaa

- `.then` ("Chainables") ei ole sama kuin EcmaScript Promise, vaikka rajapinta näyttää samalta

   ks. [](...)

   `cy.wrap` toimii välittäjänä näiden kahden maailman välillä (mutta on vähän kömpelö). 
   
   Tällaiset asiat kannattaa laittaa sivuun itse testeistä, omiksi Cypress-"komennoiksi" (kuten `cypress/support/auth.js`).

- Paketointi ei ole ES-moduulimainen

   Kaikki toimii `cy.jotain` -tyylisesti. Tämä tuntuu vähän oudolta, jos on ennättänyt tottua ES-modulimaiseen käytäntöön.
  

## Testipohjaisen kehityksen filosofiaa 🧙‍♂️

Testipohjainen kehitys tarkoittaa mm. sitä, että:

- ajattelet testit ensin - mitä ohjelman tulisi tehdä?
- kirjoitat testit ensin
- aja testi ennen kuin se edes toimii
- tee koodimuutokset niin, että testi toimii

Tämä on oikeastaan *leikki!*

Testipohjaisen kehityksen etuja on aika paljon (käsin testattavaan verrattuna):

- koodi tulee mietittyä pienemmissä paloissa
- on helpompi huomata, jos jotain meni rikki (= vähentää stressiä!)
- asioista on helpompi keskustella pomon/tiimin/asiakkaan kanssa (= parantaa kommunikaatiota!)

Tässä mennään kokemuspohjaisille alueille. Jos et ole aiemmin kokeillut testipohjaista kehitystä, Cypress tarjoaa siihen upeat välineet.

<!-- #whisper
Testipohjainen kehitys vaatii, että testit ovat nopeita suorittaa. Testauksen tarkoitus on *nopeuttaa* kehitystä. Jos huomaat, että ne hidastavat kehitystäsi, teet ehkä jotain väärin... 
-->

### Mitä tulee testata?

Kaikkea ei tarvitse testata.

Jos jokin menee rikki, ja se "sattuu", sille olisi kannattanut olla testi!

Mitään ei kannata testata *kahdesti*. Eli tee toisistaan riippumattomia testejä.

### Mistä tietää, että testaa oikein?

Työt tulee tehdyksi. Testit nopeuttavat etenemistäsi - eivät hidasta sitä.


---

<p align=right>Seuraavaksi: <a href="FI-2.2-lighthouse">Lighthouse</a></p>


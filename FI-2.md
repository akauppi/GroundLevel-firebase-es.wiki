Hacklab Helsinki `#web-kehitys` kurssi 21.4.2021 -

# 2. Sovellus (front-end)

![](images/wikimedia/640px-PabloRey_Campo_policronico_56_Bcn_2000.jpg)

<p align="right"><small>Kuva: <a href="https://commons.wikimedia.org/wiki/Main_Page">Wikimedia Commons</a>, CC BY-AS 4.0</small></p>

Tällä kurssikerralla:

- pyöritään hakemistossa `packages/app`
- tutustutaan Vue.js 3 -alustaan
- tutustutaan selainpuolen  routtaukseen ("client-side routing") ja sen toteutukseen Vue Router -kirjastolla

Jos aika riittää:

- käynnistetään Cypress ja ajetaan sen testit

## Aloitus ja ihmettely

Ensin juuritasolla:

```
$ git pull
$ npm install
```

Sitten frontin hakemistossa:

```
$ cd packages/app
$ npm install
```

Katsotaan hakemiston sisältöä hetki IDE:ssä:

![](images/part2/ide-app-folder.png)

><img src="images/summer-essentials-icon-set/summer/retina/summer-20@2x.png" width=40 /> *Käydään läpi tämän tason tiedostot / hakemistot*


**`package.json`**

Aina node-moduuleilla on parasta vilkaista `package.json` ensin. Mitä riippuvuuksia, mitä komentoja, `files` ja `exports` -kentät.

**`App`**

sisältää päätason Vue-komponentin ja sovelluksessa kaikkialla näkyvät osaset (esim. login)

**`pages`**

sisältää eri tilanteissa näkyvän sisällön. Vue Routing määrittää, mikä näistä on näytöllä.

**`data`**

sisältää Firestore -tietokannan sitomisen Vue:n (tai kulloisenkin UI-alustan) reaktiivisiksi muuttujiksi.

**`firebase`, `tools`**

tarpeellisia työkaluja, jotta kokonaisuus pysyisi pystyssä.

**`app.js` etc.**

Juuritasolla on aplikaation käyntiin laittamiseksi tarvittavia tiedostoja: `app.js`, `router.js`, `user.js`. Ne eivät sisällä kovin sovelluskeskeistä asiaa, vaan se on Vue-komponenteissa.


## Vue-komponentit

Hakemistossa `App` (päätaso) ja `pages` (sovelluksen sisältö) on Vue-komponentit, jotka määräävät mitä sovellus tekee ja miltä se näyttää. 

*Pidetään UI ja IDE rinnakkain auki.*

*Katsotaan esim. ylävasemman ("YOUR LOGO HERE!") elementin sisältöä selaimessa (oikea klikki > `Tarkista`).

![](images/part2/ui-top-left.png)

*Etsitään tuo lähdekoodista*

*Käydään komponentti läpi*

- Vue-komponentit käsittävät HTML:n (`template`), CSS:n `style` ja ohjelmapuolen `script`.

  - style:t ovat yleensä `scoped`, eli eivät vuoda toisiin komponentteihin. Tämä lyhentää myös niiden määrittelyä.
  - osiot voivat olla missä vain järjestyksessä mutta template-style-script on usein käytetty
  - komponentin skriptin lopussa on `export default { ... }`, jonka kentät ovat määrämuotoisia

![](images/part2/app-logo-src.png)

Tämä on yksinkertainen komponentti. 

Katsotaan toista.

*Valitse yksi kerrallaan ja käydään läpi:*

- yläoikean käyttäjän nimen näyttävä komponentti (jos olet kirjautuneena)
- `pages/Home/index.vue` eli alkunäyttö

>Näillä kierroksilla luodaan huomiota esim. `v-if` ja `v-for` -rakenteisiin, eli siihen, miten Vue näkyy lähdekoodissa.

<!-- -->

>Samoin huomiota koodin reaktiivisuuteen (esim. `Home/index.vue`, joka käyttää `activeProjects` -funktiota näyttääkseen ne projektit, jotka ruudulla näkyvät.
>
>- mistä projektit tulevat?
>- miten ne muokataan lennossa Firebase:n client:sta Vue:n `Ref`:ksi
>
>

*Mikä on `Ref`? (jos luet tätä yksikseen, katso Vue.js 3 API Reference > [https://v3.vuejs.org/api/refs-api.html](Refs)*

Reaktiivinen ohjelmointi sallii muuttuvan tiedon esittämisen deklaratiivisena. Kyse on samasta asiasta kuin taulukkolaskentaohjelmissa. Voidaan viitata soluun ja solu ei tiedä, moniko siihen viittaa. Kun solun arvo muuttuu, viittaukset muuttuvat automaattisesti - ilman erityistä ohjelmointia.

>Käytännössä tässä kohdin siis "vain" sukelletaan pitkin koodia ja katsotaan sen eri nurkkia kuin koralliriuttaa.
>
>Pedagogisena puolena on opettaa Vue.js 3 näyttämällä sitä käytännössä.

Voit myös:

- avata emulaattorin UI:n (`localhost:4000`) ja näyttää, miltä tiedot siellä näyttävät.
- näyttää `local/docs.js`, josta näytöllä näkyvät alkutiedot löytyvät.




<!-- pois?
**`package.json`**

Katsotaan, mitä se on syönyt. Sisältää skriptit:

- `dev`
- `test`
- `lint`
- `build`

Hakee (on hakenut) riippuvuudet:

- `@firebase/app|auth|firestore|...`
- `aside-keys`
- `vue`
- `vue-router`

On linkattu käyttämään seuraavia hakemistoja ja kehitystyökaluja (`devDependencies`):

- `../backend`
- `../../tools/firebase-prime`
- `../../tools`
- `concurrently`
- `cypress`
- `eslint`
- `vite`

Tämä antaa jo näkemyksen siihen, miten kyseinen node-projekti on rakennettu ja mitä sillä "voi tehdä".

*On suositeltavaa kerätä tietyn hakemiston komennot yhteen paikkaan, tässä `package.json`. Näin itselläkin pysyy paremmin järki päässä!

**`README.md`**

README kertoo, mitä projektin kehittäjän mielestä sinun (tai hänen itsensä) on hyvä tietää kyseisestä alihakemistosta.

Luetaan se läpi. 

Hyvä `README` on ytimekäs mutta luettava.

><img src="images/summer-essentials-icon-set/summer/retina/summer-16@2x.png" width=40 /> *Onko kaikilla sopiva Markdown -editori käytössään?*

---

Katsotaan README:tä ensin sen rakenteen kannalta:

- Requirements
- Getting started
- (Two development workflows)
- (Tuning Security Rules)
- (Linting)

Alussa kerrotaan, mitä työkaluja pitää olla ja pyritään nopeasti liikkeelle. Keskivaiheessa annetaan tarkempia ohjeita (niiden sisällöllä ei nyt ole väliä).

- Introducing Cypress
- Testing
- Give feedback!
- Contribution

On *taito* dokumentoida lyhyesti.

Dokumentoimatta jättäminen taas tuhlaa aikaa - joku joutuu etsimään asiat lähdekoodista.

Kyse on siis tavallaan *mukavuuden optimoinnista*, keskipitkän aikavälin yli. 😜

---

**`CHANGELOG.md`**

- Mitä viimeksi on muuttunut?

Tässä yhteydessä voisi vilkaista myös [GitHub Issues](https://github.com/akauppi/GroundLevel-firebase-es/issues).


## Varsinainen lähdekoodi

![](images/part2/ide-src-folder.png)

Ydin tuntuu helposti hukkuvan tuolle keskelle.

`src`-hakemistossa on itse *sovelluksen* lähdekoodi.

Tämä on siis *se juttu*, jossa päätät, miltä sovellus näyttää ja mitä se tekee.

Käynnistetään sovellus ja pidetään samalla sen lähdekoodi saatavilla. Tehdään joitain muutoksia.

```
$ npm run dev
...
[init] Creating users...
[init] Creating... { uid: 'dev', displayName: 'Just Me' }
[init] 
[init]   vite v2.2.1 dev server running at:
[init] 
[init]   > Local:    http://localhost:3000/
[init]   > Network:  http://192.168.1.62:3000/
[init] 
[init]   ready in 342ms.
[init] 
```

>Huomaa, että käynnistyskomentomme loi yhden käyttäjän. Se myös tuuppasi Firestore:en pohjatiedot. Nämä ovat `local`-hakemistossa ja niitä voi muokata mieleisikseen. Ne vaikuttavat vain kehityskokemukseen - eivät testeihin tai pilvessä operoitavaan sovellukseen.

Katsotaan samalla tavalla tämän `src`-haaran sisältö, kauttaaltaan (napsi kaikki puuhaarat auki):

![](images/part2/ide-src-folder-all.png)

><img src="images/summer-essentials-icon-set/essentials/retina/essentials-08@2x.png" width=40 /> Nyt pysähdytään. 
>
>Mitä huomaat tuosta listasta ihan päältä?

<_!-- Vue-tiedostot
Juuren /tools, /firebase ja /data -hakemistot
--_>

Tämän kuvan voisi vaikka printata paperille. Sen verran olennainen se kurssille on.

Repon tekijä on pyrkinyt jakamaan koodin loogisiin kokonaisuuksiin. Ei liian isoihin, ei liian pieniin. 

>Nämä ovat vain hänen käytäntöjään, eivät esim. Vue.js:ään liittyviä. 

Havaintoja:

- Osa tiedostoista on `.vue` -päätteisiä. Ne sisältävät käyttöliittymäkomponentin.

><img src="images/summer-essentials-icon-set/summer/retina/summer-20@2x.png" width=40 />Katsotaas yhtä. Mikä niistä avataan?

>Katsotaan selaimesta ([http://localhost:3000?user=dev](http://localhost:3000?user=dev)) sovellusta. Löydätkö kyseisen komponentin?

>Muuta IDE:ssä komponentin lähdekoodia jotenkin. Mitä selaimessa tapahtuu?

Osa lähdekoodista on `.js`-tiedostoja. Nämä ovat apuvälineitä Vue-komponenteille.

Katsotaan niistä kolmea tarkemmin.

### `data/activeProjects.js`

Data-hakemiston tiedostot ovat silta sovelluksen ja Firestore-datasäilön välillä.

```
const [mapRef,unsub] = collRef( collection(db, 'projects/'), where('members', 'array-contains', uid), {
  conv: (v) => v.removed ? null : v    // filter out removed already at the porch
});
}
```

Tämä aloittaa Firestore:n `projects`-kokoelman seuraamisen, niiltä osin (`"where"`) kuin `members`-taulukosta löytyy kyseisen käyttäjän käyttäjätunnus (`uid`).

Tämä koodi on olemassa siksi, ettei sitä tarvitsisi käydä katsomassa. :) Vue.js (ja vastaavat fronttialustat) sisältävät *reaktiiviset* muuttujat. Tämä koodi näyttää kyseisen tietokantahaun sellaisena.

Katsotaan asiaa käytön kannalta.

![](images/part2/ide-find-usage.png)

![](images/part2/ide-find-usage-found.png)

```
const [projectsRef, unsub] = activeProjects(uid);   // start following this user's projects

const projectsSortedRef = computed( () => {
  const arr = Array.from(projectsRef.value);    // [<project-id>, {..projectsC doc}]
  return sort(arr);
})
```

>Vue.js:n `Ref`

Vue.js:n `computed` kutsutaan Firestore:sta tilatun tiedon muuttuessa.

Ref:n käytössä pitää muistaa `.value` (paitsi jos ollaan `.vue`-tiedoston HTML-puolella).

Mitä tuolla nyt sitten kulkee? 🥸

><img src="images/summer-essentials-icon-set/summer/retina/summer-25@2x.png" width=40 />
>
>Lisää rivi, jolla näet `projectsRef.value`:n sen muuttuessa.
>
>```
>console.log("!!!", { projekti: projectsRef.value })
>```

Mihin `projectsSortedRef` sitten menee?

```
<template v-if="projectsSorted">
  <div>
    YOU ARE AT HOME 🏯
  </div>

  <!_-- New button + visited projects (latest first) --_>
  <div class="flex-container">
    <NewTile />
    <ProjectTile v-for="[id,projectD] in projectsSorted" :key="id" :title="projectD.title" :projectId="id" />
  </div>
</template>
```

`v-if` on Vue.js:n `template`-osan tapa sanoa "jos jotain, niin pidetään tämä mukana [DOM:ssa]". 

>Käytännössä tässä sitä käytetään latauksen odotteluun. Firestore ei tuuppaa tietojaan selaimelle ihan heti. Ennen kuin sieltä on kuultu, `projectsRef` arvo on `null` (ja niin on `projectsSorted`:nkin.

`v-for="[id,projectD] in projectsSorted"` "luuppaa" projektit läpi, luoden kullekin niistä `ProjectTile`-elementin.

>Olennaista, että näillä on `:key` määriteltynä. Miksi?

`:title` ja `:projectId` *sitovat* (bind) saamansa arvot elementin (`ProjectTile`) properteihin eli "propseihin".

Lopputuloksena siis näemme... <font size=5>🙈</font>
-->

<!--

![](images/part2/sorted-projects-in-browser.png)

---

><img src="images/summer-essentials-icon-set/summer/retina/summer-16@2x.png" width=40 />
>
>Tehdään emulaattoriin yksi projekti lisää!

---
-->

Olemme nyt tutustuneet Vue.js -komponenttiin käytännössä ja reaktiiviseen tiedon kulkuun tietokannasta selaimeen.

Koko web-sovellus on kokoelma tällaisia komponentteja, alkaen itse aplikaatiosta (`src/App/index.vue`).

<!--
Seuraavaksi katsotaan kahta erityistä JavaScript-tiedostoa, jotka löytyvät tavalla tai toisella jokaisesta "single page app" (SPA) -sovelluksesta. 


### `app.js`

Tämä on sovelluksen päätaso.

>Katsotaan läpi, mitä se on syönyt.

```
// Initialize Vue App
//
const app = createApp(App);
```

```
app.use(router);    // needed for any use of the 'router'
```

```
app.mount('#app');
```

Tiedostossa ei ole juurikaan sovelluskohtaista asiaa. Ne on suosiolla jätetty Vue-komponentteihin (alkaen `App`:sta).


### `router.js`

Client side routing vaatii ihan oman alustuksensa.
-->

---

*Paljon aikaisemmin, kun serverit lähettivät selaimelle sivuja, ne olivat vastuussa myös noiden sivujen osoitteista. Olet nähnyt näitä osoitteita selaimen osoitepalkissa. Joka sivu ladattiin uudelleen, mutta koska ne olivat kevyitä ja Internet ei ollut vielä kovin vanha, tämä kaikki oli mahdollista.

Sittemmin Internet kasvoi, ja käyttäjät halusivat muutakin kuin taulukoita täytettäväkseen ja `Submit`-nappi painettavakseen. Tieto alkoi kulkea Ajax:na serverin ja selaimen välillä silloinkin, kun käyttäjä ei tehnyt kerrassaan mitään.

Käyttäjät pitivät tästä. Lopputulemana se, mikä ennen oli "sivusto" olikin muuttunut "sovellukseksi". Sovellus osasi käynnistää itsensä nopeasti ja ladata lisää ominaisuuksia matkan varrella, jos niille oli tarvis. Serveri ei kuitenkaan enää määrännyt osoitepalkissa näkyvistä reiteistä. Selain teki nyt sen.*

---

Jotain tuollaista...

Katsotaan, mitä reittejä (route) esimerkkisovellus tuntee. 

Paina yhtä projektilaatikkoa.

Selaimen osoitekenttään tulee jotain sellaista kuin:

```
http://localhost:3000/projects/1
```

Todellisuudessa `1` tilalla olisi jokin Firestore:sta löytyvä projektin tunnus, kuten `0dyE0HDZvi1L5DpcXjv2`. Nyt `1` tulee meidän kehityksen pohjadatasta (`local/docs.js`).

Kun *vanhassa mallissa* tämä olisi tarkoittanut uuden sivun lataamista (ja välkähdystä, kun se rendataan selaimessa näkyviin), nyt siirtymä on huomaamaton. Mitään siihen liittyvää tietoa ei kulje palvelimen (hosting) ja selaimen välillä. Tietokannan ja selaimen välillä tietoa voi sen sijaan siirtyä - tai sitten ei.

#### Reittien suunnittelu!

><img src="images/summer-essentials-icon-set/summer/retina/summer-12@2x.png" width=40 />
>
>Miksi reittien suunnittelu on tärkeää myös SPA-sovelluksissa?

<!--
V: - mahdollisuus linkata niihin suoraan; 
		tallettaa kirjanmerkeiksi tai jakaa muille
	- pääsyn hallinta
-->

#### Se kooditiedosto

VAROITUS!

Vue Router -koodi on aika kryptistä. Riittää, kun ymmärtää siitä suurimman osan ja osaa lisätä uusia reittejä / muuttaa niitä, tarpeen tullen.


## Valmis!

Tämä riittää lähdekoodiin tutustumiselle. Loput tiedostot toistavat samoja rakenteita, mitä tässä kävimme läpi.

Seuraavaksi katsomme:

- Cypress -käyttöliittymätestaus
- Sovelluksen rakentaminen Vite:lla

Näin saame aikaan paketin (ryhmän ES-moduleita), jotka voidaan antaa `app-deploy-ops` -sisarprojektille vietäväksi tuotantoon ja siellä seurattavaksi.

Mikäli haluat kehittää omaa sovellustasi, voit aloittaa sen tältä pohjalta. Kurssin jatkokerrat käsittelevät sitä, miten sovellus pakataan tuotantokäyttöön ja miten veppisovellusta seurataan (ja parannetaan) sen ollessa "kentällä". 

## Lisäaineistoa

- [Basics of Composition API](https://v3.vuejs.org/guide/composition-api-introduction.html#basics-of-composition-api) (Vue.js docs)

---

<p align=right>Seuraavaksi: <a href="FI-2.1-cypress.md">2.1 Cypress-käyttöliittymätestaus</a></p>

Hacklab Helsinki `#web-kehitys` kurssi 21.4.2021 -

# 2. Sovellus (front-end)

![](images/wikimedia/640px-PabloRey_Campo_policronico_56_Bcn_2000.jpg)

<p align="right"><small>Kuva: <a href="https://commons.wikimedia.org/wiki/Main_Page">Wikimedia Commons</a>, CC BY-AS 4.0</small></p>

Tällä kurssikerralla:

- pyöritään hakemistossa `packages/app`
- tutustutaan Vue.js 3 -alustaan (web framework)
- tutustutaan "routtaukseen" (client side routing) ja sen toteutukseen Vue Router -kirjastolla

Jos aika riittää:

- käynnistetään Cypress ja ajetaan sen testit

## Aloitus ja ihmettely

```
$ cd packages/app
$ git pull
$ npm install
```

Katsotaan hakemiston sisältöä hetki IDE:ssä:

![](images/part2/ide-app-folder.png)

><img src="images/summer-essentials-icon-set/summer/retina/summer-20@2x.png" width=40 /> *Käydään läpi tämän tason tiedostot / hakemistot*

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

Hyvä `README` on ytimekäs mutta luettava. Kannattaa pyrkiä toistamaan tiettyä perusrakennetta omassa (yrityksensä?) työssä. Tämä rakenne on syntynyt n. 10 vuoden työn aikana.


><img src="images/summer-essentials-icon-set/summer/retina/summer-16@2x.png" width=40 /> *Onko kaikilla sopiva Markdown -editori käytössään?*

---

Katsotaan README:tä ensin sen rakenteen kannalta:

- Requirements
- Getting started
- (Two development workflows)
- (Tuning Security Rules)
- (Linting)

Alussa kerrotaan, mitä työkaluja pitää olla ja pyritään nopeasti liikkeelle. Keskivaiheessa annetaan tarkempia ohjeita (niiden sisällöllä ei nyt ole väliä).

Kehittäjä on valinnut jakaa README:n useampaan osaan. Jatketaan `README.2-tests.md`:llä, avaamalla se.

- Introducing Cypress
- Testing

Ja vielä kolmas: `README.3-forward.md`.

- Give feedback!
- Contribution

Tämä näemmä "sulkee kannet". Lopussa voi myös olla "References", jossa annetaan lisävinkkejä tausta-aineistoista.

On *taito* dokumentoida lyhyesti.

Dokumentoimatta jättäminen taas tuhlaa aikaa - joku joutuu etsimään asiat lähdekoodista.

Kyse on siis tavallaan *mukavuuden optimoinnista*, keskipitkän aikavälin yli. 😜

---

**`CHANGELOG.md`**

- Mitä viimeksi on muuttunut?

**`KNOWN.md`**

- Onko jotain tiedossa olevia vikoja?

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

<!-- Vue-tiedostot
Juuren /tools, /firebase ja /data -hakemistot
-->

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

  <!-- New button + visited projects (latest first) -->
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

<!--

![](images/part2/sorted-projects-in-browser.png)
-->

---

><img src="images/summer-essentials-icon-set/summer/retina/summer-16@2x.png" width=40 />
>
>Tehdään emulaattoriin yksi projekti lisää!

---

Olemme nyt tutustuneet Vue.js -komponenttiin käytännössä ja reaktiiviseen tiedon kulkuun tietokannasta selaimeen.

Koko web-sovellus on kokoelma tällaisia komponentteja, alkaen itse aplikaatiosta (`src/App/index.vue`).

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
http://localhost:3012/projects/0dyE0HDZvi1L5DpcXjv2
```

Hmm..

Kyseessä on Firestore:sta löytyvä projektin tunnus. Ei sillä niin väliä. Olennaisempaa on, että olemme nyt *osoitteessa* `projects/0dyE0HDZvi1L5DpcXjv2`.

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

>katsotaan koodia IDE:llä


## Valmis!

Tämä riittää lähdekoodiin tutustumiselle. Loput tiedostot toistavat samoja rakenteita, mitä tässä kävimme läpi.

Seuraavaksi katsomme:

- Cypress -käyttöliittymätestaus
- Sovelluksen rakentaminen Vite:lla

Näin saame aikaan paketin (ryhmän ES-moduleita), jotka voidaan antaa `app-deploy-ops` -sisarprojektille vietäväksi tuotantoon ja siellä seurattavaksi.

Mikäli haluat kehittää omaa sovellustasi, voit aloittaa sen tältä pohjalta. Kurssin jatkokerrat käsittelevät sitä, miten sovellus pakataan tuotantokäyttöön ja miten veppisovellusta seurataan (ja parannetaan) sen ollessa "kentällä". 


---

<p align=right>Seuraavaksi: <a href="FI-2.1-cypress">2.1 Cypress-käyttöliittymätestaus</a></p>


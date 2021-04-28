Hacklab Helsinki `#web-kehitys` kurssi 21.4.2021 -

# 1. 0:sta täyteen vauhtiin!

![](images/part1/lego-dragster.jpg)

<small>Kuva: [LEGO](https://www.lego.com/fi-fi/product/dragster-42103)</small>


Tällä kurssikerralla:

- kloonaamme kurssin GitHub repon omalle koneelle
- laitamme repon työkuntoon
- toimitamme sovelluksen pilveen, omalle Firebase-tilille

Lisäksi tutustumme Firestore:n toimintamalliin lukemalla projektin pääsynhallintatiedostoa (Security Rules). Näin ero perinteiseen REST API client/server -malliin selvinnee.

Katsotaan vähän myös datamallia, koska sen hahmottelu on oman projektinkin alussa usein tärkeintä. Loput on sitten "vain koodaamista".


## Git-kloonaus

>Jos `git` ei vielä ole tuttu, ei haittaa. Kurssilla annamme tarvittavat komennot copy-paste -valmiina.
>
> On kuitenkin hyvä tietää git:stä enemmän. Verkosta löytyy tähän materiaalia, esim. [Pro Git käännöksenä](https://yunwuxin1.gitbooks.io/git/content/fi/1a70f50bb29503a64dcd8efc8f995e3a/e5a0af4a1981ce1eff59c8758587cff3.html)

Luo ensin sopiva hakemistorakenne ohjelmistokehityksesi pohjaksi. Kurssin pitäjä käyttää seuraavaa:

```
~
\-- Git      # omat projektit
\-- Source   # toisten projektit
\-- Temp     # väliaikaiset kokeilut
```

Kun tiedät, mihin [GroundLevel](https://github.com/akauppi/GroundLevel-firebase-es) -repon haluat kloonata, tee siinä hakemistossa:

```
$ git clone https://github.com/akauppi/GroundLevel-firebase-es.git
...
$ cd GroundLevel-firebase-es
```

>Voit toki nimetä hakemiston joksikin toiseksi. Voit myös tehdä reposta oman "forkin" GitHub:ssa mutta emme tee sitä osana kurssia.

Nyt ollaan projektin päätasolla. Katsotaanpa vähän ympärille.

><img src="images/summer-essentials-icon-set/summer/retina/summer-18@2x.png" width=40 /> *Käydään läpi hakemistorakennetta kurssin aikana.*


## Ylätason riippuvuuksien haku

```
$ npm install
```

Tämä hakee mm. Firebase JS SDK -kirjaston projektin ylätasolle. Alemmat tasot käyttävät lisäksi omia riippuvuuksiaan, jotka ovat niille paikallisia.

Näin päästään tilanteeseen, jossa:

- yhteisten työkalujen versio on mainittu yhdessä paikassa
- alapaketit ovat melko itsenäisiä omien työkalujensa suhteen


## Projektin aktivointi

>Jos et vielä ole tehnyt komentoa `npx firebase-tools login`, tee se nyt.

```
$ npm run activate
```

Tämä komento yhdistää paikallisen hakemistosi tiettyyn Firebase-projektiin.

>Tarkemmat ohjeet ovat projektin [README](https://github.com/akauppi/GroundLevel-firebase-es/blob/master/README.md)-tiedostossa.


## Käännetään ja "deployataan" backend

Firebasesta löytyy paljon eri työkaluja:

<img src="images/part1/firebase-console-sidebar.svg" width=150 />

*Kuva 1. Firebase-konsolista löytyvät työkalut<sub>[source](https://docs.google.com/drawings/d/1ZYq6zYW9a5ttnM7RjI7CblQd07zEpY6F8asPNE5H858)</sub>*

🟢 Vihreällä merkityt ovat käytössä.

🟡 Keltaisella merkittyjä on tarkoitus käyttää (repo kesken).

Tyhjällä ympyrällä merkittyjä voit käyttää omassa sovelluksessasi.

Punaisella merkityt eivät kuulu web-alustalle (iOS tai Android), tai vaativat Google Analyticsin, jota emme halua pakottaa mukaan.

Keltaisella yliviivattu `Crashlytics` olisi hyvä myös web:ssä, mutta Firebase ei toistaiseksi ole tuonut sitä web-sovelluksille.

Käytössämme on siis huomattavasti pienempi setti kuin Firebase:n koko tarjoama. Tämä johtuu kuitenkin lähinnä siitä, että montaa asiaa ei web-sovelluksilla tarvita, ne kun päivitetään suoraan "webbiin" ja kaikilla käyttäjillä on aina uusin (tai miltei uusin) versio laitteellaan.


### Asiaan!

```
$ cd packages/backend
$ npm install
```

Taustajärjestelmät eivät vaadi lainkaan kääntämistä. Ne voidaan deploy:ta (hmm.. toimittaa) suoraan Firebase-pilviprojektiisi.

Oletko valmis? 😀

```
$ npm run deploy
...
=== Deploying to 'groundlevel-160221'...

i  deploying firestore, functions
i  firestore: reading indexes from ./firestore.indexes.json...
i  cloud.firestore: checking ./firestore.rules for compilation errors...
⚠  [W] 110:16 - Unused function: isMember.
⚠  [W] 112:11 - Invalid variable name: request.
⚠  [W] 115:16 - Unused function: isRemoved.
⚠  [W] 116:29 - Invalid variable name: resource.
✔  cloud.firestore: rules file ./firestore.rules compiled successfully
i  functions: ensuring required API cloudfunctions.googleapis.com is enabled...
i  functions: ensuring required API cloudbuild.googleapis.com is enabled...
✔  functions: required API cloudbuild.googleapis.com is enabled
✔  functions: required API cloudfunctions.googleapis.com is enabled
i  functions: preparing ./functions directory for uploading...
i  functions: packaged ./functions (39.37 KB) for uploading
✔  firestore: deployed indexes in ./firestore.indexes.json successfully
i  firestore: uploading rules ./firestore.rules...
✔  functions: ./functions folder uploaded successfully
✔  firestore: released rules ./firestore.rules to cloud.firestore
i  functions: updating Node.js 14 (Beta) function userInfoShadow_2(europe-west6)...
i  functions: updating Node.js 14 (Beta) function logs_v1(europe-west6)...
✔  functions[userInfoShadow_2(europe-west6)]: Successful update operation. 
✔  functions[logs_v1(europe-west6)]: Successful update operation. 

✔  Deploy complete!

Project Console: https://console.firebase.google.com/project/groundlevel-160221/overview
```

### Blaze vs. Spark

Cloud Function:eiden ajaminen pilvessä vaatii "Blaze"-tason. Jos haluat pysytellä (ilmaisella) "Spark"-tasolla, tee projektiin pieni muutos:

```
# tiedostossa packages/backend/package.json

- "deploy": "npx firebase-tools deploy --only functions,firestore",
+ "deploy": "npx firebase-tools deploy --only firestore",
```

Poistat siis `functions` deploymentin. 

Esimerkkisovellus käyttää Cloud Function:ia käyttäjätietojen siirtämiseen yhdestä tietotaulusta toiseen, taustalla. Tämän voi jättää tekemättä (ja se taitaa olla tällä hetkellä rikki, joka tapauksessa... 🚨🪤).

Voit edelleen tehdä *paikallisesti* Cloud Function:eilla tehtäviä ja tutustua niihin. Ainoastaan niiden pilveen vienti vaatii projektin noston Blaze-tasolle. Mitään muuta hyötyä Blaze-tasosta ei sovelluksen alkuvaiheessa ole.

>Tarvitset Blaze-tasoa vasta, jos Spark-tason ilmaisrajat tulevat vastaan. ks. [Firebase Pricing plans](https://firebase.google.com/pricing)

---

### Vilkaisu Firebase-konsoliin

><img src="images/summer-essentials-icon-set/summer/retina/summer-18@2x.png" width=40 /> *Katsotaan, mitä muutoksia taustajärjestelmien tuuppaus pilveen on tehnyt projektiisi.*

[Firebase Console](https://console.firebase.google.com) > valitse projekti

Katsotaan osiot:

- Authentication
- Firestore
- Hosting
- Functions

Hosting (front-end) ei ole vielä tässä vaiheessa toimitettu verkkoon. Teemme sen seuraavaksi.

Firestore:n sääntöihin (Security Rules) palaamme myöhemmin tänään. Laitetaan ensin myös "frontti" pilveen.


---

<p align=right>Seuraavaksi: <a href="FI-1.1-frontti">1.1 Frontti pilveen</a></p>

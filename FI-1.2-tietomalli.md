Hacklab Helsinki `#web-kehitys` kurssi 21.4.2021 -


# 1. 0:sta täyteen vauhtiin!
 
## Cloud Firestore

![](images/part1/REST-vs-Firebase.png)

*Kuva 2. Perinteinen client/server vs. Firebase*

Firebase-sovellusten pääsynhallinta perustuu standardeihin, mutta samalla eroaa ratkaisevasti muista markkinoilla olevista ratkaisuista.

*Kuva 2 voi olla monilta osin virheellinen.* Se pyrkii näyttämään, miten perinteisessä ratkaisussa tietoon (database) ollaan yhteydessä jonkin taustajärjestelmän (back-end) kautta. Tämä tarkoittaa osin lisäkoodausta, koska esim. se, kenellä on pääsy mihinkin dataan, toteutetaan tuossa back-endissä.

>🧐 Miksi pääsyn hallinta pitää toteuttaa juuri back-endissä?

Firebase:ssa taas tietokanta *ja* pääsyn hallinta on yhdistetty. 


### Dokumenttitietokanta

Avataan IDE ja katsotaan, miltä Firestore:n dokumentit näyttävät.

Avaa [`packages/backend/test-rules/docs.cjs`](https://github.com/akauppi/GroundLevel-firebase-es/blob/master/packages/backend/test-rules/docs.js).

![](images/part1/test-rules-docs-listing.png)

- `collection/document/collection/...`

   kyseisessä listauksessa on seuraavat kokoelmat (collection) ja niiden sisällä dokumentit:
   
   ```
   projects (kokoelma)
     |- 1
     | |- visited (kokoelma)
     | |   \- abc
     | \- symbols (kokoelma)
     |     \- 1
     |     \- 2-claimed
     |- 2-removed
     \- 3-multiple-authors
   invites
     \- a@b.com
   userinfo
     \- def
   ```

- dokumentit voivat erota toisistaan - ei "skeemoja"

   Voit (ja kannattaa) määritellä niiden sisäistä sallittua rakennetta Security Rules:ien avulla, mutta varsinaista schema-kontrollia ei yleensä ole.

   >🧐 Miten tämä on hyvä asia?  Dokumenttien rakenteen muutokset? 

- pääsyn hallinta on dokumenttitasolla: käyttäjällä on joko oikeus lukea/kirjoittaa koko dokumentti, tai ei lainkaan

- luettaessa tietokantaa *koko* dokumentti toimitetaan aina verkon yli

>"Parasta mahdollista" tiedon mallintamistapaa ei välttämättä kannata edes tavoitella. Tarpeeksi hyviä malleja voi olla 3-4 erilaista. Mallia voi kehittää matkan varrella.

Näiltä osin Cloud Firestore vastaa muita dokumenttitietokantoja.

Mikä tekee siitä omanlaisensa on sen mukana tuleva Security Rules -kuvauskieli.


### Turvasäännöt (Security Rules)

Katsotaan turvasääntöjä:

Avaa [`packages/backend/firestore.rules`](https://github.com/akauppi/GroundLevel-firebase-es/blob/master/packages/backend/firestore.rules).

![](images/part1/security-rules-listing.png)

`match /projects/{projectId}`

Tässä otetaan koppi kokoelman `projects` dokumenteista, ja annetaan niille säännöt.

```
      allow create: if isSignedIn()
        && validProjectWrite()
        && after().created == request.time
        && !isRemovedAfter()
        && request.auth.uid in after().authors
```        

Salli (dokumentin) luonti (kokoelmaan), jos:

- käyttäjä on autentikoitunut (`isSignedIn()`)
- tuleva dokumentti sopii sallittuun skemaan (`validProjetWrite()`)
- sen päiväykseksi on merkitty "tämä hetki" serverin kellon mukaan (`after().created == request.time`)
- sen `removed`-kenttää ei ole asetettu jo luotaessa (`!isRemovedAfter()`)
- luoja on laittanut itsensä `authors`-kenttään (`request.auth.uid in after().authors`

><img src="images/summer-essentials-icon-set/summer/retina/summer-18@2x.png" width=30 /> *Pysähdytään hetkeksi. Miltä säännöt vaikuttavat? Miksi niitä pitää olla? Mitä vaihtoehtoja olisi?*

---

Ylläoleva esimerkki on raskaan puoleinen. Oman sovelluksesi säännöt voivat olla yksinkertaisempia - riippuu myös, miten tarkasti haluat varjella esim. tietokannan sisäistä rakennetta.

Olennaista on tietää:

- Security Rules on kokonainen kieli
- tarkoituksena on tehdä kysymyksestä "onko tällä käyttäjällä oikeus tähän tietoon" palvelimen kannalta mahdollisimman nopea suorittaa (joitain millisekunteja)
- kielessä ei ole luuppeja

On tavallaan hyvä (ja dokumenttitietokannoissa yleistä), että heti alussa joutuu miettimään tietovarastonsa rakenteen läpi. Sitä voi kyllä matkan varrella muuttaa - tai aloittaa kokonaan alusta, toisen nimisellä kokoelmalla.

Seuraavalla kerralla katsomme, miten web-frontti käyttää näitä tietoja, eli miten ne yhdistetään [Vue.js 3](https://v3.vuejs.org/guide/composition-api-introduction.html):n reaktiivisiksi tietorakenteiksi.

<!--
---

<p align=right>Seuraavaksi: <a href="FI-2">2 Frontti / Vue.js 3</a></p>
-->
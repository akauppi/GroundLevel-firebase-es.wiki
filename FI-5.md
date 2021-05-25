Hacklab Helsinki `#web-kehitys` kurssi 21.4.2021 - 26.5.2021

# 5. CI - Vähittäinen integraatio

<img src="images/wikimedia/Lego_Building.jpg" width=500 />

*<small>Kuva: <a href="https://commons.wikimedia.org/wiki/File:Lego_Building.JPG">Wikimedia</a>, Gallery of Modern Art, Brisbane, 2011, by Annaw11 (CC BY 3.0)</small>*

>**Jatkuva integraatio** (engl. *continuous integration*) on ohjelmistotuotannon menetelmä useiden tekijöiden lähdekoodimuutoksien yhdistämiseen yhteen ohjelmistoprojektiin. Menetelmä esiintyy DevOps-kehityksen yhteydessä, jossa automatisoidut toiminnot varmistavat koodin oikeellisuuden. 
>Menetelmän tavoitteena on löytää ohjelmointivirheet nopeammin, parantaa ohjelmiston laatua ja lyhentää aikajaksoa päivityksen tarkistamiseen ja julkaisemiseen.
><sub>Lähde: [Wikipedia](https://fi.wikipedia.org/wiki/Jatkuva_integraatio)</sub>




Tänään:

- asetamme yhden CI-putken kuntoon (GitHub ja Cloud Build)
- keskustelemme tällaisen tarpeellisuudesta
- keskustelemme, miten laajemman web-projektin CI pitäisi hoitaa / mitä hyötyjä, haittoja jne.

- katsomme taaksepäin, saaden kokonaiskuvaa web-kehityksestä 2021.



## CI näyttää tältä

>![](images/part5/ci-history.png)

<!-- Esittäjälle:
avaa samppelisaitti livenä
-->


## Mitä CI:llä haetaan?

CI:ssä on kyse oikeastaan *robotin* saamisesta mukaan kehitystiimiin.

><img src="images/summer-essentials-icon-set/essentials/retina/essentials-08@2x.png" width=40 /> *Miksi "robotin"?*

CI:llä voidaan toteuttaa *mitä vain* toimenpiteitä. Triggerinä voi olla:

- uuden koodin tulo repon tiettyyn haaraan (push to a branch)
- PR:n teko (tai muutoksia siihen) tiettyä haaraa kohtaan (pull request) 
- ajan kuluminen (scheduled)
- manuaalinen ajo
- ...
- PubSub, Webhook event

Nämä mahdollistavat kaikenmoisia työketjuja (workflow) ja CI:n teko onkin aika käsipeliä.

**Kyseessä on enemmän kehitystyön *prosessiasia* kuin tekninen juttu.** Kunkin organisaation / koodaajan tulisi tehdä oman näköisensä CI-viritelmä.

(Ne ovat *aina* viritelmiä; eivät koskaan valmiita. Se on ok.🕊)

### Jälleen filosofiaa!? 😛

- "Pidetään potilas hengissä"
- pieniä muutoksia <sub>["small moves, Ellie"](https://y.yarn.co/8cc13a57-1689-45bf-a36f-f81e6ff5069e_text.gif)</sub>
- mahdollisuus palata nopeasti aiempaan

Paloittelee riskit pienemmiksi.

Näyttää *kaikille, koko ajan, todellisen tilanteen* (jos yhdistettynä testaukseen..).

><img src="images/summer-essentials-icon-set/summer/retina/summer-20@2x.png" width=40 /> *Mitä ketterä vs. hidas prosessi -esimerkkejä tunnet? Onko hitaassa prosessissa hyötyjä?  Voisiko CI-työkaluja käyttää myös siinä?*


Tiimityössä CI voi toimia tiimiläisten koodeja yhdistävänä tekijänä. Tällöin sovitaan "liikennesäännöt" (koodin tyylitys jne.) ja CI:n tehtävänä on tarkistaa, että näissä pysytään. Näin tiimiläisiltä menee vähemmän aikaa keskinäiseen koodien yhteen sovitteluun.

CI:n arvo 1 hengen työssä on lähinnä kaverin rooli. Ja on kiva nähdä "vihreää" PR:n yhteydessä.



## Miltä CI näyttää?

![](images/part5/github-pr-pass.png)

Tässä GitHubin haarasta on tehty PR ja sen sisältö näyttää läpäisevän testit.

![](images/part5/github-pr-processing.png)

CI-ajo on meneillään.

![](images/part5/github-pr-failed.png)

Jokin meni pieleen. Tätä PR:ää ei tällaisenaan tulisi ottaa käyttöön.


## CI käyttökuntoon laitto

Asetetaan CI-työketju [`firebase-jest-testing`](https://github.com/akauppi/firebase-jest-testing) -repolle, joka on Firebasen backend-testaukseen käytettävä työkalu. 

Haluamme ajaa `npm test` kun repoon tulee uusi, `master`-haaraan menossa oleva PR.

>CI:llä voi tehdä myös esim. tuotantoonlaittoa Firebaseen. Tällöin sille pitää antaa lisäoikeuksia ("service account"-avain), joita nyt emme tarvitse, koska kyseessä on vain testaus, jonka voisimme yhtä hyvin ajaa myös omalla koneellaamme.

### Tarvitaan 

- `gcloud` CLI-työkalu
- Docker

```
$ git clone https://github.com/akauppi/firebase-jest-testing.git
$ cd firebase-jest-testing
```

<!-- tbd. käännä ja täydennä! -->

### GitHub: App triggers enablointi

- [GitHub Marketplace](https://github.com/marketplace) > "Google Cloud Build" aplikaatio
- ...

### Cloud Build: Trigger

...ohjeet, mitä laitetaan

### Demo!

- Tehdään jokin PR
- Mitä GitHub:ssa näkyy?
- Käynnistyykö CI-ketju?

*Ei toimi, koska sillä ei ole pääsyä `firebase-ci-builder`:iin*


### Build the builder

Firebase-emulaattorien ajamiseen ei ole tarjolla hyvää, julkisesti tarjolla olevaa Docker-image:a. Niinpä sellainen pitää rakentaa itse.

- Käännä ja tuuppaa projektiin

- Käynnistetään PR:ssä jo oleva CI-ajo uudelleen
- toimiiko nyt?


- [ ] Näytä, missä ajon lokitus on


## Yhteenveto

![](images/part5/general.png)

CI-työpolun toimimaan laitto ei ole ihan yksinkertaista. Vaikka perusteet ovat samat, se myös eroaa käytännössä paljonkin eri toimijoiden välillä.

Tässä haluttiin käyttää Cloud Build:ia, koska se sopii muuten kyseiseen projektiin. Myös GitHub ihan itsessään sisältää CI:n ja pienelle projektille sen käyttöönotto on luultavasti suoraviivaisempaa.

><img src="images/summer-essentials-icon-set/summer/retina/summer-25@2x.png" width=40 /> *Yksi yllättävä yksityiskohta oli, että `git push origin/master` hyväksyttäminen CI:llä ei Cloud Build:iä käytettäessä onnistu. Pohditaanpa, miksi..?*


CI ei ole välttämätön osa projektia, mutta suositeltava. Kun sen on kerran laittanut pystyyn, muokkaaminen ja laajentaminen on suhteellisen helppoa.

Toisaalta CI on vähän kuin lemmikki - sitä ei tule ottaa, koska muillakin on...

---

## Turvallisuusnäkökohtia

Jos CI:tä käytetään tuotosten (automaattiseen tai semi-automaattiseen) vientiin tuotantoon, asiasta käytetään nimeä "Continuous Delivery". Siitä termi "CI/CD".

CI/CD:llä voidaan poistaa tarve antaa (kaikille) kehittäjille tuotannon avaimet. Tästä on (ainakin) kaksi hyötyä:

1. julkaisuun vaadittavat tunnukset voidaan pitää pienemmän porukan tiedossa (CI:n asetuksissa)
   - ..jolloin isommalle porukalle voidaan tarjota mahdollisuus "viedä asioita tuotantoon"
  
2. mahdollisuus tietovuotoihin vähenee
   - yksittäisen kehittäjän koneella on vain hänen tunnistautumisensa GitHubiin (ja sen voi tehdä 2FA:lla turvalliseksi), joten jos kone varastetaan tai sen tiedot vuotavat, vahinko voidaan rajata nopeammin

 
---

<p align=right>Seuraavaksi: <a href="lopetus.md">Loppusanat</a></p>

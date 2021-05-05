Hacklab Helsinki `#web-kehitys` kurssi 21.4.2021 -

# 3. Tuotantoon vienti ja valvonta (front-end)

<img src="images/wikimedia/Kylasaaren_jatteenpolttolaitos,_valvomo.jpg" width=600 />

<!-- harmi, ettei nimen 'ä' kelpaa GitHub:lle; ei myöskään '%C3%A4'
-->

*<small>Kuva: Kyläsaaren jätteenpolttolaitos, 1976, <a href="https://commons.wikimedia.org/wiki/Main_Page">Salmela Erkki HKM</a> CC BY-AS 4.0</small>*

Tällä kurssikerralla:

- tarkastellaan 1. kerralla tehtyä tuotantoon vientiä tarkemmin
- tutustutaan frontin lokeihin Cloud Logging:ssa (jos mahdollista)
- seurataan sovelluksen suorituskykyä; mitä siitä kannattaa pitää silmällä (Firebase Performance Monitoring)


## Käyttäjälähtöisyys

![](images/part3/users-1.png)

Tuotannon seurannan taustalla on kiinnostus siitä, millaisen *käyttökokemuksen* sovelluksemme käyttäjät saavat.

Tätä voi selvittää:

- sovelluksen sisäisillä kyselyillä
- erikseen lähetetyillä käyttäjäkyselyillä
- reaaliaikaisella seurannalla

Reaaliaikainen seuranta, jota tällä kerralla katsomme, on näistä parempi koska:

- se kattaa kaikki käyttäjät!
- siitä saadaan ajan mittaan vertailukelpoista metriikkaa

Kyselyt taas soveltuvat vapaamuotoiseen palautteen antoon ja esim. ehdotuksiin uusista toiminnoista - asioihin, joita sovelluksessa vielä ei ole. 

<!-- #miete
Avoimen lähdekoodin projekteissa GitHub Issues tai keskustelupalstat yleensä hoitavat tämän roolin.
-->

><img src="images/summer-essentials-icon-set/summer/retina/summer-20@2x.png" width=40 /> *Mitä mieltä olette seurannasta? Mitä teidän käyttökokemuksesta saa seurata / mitä ei?*
>
>*Tämän kurssikerran lopuksi Google Meet kysyy, millainen yhteyden laatu oli. Mitä mieltä olet siitä kysymyksestä? Vastaatko yleensä siihen?*


## Keskitetty lokitus

![](images/part3/users-2.png)

Nyt äskeiseen on lisätty reaaliaikainen seuranta.

Taustajärjestelmään raportoidaan:

- "kaatumiset" = poikkeukset, joita sovellus ei käsitellyt
- lokia operoinnin kannalta kriittisistä asioista; esim. varoituksia
- ajastustietoa

Analyysipuolella näitä tietoja käsitellään yleensä massana, ei yksittäisinä asioina (paitsi ehkä kaatumiset).

## Kaikki lähtee kysymyksistä

Asioita ei kannata lokittaa "varmuuden vuoksi" - se sotkee koodia.

Kyse on siitä, mitä joku *haluaa tietää* sovelluksen toiminnasta. Tämä joku voi olla kehittäjä, projektipäällikkö tai firman/hankkeen pomo.

Mahdollisia kysymyksiä:

- Montako käyttäjää käyttää sovellusta päivittäin?
- Miten pitkään sovellusta käytetään? (jakauma)
- Montako uutta käyttäjää meillä on, päivittäin?
- Miten pitkään vietetään osiossa X?
- ...

Jostain kysymyksestä voi seurata alakysymyksiä (esim. "Montako kaatumista päivässä?" -> "Minkä selaimen käyttäjillä kaatumisia on eniten?").

Kannattaa välttää:

- turhamaista statistiikkaa ("vanity metrics"). Nämä palvelevat kehittäjän/tiimin/yrityksen egoa, mutta eivät tuo varsinaista tuotannon arvoa. 
- keskiarvoja. Ne valehtelevat. Mieluummin jakauma koko datasetistä ja siitä *mediaani* sekä esim. *5. ja 95. "persentiili"* <sub>(engl. percentile)</sub>

Kysymyksiä on hyvä aika ajoin vaihdella. Näin ei päädytä optimoimaan tiettyjä asioita ja unohdeta loput.

![](images/part3/percentiles.png)

<small>*Kuva: Dynatrace > ["Use percentiles to analyze application performance"](https://www.dynatrace.com/support/help/how-to-use-dynatrace/problem-detection-and-analysis/problem-analysis/percentiles-for-analyzing-performance/)*</small>


><img src="images/summer-essentials-icon-set/summer/retina/summer-20@2x.png" width=40 /> *Mikä voisi olla "vanity metric"? Riippuuko se tilanteesta?*
>
>*Keksittekö lisää hyviä kysymyksiä, joihin lokituksella voidaan saada vastaus?*


<!-- pois; sovellus ei ollut kunnossa

## Käytetään sovellusta!

Kurssin pitäjä on laittanut koodiin joitain käyttöä seuraavia komentoja. Käytetään hetki sovellusta (kirjaudu, pyöri sivuilla, avaa projekti jos pääset sellaiseen..).

Katsotaan sitten yhdessä, mitä jälkiä lokeihin jäi...

><img src="images/summer-essentials-icon-set/essentials/retina/essentials-08@2x.png" width=40 /> *Käytetään sovellusta n. 5 min*
-->

## Valvomon työkalut

### Cloud Logging

Cloud Logging on osa Google Cloud Platform:ia (GCP). Firebase-projektin luotuasi sinulla on jo saman niminen GCP-projekti olemassa.

[GCP Console](https://console.cloud.google.com) > (projekti) > `Logging`:

![](images/part3/cloud-logging-project.png)

![](images/part3/cloud-logging-overview.png)

><img src="images/summer-essentials-icon-set/summer/retina/summer-16@2x.png" width=40 /> *Koetetaan käyttää valvomonäyttöä.*

Ilmaiskäytössä Cloud Logging säilyttää lokeja 30 vrk.


### Firebase Performance Monitoring

[Firebase Console] > (projekti) > `Performance`

<!-- 
tbd. kun ymmärrän paremmin - ja on lisää dataa näyttää - esimerkkejä, mitä tuolla kannattaa seurata; miten tehdä omia metriikoita

- custom traces!
-->

<font color=red>*tbd. KESKEN*</font>


## Instrumentointi koodissa

Miten tiedot kertyivät lokeihin ja suorituskykykonsoliin?

Katsotaan!

### `central.{info|warning|error}`

Etsitään projektista (hakemisto `packages/app/src`) mainintoja `central.` -kutsuista.

>Katsotaan, miten `central.*` on toteutettu (sovelluksen *ei* tarvitse siitä välittää!)


### `trace`

Etsitään projektista mainintoja `@ops/perf` ja `trace`:sta.

Tuotantokerros ohjaa nämä suoraan Firebase Performance Monitoringille, joka lisäksi kerää tietoja selaimen yleisestä toiminnallisuudesta.

Automaattisesti kerätään:

- ... tbd.

>Mitä liitetietoja Firebase Performance Monitoring lisää keräämäänsä dataan (selaimen tyyppi, mitä muuta?)


### Kaatumisten seuranta

Painetaan sovelluksessa `Make Error` tai kehittäjäkonsolissa `throw new Error("boo!")`.

>Jääkö tästä jälki johonkin?? 


## Yksityisyys!

Lokeihin voi päästä käsiksi isompi joukko ihmisiä kuin varsinaiseen sovelluksen tietokantaan. Lokitulosteita on tapana copy-paste:ta esim. virheenetsinnän avuksi tiketöintijärjestelmiin. 

Jotta käyttäjätietoa ei *koskaan* vuotaisi tätä kautta ulos, laadi jotkut ohjeet, joita itse / kaikki kehittäjäsi noudattavat!

Esimerkiksi:

|tieto|kategoria|kommentit|
|---|---|---|
|funktiokutsut, muuttujan nimet tms.|🟢|soveltuu lokitukseen|
|käyttäjätunnus|🟡|voidaan harkinnalla liittää lokeihin|
|käyttäjän identifioiva data (sposti, nimi, osoite, tilinumero)|🔴|ei missään tapauksessa!!!|
|käyttäjän tuottama data|🔴🔴|ei missään tapauksessa!!!|

Käyttäjän yksilöinti käyttäjätunnisteesta vaatii pääsyn tietokantaan, joten lokitekstin mahdollinen vuotaminen ei suoraan paljasta esim. hänen sähköpostiosoitettaan. Tässä pitää tasapainoilla, voi riippua myös sovelluksen tyypistä ja käyttäjäkunnasta.

><img src="images/summer-essentials-icon-set/summer/retina/summer-25@2x.png" width=40 /> *Sanotaan, että teet veppisovellusta, jolla myydään jotain. Miten toimisit, jos asiakkaan tilinumero pitäisi liittää virhelokiin?*
>
>*Mitä vaihtoehtoja keksit?*


## Muita toimijoita

Firebase ei ole mitenkään erityisen hyvä web-sovelluksen tuotannon seurannan alustana. 

Muita vaihtoehtoja:

- [LogRocket](https://logrocket.com)

   LogRocket keskittyy *vain* web-aplikaatioiden tuotannon seurantaan ja analysointiin. Se tarjoaa:
   
   - session replay
   - performance monitoring
   - product analytics
   - error tracking and management
   - user experience analytics

   Ilmaiskäyttö: <sub>[hinnasto](https://logrocket.com/pricing)</sub>
   
   - enint. 1000 käyttäjäsessiota / kk asti
   - 1kk talletusaika
   - 3 kehittäjätunnusta

Sovellusalustan tämä puoli (`central.*`,  `trace` ja kaatumisten seuranta) on toteutettu siten, että ne eivät ole sidoksissa tiettyyn toimijaan, vaan voit vaihtaa lokitusalustaa koskematta itse sovellukseen. Voit myös käyttää useita alustoja rinnakkain esim. vertailumielessä. 😌 


## Syvemmälle sukellus 🐚🤿 

Jos alue kiinnostaa, voit etsiä tietoa seuraavista:

- **Hälytykset.** Miten lokien pohjalle voi rakentaa kokonaan automaattisen hälytysjärjestelmän.
   1. Jotain menee pieleen
   2. Se näkyy lokeissa
   3. Lokeille on määritelty filtterit
   4. Hälytin etsii sinut puhelimella/pikaviestimellä/tms.
   5. Korjaat tietenkin asian! :)

   esim. Cloud Logging > [Creating Charts and Alerts](https://cloud.google.com/logging/docs/logs-based-metrics/charts-and-alerts)

- [**SRE Books**](https://sre.google/books/) (Google)

   Google loi SRE-käsitteen (Service Reliability Engineer(ing)). Heidän kirja tästä on klassikko ja oivaa luettavaa kaikille softan operoinnista kiinnostuneille!
   
   2021 keväällä linkin takaa löytyy kolme kirjaa (2 luettavissa ilmaiseksi online):
   
   [![](images/part3/sre-books.png)](https://sre.google/books/)

<!--
- [Firebase Performance Monitoring](https://firebase.google.com/docs/perf-mon)
-->

---

<p align=right>Seuraavaksi: <a href="FI-4">4 Firebase taustajärjestelmissä</a></p>

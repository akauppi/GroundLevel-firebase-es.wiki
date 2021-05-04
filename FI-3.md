Hacklab Helsinki `#web-kehitys` kurssi 21.4.2021 -

# 3. Tuotantoon vienti ja valvonta (front-end)

<img src="images/wikimedia/Kyl%C3%A4saaren_j%C3%A4tteenpolttolaitos,_valvomo.jpg" width=600 />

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
- Miten pitkää sovellusta <strike>keskimäärin</strike> käytetään?
- Montako uutta käyttäjää meillä on, päivittäin?
- Miten pitkään vietetään osiossa X?
- ...

Jostain kysymyksestä voi seurata alakysymyksiä (esim. "Montako kaatumista päivässä?" -> "Minkä selaimen käyttäjillä kaatumisia on eniten?").

Kannattaa välttää:

- turhamaista statistiikkaa ("vanity metrics"). Nämä palvelevat kehittäjän/tiimin/yrityksen egoa, mutta eivät tuo varsinaista tuotannon arvoa. 
- keskiarvoja. Ne valehtelevat. Mieluummin jakauma koko datasetistä ja siitä *mediaani*, *5. ja 95. "persentiili"*[^1-percentile]

[^1-percentile]: Englannin "percentile" lienee käytetympi, kuin suomen kielen vastine.

Kysymyksiä on hyvä aika ajoin vaihdella.

![](images/part3/percentiles.png)

<small>*Kuva: Dynatrace > ["Use percentiles to analyze application performance"](https://www.dynatrace.com/support/help/how-to-use-dynatrace/problem-detection-and-analysis/problem-analysis/percentiles-for-analyzing-performance/)*</small>


><img src="images/summer-essentials-icon-set/summer/retina/summer-20@2x.png" width=40 /> *Mikä voisi olla "vanity metric"? Riippuuko se tilanteesta?*
>
>*Keksittekö lisää hyviä kysymyksiä, joihin lokituksella voidaan saada vastaus?*


## Käytetään sovellusta!

Kurssin pitäjä on laittanut koodiin joitain käyttöä seuraavia komentoja. Käytetään hetki sovellusta (kirjaudu, pyöri sivuilla, avaa projekti jos pääset sellaiseen..).

Katsotaan sitten yhdessä, mitä jälkiä lokeihin jäi...

><img src="images/summer-essentials-icon-set/essentials/retina/essentials-08@2x.png" width=40 /> *Käytetään sovellusta n. 5 min*


### Cloud Logging

<font color=red>*tbd. Kurssin pitäjä näyttää Cloud Loggingia*</font>

### Firebase Performance Monitoring

<font color=red>*tbd. Sama täällä*</font>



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

Sovellusalustan tämä puoli (`central.*` ja `trace`) on toteutettu siten, että ne eivät ole sidoksissa tiettyyn toimijaan, vaan voit vaihtaa lokitusalustaa lennossa, tai käyttää useita rinnakkain. 😌 


## Lisätietoja

- [Firebase Performance Monitoring](https://firebase.google.com/docs/perf-mon)

<!-- hyvä artikkeli, mutta ei ehkä tarvita.
- Dynatrace > [Use percentiles to analyze application performance](https://www.dynatrace.com/support/help/how-to-use-dynatrace/problem-detection-and-analysis/problem-analysis/percentiles-for-analyzing-performance/)
-->

---

<p align=right>Seuraavaksi: <a href="FI-4">4 Firebase taustajärjestelmissä</a></p>

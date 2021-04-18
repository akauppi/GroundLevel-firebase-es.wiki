Hacklab Helsinki `#web-kehitys` kurssi 21.4.2021 -

# 0. Kehitysympäristön pystytys

<img alt="sirkusteltta" src="images/wikimedia/Cirque_Joseph_Bouglione_a_Massy_le_9_avril_2017_-_4.jpg" width=700 />

<!-- Harmi, nimen 'à' ei onnistunut.
-->

Nämä toimet on tarkoitus tehdä ennen kurssin alkua.

## Tarvitset

- Tietokoneen, jossa noin 2GB levytilaa vapaana

   >Oli aika järkytys huomata, että git-klooni `node_modules`-hakemistoineen vie noin paljon. Ei ole tarkoitus, mutta tähän hätiin levyn tarvetta en myöskään lähde optimoimaan. 🥶

- Mieluiten ison ja tarkan näytön. Minimissään 1080 (HD). 

   Etenkin kun samaan aikaan meillä on videoyhteys menossa ja toivottavasti tehdään jotain koodausta IDE:llä, on turha koettaa liian pienellä tirkistysreiällä. Yksi mahis on hoitaa etäyhteys puhelimella / tabletilla, niin tietokoneen näyttö jää kokonaan IDE:lle.

- Bash-ohjelmointialustan

   ![](images/linux.w100.png)
   <!--image src="images/linux.png" width=100 /-->
   
   Mikä vain Linux käynee (ei ole testattu).
   
   ![](images/win10-ubuntu.w100.png)
   <!--image src="images/win10-ubuntu.png" width=100 /-->
   
   Windowsille kannattaa asentaa WSL2 ja siihen esim. Ubuntu 20.04 LTS. [Ohjeet englanniksi](https://docs.microsoft.com/en-us/windows/wsl/install-win10) (Microsoft)
   
	- Seuraa `Manual installation steps`
	- Windowsin pitää olla version 10 ja aika uusi sellainen.<sub>[tarkemmin](https://docs.microsoft.com/en-us/windows/wsl/install-win10#step-2---check-requirements-for-running-wsl-2)</sub> 

   Verrokiksi toiset ohjeet: [Install Ubuntu on Windows 10](https://ubuntu.com/tutorials/ubuntu-on-windows#1-overview) (Ubuntu)

   >Tarvitsemme bash:ia, koska vaikka projekti on npm-vetoinen (ja npm löytyy Windowsille suoraan), käännöksissä jne. käytetään Unix-työkaluja ja skriptejä siellä täällä. Toisaalta myös Microsoft itse suosittelee Linux on Windows -ratkaisua veppikehitykseen.

   ![](images/brew.w90.png)
   <!--image src="images/brew.png" width=90 /-->
   
	Macin käyttäjille [HomeBrew](https://brew.sh):n asennus on aika välttämätön.

- JRE 1.8 tai uudemman

   Tämä tarvitaan Firebase:n emulaattoreita varten, jotka on toteutettu Javalla.
   
   Suosittelen uudempaa kuin Firebase:n mainitsema perustaso.
   
### Testataan!!!

```
$ bash --version
GNU bash, version 3.2.57(1)-release (x86_64-apple-darwin20)
Copyright (C) 2007 Free Software Foundation, Inc.
```

Versiolla ei niin väliä ole. Bash 3.x lienee kuitenkin hyvä olla.

```
$ java --version
openjdk 14.0.2 2020-07-14
OpenJDK Runtime Environment (build 14.0.2+12-46)
OpenJDK 64-Bit Server VM (build 14.0.2+12-46, mixed mode, sharing)
```

## Integrated Development Environment (IDE)

Kehitysympäristö tarkoittaa editoria, joka osaa:

- näyttää lähdekoodin värillisesti "syntaksikorostettuna" (syntax highlight)
- näyttää mahd. kielioppivirheet jo editoinnin aikana

Lisäksi IDE mahdollistaa ohjelmien kääntämisen ja kehittämisen (debuggaus) saman ohjelmiston sisältä, mutta tämä ei välttämättä ole tarpeen. On myös ihan ok käyttää normaalia komentoriviä kääntämiseen ja selaimen kehitystyökaluja vianetsintään.

Suositeltavia:

- [Visual Studio Code](https://code.visualstudio.com)

   Microsoftilta, ilmainen. Hyvin yleisesti käytetty.
   
- [WebStorm](https://www.jetbrains.com/webstorm/)

   IntelliJ:n fronttieditori. Kurssin pitäjän valinta.
   
   Maksaa eur 59 / 47 / 35 / v (vuosittain aleneva hinta); 30 pv ilmainen koekäyttö.

>WebStormiin pyydetään kurssin osallistujille ilmainen käyttöavain. Voit ottaa aluksi koekäyttöön ja antaa lisenssiavaimen kurssin kuluessa.

Kurssin tarkoituksena ei ole tutustua itse työkaluihin, joten jos IDE on sinulle uusi, ota tässä vaiheessa aikaa tutustuaksesi sen perusominaisuuksiin esim. katsomalla videoita ja kokeilemalla jonkun projektin editointia.

>Huom: Visual Studio Code:n suhteen *sinun* pitää olla osaavampi. WebStormin suhteen kurssin pitäjä pyrkii tarpeen tullen auttamaan. :)

### Pluginit

Osa IDE:n toiminnallisuudesta tulee lisäosista. WebStormin käyttäjälle suosittelemme seuraavien lisäosien asentamista (`Preferences` > `Plugins`):

- `.env files support`

Tarkista lisäksi, että seuraavat plugarit ovat päällä:

- `Node.js`
- `Vue.js`
- `Git`
- `EditorConfig`

>Vastaavasti VS Code:lla asenna ainakin plugarit [Vetur](https://marketplace.visualstudio.com/items?itemName=octref.vetur) ja [EditorConfig](https://marketplace.visualstudio.com/items?itemName=EditorConfig.EditorConfig).

<!-- tarpeeton?
### Vinkki

Lähdekoodit kannattaa kerätä johonkin tiettyyn hakemistorakenteeseen, käyttötavan mukaan.

Kurssin pitäjä on havainnut seuraavan järjestelyn toimivaksi:

```
~
\-- Git/
\-- Sources/
\-- Temp/
```

`Git` sisältää klooneja omista GitHub-repoistani.
`Sources` on muita open source -projekteja. 
`Temp` on hetkellisiä asioita, jotka voi huoleti heittää pois.

Tämän puitteissa `git` pitääkin sitten hyvää huolta tiedostojen järjestyksestä. :)
-->

## Node ja npm

[Node.js](https://nodejs.org/en/) on JavaScript-pohjainen palvelinohjelma, jota käytetään yleisesti myös selainsovellusten rakennusalustana.

`npm` (Node package manager) on Node:n riippuvuuksien hallintatyökalu, jonka kautta saamme selainprojektin tarvitsemat kirjastot. Se asentuu Noden yhteydessä.

>Myös muita, npm:ää ehkä parempia työkaluja riippuvuuksien hallintaan on olemassa (mm. `yarn` ja `pnpm`). Kurssilla riittää kuitenkin perus-npm.

### Noden versiot

Noden *parilliset* versiot (12, 14, ...) ovat stabiileja ja tarkoitettu tuotantokäyttöön. *Parittomat* (15, ...) ovat uusimpien ominaisuuksien kokeiluun (kehittäjille) tarkoitettuja.

Kurssille käy mikä tahansa 14.3 -versiota uudempi. Tällä hetkellä (huhtik. 2021) Node tarjoaa:

>![node-versiot veppisivulla](images/node-versions.png)

Valitse jompi kumpi noista.

Huom. Useat ohjeet Internetissä suosittelevat `nvm`-työkalun asennusta. Se mahdollistaa samanaikaisesti *useiden* eri node-versioiden hallinnan. Tällä kurssilla emme kuitenkaan tarvitse sitä, joten - ellei sinulla jo ole `nvm` käytössä - asenna pelkkä Node haluamastasi versiosta.

![](images/win10-ubuntu.w100.png)
<!--image src="images/win10-ubuntu.png" width=100 /-->

Microsoftin ohjeet suosittelevat WSL2:n ja `nvm`:n käyttöä, mutta kurssille riittää pelkän tietyn Node-version asennus. Voit joko edetä heidän WSL2-ohjeiden mukaan tai tehdä pelkän Node-asennuksen Linux-kohdan ohjeita seuraten.

- [Get started using Node.js on Windows for beginners](https://docs.microsoft.com/en-us/windows/nodejs/beginners) (Microsoft, syysk. 2019)
  - [Set up your Node.js development environment with WSL 2](https://docs.microsoft.com/en-us/windows/nodejs/setup-on-wsl2) (Microsoft, heinäk. 2020)


![](images/linux.w100.png)
<!--image src="images/linux.png" width=100 /-->

[Nodesource instructions](https://github.com/nodesource/distributions/blob/master/README.md#installation-instructions):

```
$ curl -fsSL https://deb.nodesource.com/setup_15.x | sudo -E bash -
$ sudo apt-get install -y nodejs
```

>Tuo komento noutaa verkosta paketin ja asentaa sen juurikäyttäjänä. Tavallaan arveluttavaa, mutta de facto -tapa Node.js:n asentamiseen.


![](images/brew.w90.png)
<!--image src="images/brew.png" width=90 /-->

```
$ brew install node
```

<!-- tbd. tuleeko `npm` samalla?
-->


## Muut komentorivityökalut

Repomme npm-paketointi ja skriptit olettavat, että koneeltasi löytyvät lisäksi (ainakin) seuraavat työkalut:

```
$ grep --version
grep (BSD grep) 2.5.1-FreeBSD

$ sed --version
# macOS:lla aiheuttaa virheilmoituksen. Ok: BSD 'sed' ei sisällä versionumerointia.

$ curl --version
curl 7.64.1 (x86_64-apple-darwin20.0) libcurl/7.64.1 (SecureTransport) LibreSSL/2.8.3 zlib/1.2.11 nghttp2/1.41.0
Release-Date: 2019-03-27
Protocols: dict file ftp ftps gopher http https imap imaps ldap ldaps pop3 pop3s rtsp smb smbs smtp smtps telnet tftp 
Features: AsynchDNS GSS-API HTTP2 HTTPS-proxy IPv6 Kerberos Largefile libz MultiSSL NTLM NTLM_WB SPNEGO SSL UnixSockets
```

Versioiden ei tarvitse tietenkään olla ihan samoja. 

Tarvittaessa asenna puuttuvat työkalut (esim. `sudo apt install curl` tai `brew install curl`).


## Markdown-editori (valinnainen)

Projektin dokumentointi on tehty [Markdown](https://www.markdownguide.org) -syntaksilla.

On hyvä, jos käytössäsi on kykenevä editori `.md`-tiedostojen käsittelyyn. IDE-laajennukset kelpaavat paremman puutteessa (niissä on "preview"-jolla näet tiedoston luettavammassa muodossa), mutta kurssin pitäjä arvostaa erillistä editoria.

Jos Markdown on sinulle täysin uusi asia, voi olla hyvä, että tutustut sen syntaksiin lyhyesti (noin 5min) ennen kurssin alkamista, esim. [tästä](https://www.markdownguide.org/basic-syntax/).

Esimerkkejä editoreista:

||OS|Comments|
|---|---|---|
|[MarkdownPad](http://markdownpad.com)|Windows|Kehitys näyttää jääneen vuoteen 2013; toimiiko Windows 10:llä?|
|[Markdown Monster](https://markdownmonster.west-wind.com)|Windows|kurssin pitäjän Windows-valinta v.2019|
||Linux|
||macOS|

*Kurssin pitäjän valinta Macille on ollut [MacDown](https://macdown.uranusjr.com), mutta sillä on inhottava bugi kuvien renderöinnin kanssa. Ei siis aivan ideaali.*

---

<p align=right>Seuraavaksi: <a href="FI%200.1-firebase">Firebase:n asennus</a></p>

<small>Kuvat: [Wikimedia Commons](https://commons.wikimedia.org/wiki/Main_Page)</small>

Hacklab Helsinki `#web-kehitys` kurssi 21.4.2021 -

# 0. Kehitysympäristön pystytys

![](.images/wikimedia/Cirque_Joseph_Bouglione_à_Massy_le_9_avril_2017_-_4.jpg)


Nämä toimet on tarkoitus tehdä ennen kurssin alkua.

## Tarvitset

- Tietokoneen, jossa noin 2GB levytilaa vapaana

   >Oli aika järkytys huomata, että git-klooni `node_modules`-hakemistoineen vie noin paljon. Ei ole tarkoitus, mutta tähän hätiin levyn tarvetta en myöskään lähde optimoimaan. 🥶

- Mieluiten ison ja tarkan näytön. Minimissään 1080 (HD). 

   Etenkin kun samaan aikaan meillä on videoyhteys menossa ja toivottavasti tehdään jotain koodausta IDE:llä, on turha koettaa liian pienellä tirkistysreiällä. Yksi mahis on hoitaa etäyhteys puhelimella / tabletilla, niin tietokoneen näyttö jää kokonaan IDE:lle.

- Bash-ohjelmointialustan

   <image src=".images/linux.png" width=100 />
   
   Mikä vain Linux käynee (ei ole testattu).
   
   <image src=".images/win10-ubuntu.png" width=100 />
   
   Windowsille kannattaa asentaa WSL2 ja siihen esim. Ubuntu 20.04 LTS. [Ohjeet englanniksi](https://docs.microsoft.com/en-us/windows/wsl/install-win10) (Microsoft)
   
	- Seuraa `Manual installation steps`
	- Windowsin pitää olla version 10 ja aika uusi sellainen.<sub>[tarkemmin](https://docs.microsoft.com/en-us/windows/wsl/install-win10#step-2---check-requirements-for-running-wsl-2)</sub> 

   Verrokiksi toiset ohjeet: [Install Ubuntu on Windows 10](https://ubuntu.com/tutorials/ubuntu-on-windows#1-overview) (Ubuntu)

   >Tarvitsemme bash:ia, koska vaikka projekti on npm-vetoinen (ja npm löytyy Windowsille suoraan), käännöksissä jne. käytetään Unix-työkaluja ja skriptejä siellä täällä. Toisaalta myös Microsoft itse suosittelee Linux on Windows -ratkaisua veppikehitykseen.

   <image src=".images/brew.png" width=90 />
   
	Macin käyttäjille [HomeBrew](https://brew.sh):n asennus on aika välttämätön.

### Testataan!!!

```
$ bash --version
GNU bash, version 3.2.57(1)-release (x86_64-apple-darwin20)
Copyright (C) 2007 Free Software Foundation, Inc.
```

Versiolla ei niin väliä ole. Bash 3.x lienee kuitenkin hyvä olla.







---

<small>Kuvat: [Wikimedia Commons](https://commons.wikimedia.org/wiki/Main_Page)</small>


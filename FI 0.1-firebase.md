Edellinen: [0. Kehitysympäristön pystytys](FI-0.md)

# 0.1 Firebase

Firebase on Googlen omistama tuoteperhe, jonka tarkoituksena on tehdä mobiili- ja web-aplikaatioiden kehittämisestä ja operoinnista helppoa.

Tuotteen keskiössä on autentikointi, joka on integroitu muiden osa-alueiden (tietokannat, talletus) kanssa niin, että asiat toimivat melko saumattomasti yhteen.

Firebase on "serverless"-teknologiaa, eli sovelluskehittäjän ei tarvitse koodata ja ylläpitää sovelluksensa taustajärjestelmiä. Ne saadaan palveluna, jonka yhteinen nimi on Firebase.


## Maksaako tämä jotain?

Se vähän vaihtelee.

Jos haluat vain tutustua web-kehitykseen Firebase:a käyttäen, voit luoda Firebase-tunnuksen ilman maksumekanismia (luottokorttia). Firebase kutsuu tätä "Spark"-tasoksi.

Spark-tasolla voit myös julkaista sovelluksia, mutta niillä on tietyt rajoitteensa. Erityisesti (kesästä 2020 lähtien) Cloud Functions ei kuulu Spark:n piiriin, vaan vaatii maksullisen "Blaze"-tason tilin.

Kurssin esimerkkisovellus käyttää Cloud Function:eita. Voit edelleen olla mukana kehittämässä niitä käyttävää koodia, mutta tuuppaus pilveen omalle tilillesi - oman sovelluksen teko, joka käyttäisi niitä - ei onnistu.

Lisätietoja: [Firebase Pricing](https://firebase.google.com/pricing)

Blaze-tilin otto on kuitenkin lähinnä periaatekysymys. Firebase:n ilmaiset palvelut ovat niin kattavia, että kustannuksia sinulle tulee vasta, jos sovelluksesi alkaa olemaan suosittu.

Parasta voi olla aloittaa "Spark"-tilillä ja nostaa Blaze:een siinä vaiheessa, kun tulee seinä vastaan. :)


## Firebase-tilin luonti

[![](images/firebase-launch.png)](https://firebase.google.com)

Tutustu heidän materiaaliinsa hetki, ja kun tuntuu siltä, paina tuota `Get started` -nappia.

>![](images/firebase-google-sign-in.png)

Näyttää siltä, että tarvitset Google-tunnuksen ollaksesi Firebase:n asiakas. Tämä lienee ymmärrettävää.

Huom. Google-tunnus on eri asia kuin GMail-sähköpostiosoite!  Voit luoda Google-tunnuksen *mille tahansa* omistamallesi sähköpostiosoitteelle seuraamalla näitä ohjeita:

<details style="border: 1px dashed blue; padding: 1em;">
<summary>Google-tunnuksen luonti mille vain sähköpostiosoitteelle</summary>

Ensiksi: [viralliset ohjeet](https://support.google.com/accounts/answer/27441?hl=fi) (Google)

1. Mene [Luo Google-tili](https://accounts.google.com/signup/v2/webcreateaccount?flowName=GlifWebSignIn&flowEntry=SignUp) -sivulle
2. Valitse

   ![](images/google-account-use-current-email.png)

   Nyt dialogi vaihtuu niin, että sinulle ei luoda gmail-tiliä, vaan nykyinen sähköpostisi toimii jatkossa identifikaationa *kaikkiin* Googlen järjestelmiin.

3. Katso antamastasi sähköpostista Googlen viesti ja syötä siellä tullut tunnus selaimeen.

   >![](images/google-account-code-input.png)

4. Palaa pääohjeisiin. Sinun pitäisi nyt voida kirjautua Firebasen sivuille olemassa olevalla sähköpostiosoitteellasi. 
</details>







## Firebase-projekti


## Komentorivityökalun asennus






## Firebase for web

Alunperin Firebase oli tarkoitettu kännykkäaplikaatioita (Android, iOS) varten. Web tuli mukaan myöhemmin. Nykyisillä teknologioilla on mahdollista tehdä web-sovellus miltei alueelta kuin alueelta (pankki: ok, äänitys: ok, 3D: ok, offline: ok), joten on luontevaa, että Firebase tukee myös sitä.

Olennaista Firebase:ssä ei välttämättä ole "serverless", tai web-sovellusten tuki, vaan operatiivinen monitorointi, joka mahdollistaa sen, että koko sovelluksen asiat pysyvät yhdessä "mapissa".

<!-- liikaa
Sovelluspohjamme mahdollistaa myös operoinnin hoitamisen eri taustajärjestelmillä (niitä on paljon!) mutta aloittelevalle tai yksin sovellusta pyörittävälle on upeaa, että kokonaisuus tulee samalta tiskiltä. Tähän päästään kurssin loppuosassa..
-->

## Taustamateriaalia

Firebase:n web-käyttö opitaan kurssin osana, mutta jos haluat tutustua tuotteeseen jo etukäteen, netissä on hyvää (myynti)materiaalia:

- [firebase.google.com](https://firebase.google.com)
- [Firebase Youtube-kanava](https://www.youtube.com/user/Firebase)

   Etenkin Todd Kerpelman:in ~2018-19 materiaali on erinomaista nautittavaa. Popcornia mukaan ja netti auki! 🍿


---

<p align=right>Seuraavaksi: <a href="FI-1.md">1. Täyteen vauhtiin</a></p>

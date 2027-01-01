# Vektoritasot
<!-- id: stereosat.panel.layers.vectors -->
<!-- origen: 19ab2cf6e5f1974560ec0dd4f6ee47007dfc3c07 -->

StereoSat piirtää GeoPackage-tiedoston (`.gpkg`) geometriat stereokuvaparin päälle. StereoSat
ei muuta tiedostoa. [Paneelissa ”Tasot”](panel-capas.md) jokainen tiedosto on puun solmu ja tiedoston jokainen
geometriataulu on taso kyseisen solmun sisällä. Voit ladata useita tiedostoja kerralla.

## GeoPackage-tiedoston lataaminen

1. Paina paneelissa ”Tasot” painiketta ”Lisää tiedostoja…”.
2. Valitse `.gpkg`-tiedosto. Voit valita samalla kertaa kuvia, digitaalisia pintamalleja ja
   GeoPackage-tiedostoja.
3. Paina tiedostonvalitsimessa ”Avaa”.

StereoSat lisää paneeliin suljetun solmun, jonka nimenä on tiedoston nimi. Näet sen tasot painamalla solmun nuolta.
StereoSat lataa tiedoston kaikki tasot kysymättä, mitkä ladataan. Ensimmäiset 20 näkyvät ja muut
jäävät piiloon. Saat piilotetut tasot näkyviin merkitsemällä piilotettujen tasojen valintaruudut tai painamalla ”Kaikki” (katso
[Tasojen hakeminen ja näyttäminen tai piilottaminen kerralla](#tasojen-hakeminen-ja-näyttäminen-tai-piilottaminen-kerralla)). Jos
tiedoston tasoja on jo paneelissa, tiedostoa ei ladata uudelleen. Jos kuvaparia ei ole avoinna, tasot ladataan,
mutta niitä ei piirretä.

StereoSat piirtää pisteet, viivat ja monikulmioiden reunat. StereoSat ei piirrä monikulmioiden täyttöä. StereoSat ohittaa
käyrät, kaarevat pinnat, kolmiot ja epäsäännölliset kolmioverkot.

Jokainen taso tarvitsee StereoSatin tukeman koordinaattijärjestelmän. StereoSat ei lataa tasoja,
joiden koordinaattijärjestelmää ei tueta, ja näyttää syyn valintaikkunassa ”Vektorien lataaminen epäonnistui”.

## Mistä kunkin pisteen korkeus saadaan

Pisteen piirtämiseen stereona StereoSat tarvitsee sen korkeuden. Korkeus saadaan tiedostosta (Z-koordinaatti) tai
maastosta.

| Tiedosto | StereoSatin käyttämä korkeus |
|---|---|
| Sisältää Z-koordinaatit, jotka on määritetty ellipsoidisiksi korkeuksiksi (mitattu ellipsoidista) | Tiedoston Z |
| Sisältää Z-koordinaatit, jotka on määritetty EGM2008-korkeuksiksi (vuoden 2008 Maan painovoimamallin geoidiin perustuvat korkeudet) | Tiedoston Z |
| Sisältää Z-koordinaatit, mutta korkeusjärjestelmää ei ole määritetty | Valintaikkunassa ”Mitä korkeuksia tiedostossa on?” valittu korkeus: tiedoston Z tai maastokorkeus |
| Ei sisällä Z-koordinaatteja, tai korkeusjärjestelmää ei ole määritetty ja kaikki Z-koordinaatit ovat 0 | Maastokorkeus |
| Korkeusjärjestelmäksi on määritetty jokin muu kuin ellipsoidinen tai EGM2008 | Maastokorkeus; rivillä näkyy ”tiedoston korkeusjärjestelmää ei tueta” |

### Tiedosto, jossa on Z-koordinaatit mutta ei korkeusjärjestelmää

StereoSat näyttää valintaikkunan ”Mitä korkeuksia tiedostossa on?” kerran kutakin tiedostoa kohti. Valitse vaihtoehto ja
paina ”OK”. Jos painat ”Peruuta”, StereoSat ei lataa tiedostosta yhtään tasoa.

| Vaihtoehto | Milloin se valitaan |
|---|---|
| ”Ellipsoidiset korkeudet” (valittuna valintaikkunan avautuessa) | Z-koordinaatit mitataan ellipsoidista, kuten kuvien rationaalisten polynomien kertoimien (RPC) korkeudet tai GNSS-vastaanottimen (satelliittipaikannus) korkeudet ilman geoidikorjausta |
| ”Korkeudet merenpinnasta (EGM2008)” | Z-koordinaatit ovat korkeuksia merenpinnasta, kuten kartoissa |
| ”Älä käytä tiedoston korkeuksia: käytä maastokorkeuksia” | Z-koordinaattien järjestelmää ei tunneta tai Z-koordinaatit eivät ole luotettavia |

### Tason korkeuksien muuttaminen

1. Napsauta tason riviä hiiren oikealla painikkeella.
2. Valitse ”Korkeudet”.
3. Valitse ”Tiedostosta: ellipsoidiset”, ”Tiedostosta: EGM2008” tai ”Maastosta”. Kaksi ensimmäistä vaihtoehtoa eivät
   näy tasolla, jossa ei ole Z-koordinaatteja, eivätkä tasolla, jonka korkeusjärjestelmää ei ole määritetty ja jonka kaikki Z-koordinaatit ovat 0.

EGM2008-korkeuksien käyttöön tarvitaan geoidihila (933 MB). Jos hilaa ei ole ladattu, StereoSat
näyttää valintaikkunan ”EGM2008-geoidihilaa ei ole ladattu”, jossa sen voi ladata. Hilan voi
ladata myös asetusten osiosta [”Geoidi”](configuracion/geoide.md).

### Maastokorkeudet

Kun taso käyttää maastokorkeuksia, StereoSat laskee kunkin pisteen korkeuden näin:

1. StereoSat ottaa korkeuden ensimmäisestä ladatusta [digitaalisesta pintamallista](modelos-digitales-de-superficies.md) (DSM,
   korkeushila), jossa on korkeustieto kyseisessä pisteessä.
2. Jos yhdessäkään DSM:ssä ei ole korkeustietoa, StereoSat laskee korkeuden kuvasovituksella eli etsimällä saman maaston
   yksityiskohdan molemmista kuvista.

Kuvasovitus voi kestää useita minuutteja. Taso tulee näkyviin osissa, ja rivillä näkyy ympyrä, joka täyttyy
laskennan edetessä. Kun osoitin pysäytetään ympyrän kohdalle, näkyviin tulee prosenttiluku.
StereoSat laskee tasot yksi kerrallaan. Vuoroaan odottavilla tasoilla näkyy ”odotetaan korkeuksien laskemista…”.
Jos haluat käyttää DSM:n korkeuksia odottamatta kuvasovitusta, lataa alueen DSM: StereoSat käyttää sen
korkeuksia. Kohdissa, joihin korkeutta ei saada, viiva katkeaa.

Kuvasovituksen alkaessa StereoSat näyttää ilmoituksen ”Vektorien korkeuksien laskeminen”
enintään kerran kutakin ladattua tiedostoa kohti:

> StereoSat laskee kahden kuvan perusteella tiedoston ”tiedoston nimi” korkeuksia, joita yksikään ladattu DSM ei tarjoa. Vektorit tulevat näkyviin vähitellen. Jos lataat alueen DSM:n, StereoSat käyttää sen korkeuksia.

Sulje ilmoitus painamalla ”×”.

## Tasojen hakeminen ja näyttäminen tai piilottaminen kerralla

Tasoluettelon yläpuolella on hakukenttä ja kaksi painiketta:

| Osa | Toiminto |
|---|---|
| ”Hae tasoja” | Jättää luetteloon vain tasot, joiden nimi sisältää kirjoitetun tekstin, ja avaa näitä tasoja sisältävien tiedostojen solmut. Kirjainkokoa tai tarkkeita ei huomioida. Ei näytä eikä piilota tasoja kuvassa |
| ”Kaikki” | Merkitsee kaikkien luettelossa olevien tasojen valintaruudut, myös niiden, joiden tiedoston solmu on suljettu, sekä niiden tiedostojen valintaruudut |
| ”Ei yhtään” | Poistaa valinnan kaikilta luettelossa olevilta tasoilta. Ei muuta tiedostojen valintaruutuja |

”Kaikki” ja ”Ei yhtään” eivät muuta niiden tasojen näkyvyyttä, jotka haku on jättänyt luettelon ulkopuolelle. Jos haluat esimerkiksi nähdä
vain korkeuskäyrät:

1. Tyhjennä kenttä ”Hae tasoja” ja paina ”Ei yhtään”.
2. Kirjoita kenttään ”Hae tasoja” osa korkeuskäyrätasojen nimestä, esimerkiksi `käyrä`.
3. Paina ”Kaikki”.

Saat koko luettelon takaisin näkyviin tyhjentämällä kentän. Kukin solmu palautuu avoimeksi tai suljetuksi sen mukaan,
missä tilassa se oli ennen hakua.

## Tiedoston rivi

Tiedostot näkyvät kuvien alapuolella ja DSM:ien yläpuolella latausjärjestyksessä.

| Osa | Toiminto |
|---|---|
| Nuoli | Avaa tai sulkee solmun ja näyttää tai piilottaa sen tasoluettelon |
| Valintaruutu (”Näytä tai piilota tämän tiedoston valitut tasot”) | Näyttää tai piilottaa kuvassa tiedoston valitut tasot. Ei muuta tasojen valintaruutuja |
| Nimi | Tiedoston nimi. Kun osoitin pysäytetään nimen kohdalle, näkyviin tulee tiedoston polku |
| Tila | Valittujen tasojen määrä ja, jos jotakin näkyvää tasoa ei voi piirtää, syy tai varoituksia sisältävien tasojen määrä |
| Ympyrä | Tiedoston näkyvien tasojen laskennan edistyminen. Pyörii, kun edistyminen on 0 %, ja alkaa täyttyä 1 %:sta alkaen. Katoaa, kun laskenta valmistuu |
| ”×” (”Poista tiedosto”) | Poistaa tiedoston paneelista; ei poista sitä levyltä |
| Pikavalikko: ”Näytä koko tiedosto” | Sovittaa näkymän tiedoston näkyviin tasoihin, jotka on laskettu ja joista jokin osa on kuvaparin alueella |
| Pikavalikko: ”Näytä tämän tiedoston kaikki tasot” | Merkitsee tiedoston kaikkien tasojen valintaruudut ja tiedoston valintaruudun |
| Pikavalikko: ”Piilota tämän tiedoston kaikki tasot” | Poistaa valinnan tiedoston kaikilta tasoilta |
| Pikavalikko: ”Poista tämän tiedoston kaikki tasot” | Poistaa tiedoston paneelista kuten ”×” |
| Pikavalikko: ”Ominaisuudet…” | Avaa tiedoston ominaisuuksien valintaikkunan (katso [Tiedoston tai tason ominaisuudet](#tiedoston-tai-tason-ominaisuudet)) |
| Rivin kaksoisnapsautus | Suorittaa toiminnon ”Näytä koko tiedosto” |

## Tason rivi

Jotta StereoSat piirtää tason, sekä tason että sen tiedoston valintaruudun on oltava merkittynä. Luettelon ensimmäinen taso
piirretään muiden päälle.

| Osa | Toiminto |
|---|---|
| Valintaruutu (”Näytä tai piilota taso”) | Näyttää tai piilottaa tason; taso pysyy ladattuna |
| Väriruutu (”Tason väri”) | Avaa värinvalitsimen |
| Nimi | GeoPackage-tiedoston taulun nimi. Kun osoitin pysäytetään nimen kohdalle, näkyviin tulevat tiedoston polku, koordinaattijärjestelmä, kohteiden määrä ja ilman korkeutta olevien taitepisteiden määrä. Jos StereoSat on valinnut yhden useista datummuunnoksista (geodeettisen vertausjärjestelmän muunnoksista), myös valittu muunnos näkyy |
| Tila | Kohteiden määrä, koordinaattijärjestelmä, korkeuksien tyyppi ja, jos tasoa ei piirretä, syy siihen |
| Ympyrä | Pyörii, kun tason lukeminen tai laskenta on vielä aloittamatta tai StereoSat lukee tasoa, ja täyttyy laskennan edetessä. Katoaa, kun StereoSat saa tason laskennan valmiiksi. Valitsemattomalla tasolla ei ole ympyrää, kun sen lukeminen tai laskenta on vielä aloittamatta |
| ”×” (”Poista taso”) | Poistaa tason; ei poista tiedostoa |
| Pikavalikko: ”Näytä koko taso” | Sovittaa näkymän tasoon; käytettävissä, kun taso on laskettu ja jokin osa siitä on kuvaparin alueella |
| Pikavalikko: ”Siirry tämän tason ensimmäiseen geometriaan” | Siirtää kohdistimen tiedoston järjestyksessä tason ensimmäiseen geometriaan, jonka StereoSat piirtää kuvaparin kummankin kuvan sisälle. Ei muuta mittakaavaa |
| Pikavalikko: ”Siirry tämän tason viimeiseen geometriaan” | Siirtää kohdistimen tiedoston järjestyksessä tason viimeiseen geometriaan, jonka StereoSat piirtää kuvaparin kummankin kuvan sisälle. Ei muuta mittakaavaa |
| Pikavalikko: ”Väri…” | Avaa värinvalitsimen |
| Pikavalikko: ”Korkeudet” | Valitsee, mistä tason piirtämiseen käytettävät korkeudet saadaan |
| Pikavalikko: ”Ominaisuudet…” | Avaa tason ominaisuuksien valintaikkunan |
| Rivin kaksoisnapsautus | Suorittaa toiminnon ”Näytä koko taso” |

”Siirry tämän tason ensimmäiseen geometriaan” ja ”Siirry tämän tason viimeiseen geometriaan” ovat käytettävissä, kun taso on
laskettu, myös mahdollisesti tarvittavat kuvasovituksella saatavat korkeudet on laskettu ja jokin osa tasosta on kuvaparin alueella. StereoSat ohittaa geometriat, joilla ei
ole korkeutta, koska niitä ei piirretä.

Kun StereoSat suljetaan, ohjelma ei tallenna tasojen näkyvyyttä, väriä eikä valittua korkeusvaihtoehtoa.

## Tiedoston tai tason ominaisuudet

1. Napsauta tiedoston tai tason riviä hiiren oikealla painikkeella.
2. Valitse ”Ominaisuudet…”.

Valintaikkunassa näkyvät:

- tiedoston polku;
- koordinaattijärjestelmä;
- kohteiden määrä ja se, kuinka moni geometria on piste, viiva tai monikulmio;
- StereoSatin käyttämien korkeuksien tyyppi;
- tiedoston tai tason geometrioiden X-, Y- ja Z-koordinaattien pienimmät ja suurimmat arvot. Jos koordinaattijärjestelmä on maantieteellinen, valintaikkunassa näkyvät
  pituusaste ja leveysaste asteina.

Tiedoston valintaikkunassa näkyvät myös tasojen määrä ja valittujen tasojen määrä. Jos tasoilla on useita koordinaattijärjestelmiä, valintaikkunassa
näkyvät kunkin koordinaattijärjestelmän pienimmät ja suurimmat koordinaattiarvot erikseen.

StereoSat lukee koko tiedoston laskeakseen pienimmät ja suurimmat koordinaattiarvot. Jos tiedosto on suuri, valintaikkunassa
näkyy ”Luetaan tiedostoa…”, kunnes StereoSat on lukenut sen loppuun. Voit sulkea valintaikkunan odottamatta.

## Väri ja paksuus

StereoSat ottaa värin, viivan paksuuden ja pisteen koon oletustyylistä, jonka GeoPackage
tallentaa tasolle (taulu `layer_styles`, muoto SLD, Styled Layer Descriptor). Jos tiedostossa ei ole määritetty
väriä, StereoSat valitsee yhden viidestä väristä. Jos tiedostossa ei ole määritetty paksuutta tai kokoa pikseleinä,
StereoSat käyttää 2 pikselin paksuisia viivoja ja 7 pikselin kokoisia pisteitä. Viivan paksuus on 1-10 pikseliä ja pisteen
koko 3-32 pikseliä, raja-arvot mukaan lukien.

Vaihda väri painamalla rivin väriruutua ja valitsemalla toinen väri. Paksuutta ei voi muuttaa
StereoSatissa.

Asettelussa ”Anaglyfi” StereoSat piirtää vasemmalle silmälle värin punaisen ja vihreän komponentin
ja oikealle silmälle vihreän ja sinisen komponentin. Puhdas punainen piirretään vain vasemmalle silmälle ja
puhdas sininen vain oikealle. Valkoinen piirretään molemmille silmille.

## Jos taso ei näy

Tarkista, että sekä tason että sen tiedoston valintaruutu on merkitty, ja lue tason rivin tila. Jos taso ei ole luettelossa,
avaa sen tiedoston solmu ja tyhjennä kenttä ”Hae tasoja”.

| Rivin tila | Syy | Toimi näin |
|---|---|---|
| ”vaatii stereokuvaparin” | Kuvaparia ei ole avoinna | Avaa kuvapari (katso [Paneeli ”Tasot”](panel-capas.md)) |
| ”odotetaan…”, ”odotetaan korkeuksien laskemista…” tai edistymistä näyttävä ympyrä | StereoSat ei ole vielä lukenut tai laskenut tasoa valmiiksi | Odota |
| ”stereokuvaparin ulkopuolella” | Tasolla ei ole geometrioita kuvien alueella | Avaa tason alueen kuvapari tai tarkista tiedoston koordinaattijärjestelmä |
| ”ei korkeuksia: lataa DSM” | Taso tarvitsee maastokorkeuksia, eikä StereoSat saa niitä | Lataa alueen DSM |
| ”korkeudet eivät sovi stereokuvapariin” | StereoSat ei voi muuntaa korkeuksia kuvaparin korkeusjärjestelmään | Valitse kohdasta ”Korkeudet” vaihtoehto ”Maastosta” |
| ”hilaa ei ole ladattu” | Taso käyttää EGM2008-korkeuksia, ja geoidihila puuttuu | Lataa hila osiosta [”Geoidi”](configuracion/geoide.md) |
| ”laskeminen epäonnistui” | Tason laskenta epäonnistui | Pysäytä osoitin rivin kohdalle, jotta näet tarkemmat tiedot |
| ”ei piirretty: vektoriraja saavutettu” | Näkyvissä olevien tasojen viivajaksojen määrä ylittää StereoSatin piirtämän enimmäismäärän | Piilota tai poista muita tasoja |

Rivillä voi näkyä myös ”osittain piirretty: vektoriraja saavutettu”, ”osittain piirretty: näytönohjaimen
muisti ei riitä”, ”N kohdetta ohitettu” (geometriat, joita StereoSat ei voi lukea tai ei tue) ja
”N taitepistettä ilman korkeutta”.

Tiedoston ongelmat näkyvät rivin sijaan valintaikkunassa ”Vektorien lataaminen epäonnistui”:

| Valintaikkunassa mainittu syy | Toimi näin |
|---|---|
| ”Toinen ohjelma on lukinnut” | Sulje kyseinen ohjelma tai odota, kunnes ohjelma vapauttaa tiedoston lukituksen ja lisää tiedosto uudelleen |
| ”koordinaattijärjestelmää ei ole määritetty” | Määritä tasolle koordinaattijärjestelmä tiedoston luoneella ohjelmalla |
| ”koordinaattijärjestelmää ei tueta” | Muunna taso StereoSatin tukemaan koordinaattijärjestelmään |
| ”ei ole GeoPackage”, ”ei voi avata GeoPackage-muodossa” tai ”ei voi lukea” | Tarkista, että tiedosto on GeoPackage ja että sen lukemiseen on käyttöoikeus |
| ”ei ole vektoritasoja” | Valitse tiedosto, jossa on geometriatauluja |

# Vektoritasot
<!-- id: stereosat.panel.layers.vectors -->
<!-- origen: 81ab7dd507e1be24d28ceed33dc443eaca3ee8c0 -->

StereoSat piirtää GeoPackage-tiedoston (`.gpkg`) geometriat stereokuvaparin päälle. StereoSat
ei muuta tiedostoa. Tiedoston jokainen geometriataulu on oma tasonsa [paneelissa ”Tasot”](panel-capas.md).

## GeoPackage-tiedoston lataaminen

1. Paina paneelissa ”Tasot” painiketta ”Lisää tiedostoja…”.
2. Valitse `.gpkg`-tiedosto. Voit valita samalla kertaa kuvia, digitaalisia pintamalleja ja
   GeoPackage-tiedostoja.
3. Paina tiedostonvalitsimessa ”Avaa”.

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

Kuvasovitus voi kestää useita minuutteja. Taso tulee näkyviin osissa, ja rivillä näkyy edistyminen: ”lasketaan korkeuksia… N %”.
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
| ”Hae tasoja” | Jättää luetteloon vain tasot, joiden nimi sisältää kirjoitetun tekstin. Kirjainkokoa tai tarkkeita ei huomioida. Ei näytä eikä piilota tasoja kuvassa |
| ”Kaikki” | Näyttää kaikki luettelossa olevat tasot |
| ”Ei yhtään” | Piilottaa kaikki luettelossa olevat tasot |

”Kaikki” ja ”Ei yhtään” eivät muuta niiden tasojen näkyvyyttä, jotka haku on jättänyt luettelon ulkopuolelle. Jos haluat esimerkiksi nähdä
vain korkeuskäyrät:

1. Tyhjennä kenttä ”Hae tasoja” ja paina ”Ei yhtään”.
2. Kirjoita kenttään ”Hae tasoja” osa korkeuskäyrätasojen nimestä, esimerkiksi `käyrä`.
3. Paina ”Kaikki”.

Saat koko luettelon takaisin näkyviin tyhjentämällä kentän.

## Tason rivi

Tasot näkyvät kuvien alapuolella ja DSM:ien yläpuolella latausjärjestyksessä. Luettelon ensimmäinen taso
piirretään muiden päälle.

| Osa | Toiminto |
|---|---|
| Valintaruutu (”Näytä tai piilota taso”) | Näyttää tai piilottaa tason; taso pysyy ladattuna |
| Väriruutu (”Tason väri”) | Avaa värinvalitsimen |
| Nimi | GeoPackage-tiedoston taulun nimi. Kun osoitin pysäytetään nimen kohdalle, näkyviin tulevat tiedoston polku, koordinaattijärjestelmä, kohteiden määrä ja ilman korkeutta olevien taitepisteiden määrä. Jos StereoSat on valinnut yhden useista datummuunnoksista (geodeettisen vertausjärjestelmän muunnoksista), myös valittu muunnos näkyy |
| Tila | Kohteiden määrä, koordinaattijärjestelmä, korkeuksien tyyppi ja laskennan edistyminen tai syy siihen, miksi tasoa ei piirretä |
| ”×” (”Poista taso”) | Poistaa tason; ei poista tiedostoa |
| Pikavalikko: ”Näytä koko taso” | Sovittaa näkymän tasoon; käytettävissä, kun taso on laskettu ja jokin osa siitä on kuvaparin alueella |
| Pikavalikko: ”Väri…” | Avaa värinvalitsimen |
| Pikavalikko: ”Korkeudet” | Valitsee, mistä tason piirtämiseen käytettävät korkeudet saadaan |
| Pikavalikko: ”Poista tämän tiedoston kaikki tasot” | Poistaa saman GeoPackage-tiedoston tasot |
| Rivin kaksoisnapsautus | Suorittaa toiminnon ”Näytä koko taso” |

Kun StereoSat suljetaan, ohjelma ei tallenna tasojen näkyvyyttä, väriä eikä valittua korkeusvaihtoehtoa.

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

Tarkista, että tason valintaruutu on merkitty, ja lue rivin tila. Jos taso ei ole luettelossa,
tyhjennä kenttä ”Hae tasoja”.

| Rivin tila | Syy | Toimi näin |
|---|---|---|
| ”vaatii stereokuvaparin” | Kuvaparia ei ole avoinna | Avaa kuvapari (katso [Paneeli ”Tasot”](panel-capas.md)) |
| ”odotetaan…”, ”luetaan…”, ”lasketaan… N %” tai ”lasketaan korkeuksia… N %” | StereoSat ei ole vielä lukenut tai laskenut tasoa valmiiksi | Odota |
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

# Stereoskopia
<!-- id: stereosat.config.estereoscopia -->
<!-- origen: 8b5f4755f6a0ab695d3bfcc155cb879c1f896c49 -->

”Stereoskopia”-osiossa valitaan, miten pääikkuna näyttää stereokuvaparin kaksi kuvaa (stereokuvapari
koostuu kahdesta saman maaston kuvasta, yksi kummallekin silmälle).

## Asettelu

Valitse vaihtoehto kohdasta ”Asettelu”.

| Vaihtoehto | Kuvien esitystapa |
|---|---|
| ”Monoskooppinen” (oletus) | Yksi kuva koko kuva-alueella |
| ”Vaakajako” | Vasemman silmän kuva vasemmalla puoliskolla ja oikean silmän kuva oikealla puoliskolla, vaakasuunnassa puoleen puristettuina |
| ”Stereoskooppi” | Vasemman silmän kuva vasemmalla puoliskolla ja oikean silmän kuva oikealla puoliskolla ilman puristusta |
| ”Pystyjako” | Vasemman silmän kuva alakaistaleessa ja oikean silmän kuva yläkaistaleessa |
| ”Anaglyfi” | Molemmat kuvat koko kuva-alueella, kumpikin omissa värikanavissaan; katseluun tarvitaan punasyaaniset anaglyfilasit |

Asettelu tulee voimaan heti, ja StereoSat käyttää sitä myös käynnistyessään. Kun
[”SBS-stereo”](../pestana-inicio/vision-estereoscopica.md)-ikkuna (lasit rinnakkaiskuville) on avoinna,
pääikkunassa näkyy vain yksi kuva.

## Pohjoinen yläpuoliskossa

Muodostaessaan stereokuvaparin StereoSat kiertää kuvia niin, että saman pisteen kahden näkymän välinen,
syvyysvaikutelman tuottava siirtymä on näytöllä vaakasuuntainen. Kierto voi jättää maaston pohjoissuunnan
alapuoliskoon.

Jos ”Pohjoinen yläpuoliskossa” otetaan käyttöön ja pohjoinen on alhaalla, StereoSat kiertää molempia kuvia
180° ja vaihtaa silmien näkemät kuvat keskenään, jolloin syvyysvaikutelma säilyy oikeana. Asetus on
oletusarvoisesti pois käytöstä. Komento ”Pohjoinen yläpuoliskossa” (`north_in_upper_half`) ottaa sen
käyttöön tai poistaa sen käytöstä [komentoruudusta](../cuadro-de-comandos.md).

# Virtuaalitodellisuus
<!-- id: stereosat.config.realidad-virtual -->
<!-- origen: 140d1011073bf7a16b36b401468a48b60f0c732e -->

”Virtuaalitodellisuus”-osiossa säädetään ikkunaa, jonka [”VR-ikkuna”](../pestana-inicio/vision-estereoscopica.md)-komento
näyttää virtuaalilaseissa (VR, virtuaalitodellisuus). Ikkuna on tasainen ja pysyy paikallaan huoneessa.

| Asetus | Arvoalue | Oletus | Vaikutus |
|---|---|---|---|
| ”Ikkunan leveys (m)” | 0,3-3 metriä, raja-arvot mukaan lukien | 1 | Ikkunan leveys; korkeus on 9/16 leveydestä |
| ”Etäisyys (m)” | 0,5-5 metriä, raja-arvot mukaan lukien | 1,2 | Pään etäisyys ikkunan keskipisteestä, kun ikkuna keskitetään |
| ”Läpikatselu” | Käytössä tai pois käytöstä | Käytössä | Näyttää huoneen ikkunan ympärillä |

”Läpikatselu” (todellisen ympäristön näkeminen lasien läpi) toimii, jos lasit ja niiden OpenXR-ajoympäristö
tukevat sitä. OpenXR on Khronosin virtuaalitodellisuusstandardi. Jos viimeksi käytetyt lasit eivät tue
läpikatselua, siitä kerrotaan asetuksen kuvauksessa.

Muutokset tulevat voimaan myös käynnissä olevassa istunnossa. Siirrä ikkuna uudelleen pään eteen komennolla
”Keskitä VR-ikkuna uudelleen”.

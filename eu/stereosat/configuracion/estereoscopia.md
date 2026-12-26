# Estereoskopia
<!-- id: stereosat.config.estereoscopia -->
<!-- origen: 8b5f4755f6a0ab695d3bfcc155cb879c1f896c49 -->

«Estereoskopia» atalak leiho nagusiak bikote bateko bi irudiak nola marrazten dituen aukeratzen du
(bikote bat lurzoru beraren bi irudi dira, bana begi bakoitzerako).

## Antolamendua

Aukeratu aukera bat «Antolamendua» eremuan.

| Aukera | Irudiak nola marrazten diren |
|---|---|
| «Monoskopikoa» (lehenespenez) | Irudi bakarra irudi-eremu osoan |
| «Banaketa horizontala» | Ezkerreko begiarena ezkerreko erdian eta eskuinekoarena eskuineko erdian, horizontalki erdira konprimituak |
| «Estereoskopioa» | Ezkerreko begiarena ezkerreko erdian eta eskuinekoarena eskuineko erdian, konpresiorik gabe |
| «Banaketa bertikala» | Ezkerreko begiarena beheko zerrendan eta eskuinekoarena goiko zerrendan |
| «Anaglifoa» | Biak irudi-eremu osoan, bakoitza bere kolore-kanaletan; anaglifo-betaurreko gorri eta zianekin ikusten da |

Antolamendua berehala aplikatzen da, eta StereoSat abiaraztean erabiltzen den antolamendua da.
[«SBS estereoa»](../pestana-inicio/vision-estereoscopica.md) leihoa (alboz alboko betaurrekoak) irekita
dagoen bitartean, leiho nagusiak irudi bakarra erakusten du.

## Iparraldea goiko erdian

Bikote bat osatzean, StereoSat-ek irudiak biratzen ditu, puntu beraren bi ikuspegien arteko desplazamendua,
erliebea sortzen duena, pantailan horizontala izan dadin. Biraketa horrek lurzoruaren iparraldea beheko erdian utz dezake.

«Iparraldea goiko erdian» aktibatzen baduzu eta iparraldea behean geratzen bada, StereoSat-ek bi irudiak 180° biratzen ditu eta begi bakoitzak ikusten duen irudia trukatzen du,
erliebeak zuzena izaten jarrai dezan. Aukera desgaituta dago lehenespenez. «Iparraldea goiko erdian»
(`north_in_upper_half`) komandoak aktibatu eta desaktibatu egiten du
[komando-koadrotik](../cuadro-de-comandos.md).

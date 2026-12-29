# Geruza bektorialak
<!-- id: stereosat.panel.layers.vectors -->
<!-- origen: 81ab7dd507e1be24d28ceed33dc443eaca3ee8c0 -->

StereoSat-ek GeoPackage bateko (`.gpkg` fitxategia) geometriak marrazten ditu bikote estereoskopikoaren gainean. StereoSat-ek
ez du fitxategia aldatzen. Fitxategiko geometria-taula bakoitza [«Geruzak» paneleko](panel-capas.md) geruza bat da.

## GeoPackage bat kargatzea

1. Sakatu «Gehitu fitxategiak…» «Geruzak» panelean.
2. Hautatu `.gpkg` fitxategia. Irudiak, gainazalen eredu digitalak eta
   GeoPackage fitxategiak aldi berean hauta ditzakezu.
3. Sakatu «Ireki» fitxategi-hautatzailean.

StereoSat-ek fitxategiko geruza guztiak kargatzen ditu, zeintzuk kargatu galdetu gabe. Lehen 20ak erakusten ditu eta gainerakoak
ezkutatuta geratzen dira; haiek ikusteko, markatu dagokien kontrol-laukia edo sakatu «Guztiak» (ikusi
[Geruzak bilatzea eta aldi berean erakustea edo ezkutatzea](#geruzak-bilatzea-eta-aldi-berean-erakustea-edo-ezkutatzea)). Fitxategi batek
dagoeneko geruzak baditu panelean, ez da berriro kargatzen. Bikoterik irekita ez badago, geruzak kargatzen dira baina ez
dira marrazten.

StereoSat-ek puntuak, lerroak eta poligonoen inguruak marrazten ditu. Ez du poligonoen barrualdea betetzen. Kurbak,
gainazal kurbatuak, triangeluak eta triangelu-sare irregularrak baztertzen ditu.

Geruza bakoitzak StereoSat-ek onartzen duen koordenatu-erreferentziako sistema bat (KES) behar du. StereoSat-ek ez ditu
onartutako KESik gabeko geruzak kargatzen, eta «Ezin izan dira bektoreak kargatu» koadroan arrazoia erakusten du.

## Nondik hartzen den puntu bakoitzaren altuera

Puntu bat estereoan marrazteko, StereoSat-ek haren altuera behar du. Altuera fitxategitik (Z koordenatua) edo
lurzorutik hartzen da.

| Fitxategia | StereoSat-ek erabiltzen duen altuera |
|---|---|
| Z du eta altuera elipsoidalak direla adierazten du (elipsoidearen gainean neurtuak) | Fitxategiko Z |
| Z du eta EGM2008 altuerak direla adierazten du (2008ko lurreko grabitazio-ereduaren geoideari dagozkionak) | Fitxategiko Z |
| Z du eta ez du bere sistema bertikala adierazten | «Zer altuera ditu fitxategi honek?» koadroan aukeratzen duzuna: fitxategiko Z edo lurzoruko altuera |
| Ez du Zrik, edo ez du bere sistema bertikala adierazten eta Z guztiak 0 dira | Lurzoruko altuera |
| Ez elipsoidala ez EGM2008 ez den sistema bertikal bat adierazten du | Lurzoruko altuera; errenkadak «fitxategiaren sistema bertikala ez da onartzen» erakusten du |

### Z duen baina sistema bertikalik ez duen fitxategia

StereoSat-ek fitxategi bakoitzeko behin erakusten du «Zer altuera ditu fitxategi honek?» koadroa. Aukeratu erantzun bat eta
sakatu «Ados». «Utzi» sakatzen baduzu, StereoSat-ek ez du fitxategiko geruzarik kargatzen.

| Erantzuna | Noiz aukeratu |
|---|---|
| «Altuera elipsoidalak» (koadroa irekitzean markatuta dago) | Z koordenatuak elipsoidearen gainean neurtzen dira, irudien koefiziente polinomiko arrazionalen (RPC) altuerak bezala, edo geoidearen zuzenketarik gabeko GNSS hargailu batenak bezala (satelite bidezko nabigazioa) |
| «Itsas mailaren gaineko altuerak (EGM2008)» | Z koordenatuak itsas mailaren gaineko altuerak dira, mapetakoak bezala |
| «Ez erabili fitxategiko altuerak: erabili lurzorukoak» | Ez dakizu Z koordenatuen sistema zein den, edo Z koordenatuak ez dira fidagarriak |

### Geruza baten altuerak aldatzea

1. Egin klik eskuineko botoiarekin geruzaren errenkadan.
2. Hautatu «Altuerak».
3. Aukeratu «Fitxategitik: elipsoidalak», «Fitxategitik: EGM2008» edo «Lurzorutik». Lehen bi aukerak ez
   dira agertzen Zrik gabeko geruzetan, ezta sistema bertikalik gabe Z guztiak 0 dituzten geruzetan ere.

EGM2008 altueretarako geoidearen sareta behar da (933 MB). Sareta deskargatuta ez badago, StereoSat-ek
«EGM2008 geoidearen sareta deskargatu gabe» koadroa erakusten du, deskargatzeko aukerarekin. Sareta ezarpenetako
[«Geoidea»](configuracion/geoide.md) atalean ere deskarga daiteke.

### Lurzoruko altuerak

Geruza batek lurzoruko altuerak erabiltzen dituenean, StereoSat-ek honela kalkulatzen du puntu bakoitzaren altuera:

1. Puntu horretan altuera duen kargatutako lehen [gainazalen eredu digitalaren](modelos-digitales-de-superficies.md)
   (GED, altueren sareta) altuera hartzen du.
2. Ezein GEDk altuerarik ez duen tokietan, korrelazioaren bidez kalkulatzen du altuera, hau da, bi irudietan
   lurzoruko xehetasun bera bilatuz.

Korrelazioak hainbat minutu behar izan ditzake. Geruza zatika agertzen da eta errenkadak aurrerapena erakusten du: «altuerak kalkulatzen… %N».
StereoSat-ek banan-banan kalkulatzen ditu geruzak; zain daudenek «altuerak kalkulatzeko zain…» erakusten dute.
GED baten altuerak korrelazioari itxaron gabe erabiltzeko, kargatu eremuko GED bat: StereoSat-ek haren
altuerak erabiltzen ditu. Altuerarik lortzen ez duen tokietan, lerroa etenda geratzen da.

Korrelazioa hastean, StereoSat-ek gehienez behin erakusten du kargatutako fitxategi bakoitzeko «Bektoreen
altuerak kalkulatzen» abisua:

> StereoSat-ek bi irudietatik abiatuta kalkulatzen ditu kargatutako ezein GEDk ematen ez dituen «fitxategiaren izena» fitxategiko altuerak. Bektoreak pixkanaka agertzen dira. Eremuko GED bat kargatzen baduzu, StereoSat-ek haren altuerak erabiltzen ditu.

Itxi abisua «×» botoiarekin.

## Geruzak bilatzea eta aldi berean erakustea edo ezkutatzea

Geruzen zerrendaren gainean bilaketa-koadro bat eta bi botoi daude:

| Elementua | Ekintza |
|---|---|
| «Bilatu geruzak» | Idazten duzun testua izenean duten geruzak bakarrik uzten ditu zerrendan, maiuskulak eta azentuak bereizi gabe. Ez du irudian geruzarik erakusten edo ezkutatzen |
| «Guztiak» | Zerrendako geruza guztiak erakusten ditu |
| «Bat ere ez» | Zerrendako geruza guztiak ezkutatzen ditu |

«Guztiak» eta «Bat ere ez» botoiek ez dute aldatzen bilaketak zerrendatik kanpo utzi dituen geruzen ikusgaitasuna. Adibidez,
sestra-kurbak bakarrik ikusteko:

1. Ezabatu «Bilatu geruzak» koadroko testua eta sakatu «Bat ere ez».
2. Idatzi «Bilatu geruzak» koadroan sestra-kurben geruzen izenaren zati bat, adibidez `kurba`.
3. Sakatu «Guztiak».

Zerrenda osoa berriro ikusteko, ezabatu koadroko testua.

## Geruza baten errenkada

Geruzak irudien azpian eta GEDen gainean agertzen dira, kargatu diren ordenan. Zerrendako lehen geruza
gainerakoen gainean marrazten da.

| Elementua | Ekintza |
|---|---|
| Kontrol-laukia («Erakutsi edo ezkutatu geruza») | Geruza erakutsi edo ezkutatzen du; geruzak kargatuta jarraitzen du |
| Kolore-koadroa («Geruzaren kolorea») | Kolore-hautatzailea irekitzen du |
| Izena | GeoPackage-ko taularen izena. Erakuslea izenaren gainean gelditzean, fitxategiaren bidea, KESa, entitate kopurua eta altuerarik gabeko erpin kopurua erakusten ditu. StereoSat-ek hainbat datum-eraldaketaren artean aukeratu badu (erreferentzia-sistema geodesikoa), aukeratutakoa ere erakusten du |
| Egoera | Entitate kopurua, KESa, altuera mota eta kalkuluaren aurrerapena edo geruza ez marrazteko arrazoia |
| «×» («Kendu geruza») | Geruza kentzen du; ez du fitxategia ezabatzen |
| Laster-menua: «Zoom geruzara» | Ikuspegia geruzara egokitzen du; gaituta dago geruza kalkulatuta badago eta zatiren bat bikotearen barruan badu |
| Laster-menua: «Kolorea…» | Kolore-hautatzailea irekitzen du |
| Laster-menua: «Altuerak» | Geruza marrazteko altuerak nondik hartzen diren aukeratzen du |
| Laster-menua: «Kendu fitxategi honetako geruza guztiak» | GeoPackage bereko geruzak kentzen ditu |
| Klik bikoitza errenkadan | «Zoom geruzara» exekutatzen du |

StereoSat-ek ez ditu gordetzen geruza bakoitzaren ikusgaitasuna, kolorea edo hautatutako altuera-aukera programa ixtean.

## Kolorea eta lodiera

StereoSat-ek GeoPackage-k geruzarako gordetzen duen estilo lehenetsitik hartzen ditu kolorea, lerroaren lodiera eta
puntuaren tamaina (`layer_styles` taula, SLD formatuan, Styled Layer Descriptor). Fitxategiak kolorerik adierazten ez badu,
StereoSat-ek bost koloretako bat esleitzen du. Fitxategiak lodiera edo tamaina pixeletan adierazten ez badu,
StereoSat-ek 2 pixeleko lerroak eta 7 pixeleko puntuak erabiltzen ditu. Lerroaren lodiera 1 eta 10 pixel artekoa da eta puntuaren
tamaina, 3 eta 32 pixel artekoa, muturreko balioak barne.

Kolorea aldatzeko, sakatu errenkadako kolore-koadroa eta aukeratu beste bat. Lodiera ezin da aldatu
StereoSat-en.

«Anaglifoa» antolamenduarekin, StereoSat-ek kolorearen osagai gorria eta berdea marrazten ditu ezker begirako,
eta osagai berdea eta urdina eskuin begirako. Gorri purua ezker begirako bakarrik marrazten da, eta
urdin purua, eskuin begirako bakarrik. Zuria bi begietarako marrazten da.

## Geruza ikusten ez bada

Egiaztatu geruzaren kontrol-laukia markatuta dagoela eta irakurri haren errenkadako egoera. Geruza zerrendan ez badago,
ezabatu «Bilatu geruzak» koadroko testua.

| Errenkadako egoera | Kausa | Konponbidea |
|---|---|---|
| «bikote estereoskopikoa behar da» | Ez dago bikoterik irekita | Ireki bikote bat (ikusi [«Geruzak» panela](panel-capas.md)) |
| «zain…», «irakurtzen…», «kalkulatzen… %N» edo «altuerak kalkulatzen… %N» | StereoSat-ek ez du geruza irakurtzen edo kalkulatzen amaitu | Itxaron |
| «bikotetik kanpo» | Geruzak ez du geometriarik irudien eremuan | Ireki geruzaren eremuko bikote bat, edo egiaztatu fitxategiaren KESa |
| «altuerarik ez: kargatu GED bat» | Geruzak lurzoruko altuerak behar ditu eta StereoSat-ek ezin ditu lortu | Kargatu eremuko GED bat |
| «altuerak ez dira bikotearekin bateragarriak» | StereoSat-ek ezin ditu altuerak bikotearen sistema bertikalera bihurtu | Aukeratu «Lurzorutik» «Altuerak» menuan |
| «sareta deskargatu gabe» | Geruzak EGM2008 altuerak erabiltzen ditu eta geoidearen sareta falta da | Deskargatu sareta [«Geoidea»](configuracion/geoide.md) atalean |
| «ezin izan da kalkulatu» | Geruzaren kalkuluak huts egin du | Gelditu erakuslea errenkadaren gainean xehetasuna irakurtzeko |
| «marraztu gabe: bektoreen mugara iritsi da» | Ikusgai dauden geruzek StereoSat-ek marrazten duen gehieneko tarte kopurua gainditzen dute | Ezkutatu edo kendu beste geruza batzuk |

Errenkadak «zati bat marraztuta: bektoreen mugara iritsi da», «zati bat marraztuta: txartel grafikoak ez du
nahikoa memoria», «N entitate baztertuta» (StereoSat-ek irakurri ezin dituen edo onartzen ez dituen geometriak) eta
«N erpin altuerarik gabe» ere erakuts ditzake.

Fitxategiaren arazoak ez dira errenkadan agertzen, «Ezin izan dira bektoreak kargatu» koadroan baizik:

| Koadroan adierazitako arrazoia | Konponbidea |
|---|---|
| «Beste programa batek … blokeatuta dauka» | Itxi programa hori edo itxaron programak fitxategiaren blokeoa askatu arte, eta gehitu fitxategia berriro |
| «ez du koordenatu-erreferentziako sistema definitzen» | Esleitu KES bat geruzari fitxategia sortu zuen programarekin |
| «koordenatu-erreferentziako sistema ez da onartzen» | Bihurtu geruza StereoSat-ek onartzen duen KES batera |
| «ez da GeoPackage bat», «Ezin da … GeoPackage gisa ireki» edo «Ezin da … GeoPackage fitxategia irakurri» | Egiaztatu fitxategia GeoPackage bat dela eta irakurtzeko baimena duzula |
| «ez du bektore-geruzarik» | Aukeratu geometria-taulak dituen fitxategi bat |

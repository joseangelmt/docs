# Geruza bektorialak
<!-- id: stereosat.panel.layers.vectors -->
<!-- origen: 19ab2cf6e5f1974560ec0dd4f6ee47007dfc3c07 -->

StereoSat-ek GeoPackage bateko (`.gpkg` fitxategia) geometriak marrazten ditu bikote estereoskopikoaren gainean. StereoSat-ek
ez du fitxategia aldatzen. [«Geruzak» panelean](panel-capas.md), fitxategi bakoitza zuhaitz bateko nodo bat da, eta fitxategiko
geometria-taula bakoitza nodo horren barruko geruza bat da. Hainbat fitxategi aldi berean karga ditzakezu.

## GeoPackage bat kargatzea

1. Sakatu «Gehitu fitxategiak…» «Geruzak» panelean.
2. Hautatu `.gpkg` fitxategia. Irudiak, gainazalen eredu digitalak eta
   GeoPackage fitxategiak aldi berean hauta ditzakezu.
3. Sakatu «Ireki» fitxategi-hautatzailean.

StereoSat-ek fitxategiaren izena duen nodo itxi bat gehitzen du panelean. Haren geruzak ikusteko, sakatu nodoaren gezia.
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

Korrelazioak hainbat minutu behar izan ditzake. Geruza zatika agertzen da eta errenkadak aurrerapenarekin batera betetzen den
zirkulu bat erakusten du. Erakuslea zirkuluaren gainean gelditzean, ehunekoa ikusten da.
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
| «Bilatu geruzak» | Idazten duzun testua izenean duten geruzak bakarrik uzten ditu zerrendan, maiuskulak eta minuskulak bereizi gabe eta azentuak kontuan hartu gabe, eta geruza horiek dituzten fitxategien nodoak irekitzen ditu. Ez du irudian geruzarik erakusten edo ezkutatzen |
| «Guztiak» | Zerrendako geruza guztiak markatzen ditu, nodoa itxita duten fitxategietakoak ere bai, baita haien fitxategien kontrol-laukiak ere |
| «Bat ere ez» | Zerrendako geruza guztiei marka kentzen die. Ez ditu fitxategien kontrol-laukiak aldatzen |

«Guztiak» eta «Bat ere ez» botoiek ez dute aldatzen bilaketak zerrendatik kanpo utzi dituen geruzen ikusgaitasuna. Adibidez,
sestra-kurbak bakarrik ikusteko:

1. Ezabatu «Bilatu geruzak» koadroko testua eta sakatu «Bat ere ez».
2. Idatzi «Bilatu geruzak» koadroan sestra-kurben geruzen izenaren zati bat, adibidez `kurba`.
3. Sakatu «Guztiak».

Zerrenda osoa berriro ikusteko, ezabatu koadroko testua. Nodo bakoitza bilaketa egin aurretik zegoen bezala geratzen da berriro,
irekita edo itxita.

## Fitxategi baten errenkada

Fitxategiak irudien azpian eta GEDen gainean agertzen dira, kargatu diren ordenan.

| Elementua | Ekintza |
|---|---|
| Gezia | Nodoa ireki edo ixten du, haren geruzen zerrenda erakusteko edo ezkutatzeko |
| Kontrol-laukia («Erakutsi edo ezkutatu fitxategi honetako markatutako geruzak») | Fitxategiko markatutako geruzak irudian erakutsi edo ezkutatzen ditu. Ez ditu geruzen kontrol-laukiak aldatzen |
| Izena | Fitxategiaren izena. Erakuslea izenaren gainean gelditzean, StereoSat-ek fitxategiaren bidea erakusten du |
| Egoera | Markatutako geruza kopurua eta, ikusgai dagoen geruzaren bat ezin bada marraztu, arrazoia edo abisuak dituzten geruzen kopurua |
| Zirkulua | Fitxategiko ikusgai dauden geruzen kalkuluaren aurrerapena. Biraka dabil aurrerapena % 0 den bitartean, eta % 1etik aurrera betetzen da. Kalkulua amaitzean desagertzen da |
| «×» («Kendu fitxategia») | Fitxategia paneletik kentzen du; ez du diskotik ezabatzen |
| Laster-menua: «Zoom hedadura» | Ikuspegia fitxategiko ikusgai dauden geruzen artean kalkulatuta dauden eta zatiren bat bikotearen barruan dutenetara egokitzen du |
| Laster-menua: «Erakutsi fitxategi honetako geruza guztiak» | Fitxategiko geruza guztiak eta fitxategiaren kontrol-laukia markatzen ditu |
| Laster-menua: «Ezkutatu fitxategi honetako geruza guztiak» | Fitxategiko geruza guztiei marka kentzen die |
| Laster-menua: «Kendu fitxategi honetako geruza guztiak» | Fitxategia paneletik kentzen du, «×» botoiak bezala |
| Laster-menua: «Propietateak…» | Fitxategiaren propietateen koadroa irekitzen du (ikusi [Fitxategi baten edo geruza baten propietateak](#fitxategi-baten-edo-geruza-baten-propietateak)) |
| Klik bikoitza errenkadan | «Zoom hedadura» exekutatzen du |

## Geruza baten errenkada

StereoSat-ek geruza bat marraz dezan, geruzaren eta haren fitxategiaren kontrol-laukiek markatuta egon behar dute. Zerrendako lehen geruza
gainerakoen gainean marrazten da.

| Elementua | Ekintza |
|---|---|
| Kontrol-laukia («Erakutsi edo ezkutatu geruza») | Geruza erakutsi edo ezkutatzen du; geruzak kargatuta jarraitzen du |
| Kolore-koadroa («Geruzaren kolorea») | Kolore-hautatzailea irekitzen du |
| Izena | GeoPackage-ko taularen izena. Erakuslea izenaren gainean gelditzean, fitxategiaren bidea, KESa, entitate kopurua eta altuerarik gabeko erpin kopurua erakusten ditu. StereoSat-ek hainbat datum-eraldaketaren artean aukeratu badu (erreferentzia-sistema geodesikoa), aukeratutakoa ere erakusten du |
| Egoera | Entitate kopurua, KESa, altuera mota eta, geruza marrazten ez bada, arrazoia |
| Zirkulua | Biraka dabil geruzaren irakurketa edo kalkulua egiteke dagoen bitartean edo StereoSat-ek geruza irakurtzen duen bitartean, eta kalkuluak aurrera egin ahala betetzen da. StereoSat-ek geruza kalkulatzen amaitzean desagertzen da. Markatu gabeko geruza batek ez du zirkulurik haren irakurketa edo kalkulua egiteke dagoen bitartean |
| «×» («Kendu geruza») | Geruza kentzen du; ez du fitxategia ezabatzen |
| Laster-menua: «Zoom geruzara» | Ikuspegia geruzara egokitzen du; gaituta dago geruza kalkulatuta badago eta zatiren bat bikotearen barruan badu |
| Laster-menua: «Joan geruza honetako lehen geometriara» | StereoSat-ek bikoteko bi irudien barruan marrazten dituen geruzako geometrien artean, fitxategiko ordenaren arabera lehenengoa den horretan jartzen du kurtsorea. Ez du eskala aldatzen |
| Laster-menua: «Joan geruza honetako azken geometriara» | StereoSat-ek bikoteko bi irudien barruan marrazten dituen geruzako geometrien artean, fitxategiko ordenaren arabera azkena den horretan jartzen du kurtsorea. Ez du eskala aldatzen |
| Laster-menua: «Kolorea…» | Kolore-hautatzailea irekitzen du |
| Laster-menua: «Altuerak» | Geruza marrazteko altuerak nondik hartzen diren aukeratzen du |
| Laster-menua: «Propietateak…» | Geruzaren propietateen koadroa irekitzen du |
| Klik bikoitza errenkadan | «Zoom geruzara» exekutatzen du |

«Joan geruza honetako lehen geometriara» eta «Joan geruza honetako azken geometriara» gaituta daude geruza
kalkulatuta badago, behar izanez gero korrelazio bidezko altuerak barne, eta zatiren bat bikotearen barruan badu. StereoSat-ek altuerarik
ez duten geometriak baztertzen ditu, ez baititu marrazten.

StereoSat-ek ez ditu gordetzen geruza bakoitzaren ikusgaitasuna, kolorea edo hautatutako altuera-aukera programa ixtean.

## Fitxategi baten edo geruza baten propietateak

1. Egin klik eskuineko botoiarekin fitxategiaren edo geruzaren errenkadan.
2. Hautatu «Propietateak…».

Koadroak honako hauek erakusten ditu:

- fitxategiaren bidea;
- KESa;
- entitate kopurua eta zenbat geometria diren puntuak, lerroak edo poligonoak;
- StereoSat-ek erabiltzen duen altuera mota;
- fitxategiko edo geruzako geometrien X, Y eta Z koordenatuen balio minimoak eta maximoak. KESa geografikoa bada, koadroak
  longitudea eta latitudea gradutan erakusten ditu.

Fitxategi baten kasuan, koadroak geruza kopurua eta zenbat dauden markatuta ere erakusten du. Geruzek hainbat KES erabiltzen badituzte,
koadroak KES bakoitzaren koordenatuen balio minimoak eta maximoak bereizita erakusten ditu.

StereoSat-ek fitxategi osoa irakurtzen du koordenatuen balio minimoak eta maximoak kalkulatzeko. Fitxategia handia bada, koadroak
«Fitxategia irakurtzen…» erakusten du StereoSat-ek irakurtzen amaitu arte. Koadroa itxaron gabe itxi dezakezu.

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

Egiaztatu geruzaren kontrol-laukia eta haren fitxategiarena markatuta daudela, eta irakurri geruzaren errenkadako egoera. Geruza
zerrendan ez badago, ireki haren fitxategiaren nodoa eta ezabatu «Bilatu geruzak» koadroko testua.

| Errenkadako egoera | Kausa | Konponbidea |
|---|---|---|
| «bikote estereoskopikoa behar da» | Ez dago bikoterik irekita | Ireki bikote bat (ikusi [«Geruzak» panela](panel-capas.md)) |
| «zain…», «altuerak kalkulatzeko zain…» edo aurrerapen-zirkulu bat | StereoSat-ek ez du geruza irakurtzen edo kalkulatzen amaitu | Itxaron |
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

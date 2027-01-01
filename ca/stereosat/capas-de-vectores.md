# Capes de vectors
<!-- id: stereosat.panel.layers.vectors -->
<!-- origen: 19ab2cf6e5f1974560ec0dd4f6ee47007dfc3c07 -->

StereoSat dibuixa sobre el parell estereoscòpic les geometries d'un GeoPackage (fitxer `.gpkg`). StereoSat
no modifica el fitxer. Al [tauler «Capes»](panel-capas.md), cada fitxer és un node d'un arbre i cada taula
de geometries del fitxer és una capa dins d'aquest node. Pots carregar diversos fitxers alhora.

## Carregar un GeoPackage

1. Prem «Afegeix fitxers…» al tauler «Capes».
2. Selecciona el fitxer `.gpkg`. Pots seleccionar alhora imatges, models digitals de superfícies i
   GeoPackage.
3. Prem «Obre» al selector de fitxers.

StereoSat afegeix al tauler un node tancat amb el nom del fitxer. Per veure'n les capes, prem la fletxa del node.
StereoSat carrega totes les capes del fitxer, sense preguntar quines. Les 20 primeres es mostren i les altres
queden amagades; per veure-les, marca'n la casella o prem «Totes» (vegeu
[Cercar capes i mostrar-les o amagar-les alhora](#cercar-capes-i-mostrar-les-o-amagar-les-alhora)). Un
fitxer que ja té capes al tauler no es torna a carregar. Sense cap parell obert, les capes es carreguen i no
es dibuixen.

StereoSat dibuixa punts, línies i contorns de polígons. No dibuixa el farciment dels polígons. Omet les
corbes, les superfícies corbes, els triangles i les xarxes irregulars de triangles.

Cada capa necessita un sistema de referència de coordenades (SRC) que StereoSat admeti. StereoSat no carrega les
capes sense un SRC admès i mostra el quadre «No s'han pogut carregar els vectors» amb el motiu.

## D'on surt l'alçada de cada punt

Per dibuixar un punt en estèreo, StereoSat necessita la seva alçada. L'alçada surt del fitxer (coordenada Z) o
del terreny.

| El fitxer | Alçada que fa servir StereoSat |
|---|---|
| Té Z i declara que són alçades el·lipsoïdals (mesurades sobre l'el·lipsoide) | La Z del fitxer |
| Té Z i declara que són alçades EGM2008 (referides al geoide del model gravitatori terrestre de 2008) | La Z del fitxer |
| Té Z i no declara el seu sistema vertical | La que triïs al quadre «Quines alçades té aquest fitxer?»: la Z del fitxer o la del terreny |
| No té Z, o no declara el seu sistema vertical i totes les seves Z són 0 | La del terreny |
| Declara un sistema vertical que no és ni el·lipsoïdal ni EGM2008 | La del terreny; la fila mostra «sistema vertical del fitxer no admès» |

### Fitxer amb Z sense sistema vertical

StereoSat mostra una vegada per fitxer el quadre «Quines alçades té aquest fitxer?». Tria una resposta i
prem «D'acord». Si prems «Cancel·la», StereoSat no carrega cap capa del fitxer.

| Resposta | Quan triar-la |
|---|---|
| «Alçades el·lipsoïdals» (marcada en obrir-se el quadre) | Les Z es mesuren sobre l'el·lipsoide, com les alçades dels coeficients polinòmics racionals (RPC) de les imatges, o les d'un receptor GNSS (navegació per satèl·lit) sense correcció de geoide |
| «Alçades sobre el nivell del mar (EGM2008)» | Les Z són alçades sobre el nivell del mar, com les dels mapes |
| «No facis servir les alçades del fitxer: fes servir les del terreny» | No coneixes el sistema de les Z, o les Z no són fiables |

### Canviar les alçades d'una capa

1. Fes clic amb el botó dret a la fila de la capa.
2. Selecciona «Alçades».
3. Tria «Del fitxer: el·lipsoïdals», «Del fitxer: EGM2008» o «Del terreny». Les dues primeres opcions no
   apareixen en una capa sense Z, ni en una capa sense sistema vertical amb totes les seves Z a 0.

Per fer servir alçades EGM2008 cal la reixa del geoide (933 MB). Si la reixa no està baixada, StereoSat
mostra el quadre «La reixa del geoide EGM2008 no està baixada», que ofereix baixar-la. La reixa també es pot
baixar a la secció [«Geoide»](configuracion/geoide.md) de la configuració.

### Alçades del terreny

Quan una capa fa servir les alçades del terreny, StereoSat calcula l'alçada de cada punt així:

1. Pren l'alçada del primer [model digital de superfícies](modelos-digitales-de-superficies.md) (MDS, una
   graella d'alçades) carregat que té alçada en aquell punt.
2. On cap MDS té alçada, calcula l'alçada per correlació, és a dir, buscant el mateix detall del
   terreny a les dues imatges.

La correlació pot trigar uns quants minuts. La capa apareix per parts i la fila mostra un cercle que s'omple a mesura que
avança el càlcul. Quan atures el punter sobre el cercle, es veu el percentatge.
StereoSat calcula les capes d'una en una; les que esperen mostren «a l'espera de calcular les alçades…».
Per fer servir les alçades d'un MDS sense esperar la correlació, carrega un MDS de la zona: StereoSat fa servir les seves
alçades. On no aconsegueix cap alçada, la línia queda interrompuda.

En començar la correlació, StereoSat mostra com a màxim una vegada per fitxer carregat l'avís «Calculant
les alçades dels vectors»:

> StereoSat està calculant, a partir de les dues imatges, les alçades de «nom del fitxer» que no proporciona cap MDS carregat. Els vectors apareixen de mica en mica. Si carregues un MDS de la zona, StereoSat fa servir les seves alçades.

Tanca l'avís amb «×».

## Cercar capes i mostrar-les o amagar-les alhora

Damunt de la llista de capes hi ha un quadre de cerca i dos botons:

| Element | Acció |
|---|---|
| «Cerca capes» | Deixa a la llista només les capes amb un nom que conté el text que escrius, sense distingir majúscules ni accents, i obre els nodes dels fitxers que contenen aquestes capes. No mostra ni amaga cap capa a la imatge |
| «Totes» | Marca totes les capes que són a la llista, també les dels fitxers amb el node tancat, i la casella dels seus fitxers |
| «Cap» | Desmarca totes les capes que són a la llista. No canvia la casella dels fitxers |

«Totes» i «Cap» no canvien la visibilitat de les capes excloses de la llista per la cerca. Per exemple, per veure
només les corbes de nivell:

1. Esborra el text de «Cerca capes» i prem «Cap».
2. Escriu a «Cerca capes» una part del nom de les capes de corbes de nivell, com ara `corba`.
3. Prem «Totes».

Per tornar a veure la llista completa, esborra el text del quadre. Cada node torna a estar obert o tancat, com
estava abans de la cerca.

## Fila d'un fitxer

Els fitxers apareixen sota les imatges i damunt dels MDS, en l'ordre de càrrega.

| Element | Acció |
|---|---|
| Fletxa | Obre o tanca el node per mostrar o amagar la llista de les seves capes |
| Casella («Mostra o amaga les capes marcades d'aquest fitxer») | Mostra o amaga a la imatge les capes marcades del fitxer. No canvia les caselles de les capes |
| Nom | Nom del fitxer. Quan atures el punter sobre el nom, StereoSat mostra el camí del fitxer |
| Estat | Nombre de capes marcades i, si alguna capa visible no es pot dibuixar, el motiu o el nombre de capes amb avisos |
| Cercle | Progrés del càlcul de les capes visibles del fitxer. Gira mentre el progrés és del 0 % i s'omple a partir de l'1 %. Desapareix quan acaba el càlcul |
| «×» («Treu el fitxer») | Treu el fitxer del tauler; no l'esborra del disc |
| Menú contextual: «Zoom extensió» | Ajusta la vista a les capes visibles del fitxer que estan calculades i tenen alguna part dins del parell |
| Menú contextual: «Mostra totes les capes d'aquest fitxer» | Marca totes les capes del fitxer i la casella del fitxer |
| Menú contextual: «Amaga totes les capes d'aquest fitxer» | Desmarca totes les capes del fitxer |
| Menú contextual: «Treu totes les capes d'aquest fitxer» | Treu el fitxer del tauler, com «×» |
| Menú contextual: «Propietats…» | Obre el quadre de propietats del fitxer (vegeu [Propietats d'un fitxer o d'una capa](#propietats-dun-fitxer-o-duna-capa)) |
| Doble clic a la fila | Executa «Zoom extensió» |

## Fila d'una capa

Perquè StereoSat dibuixi una capa, han d'estar marcades la casella de la capa i la del seu fitxer. La primera capa de la llista es dibuixa
damunt de les altres.

| Element | Acció |
|---|---|
| Casella («Mostra o amaga la capa») | Mostra o amaga la capa; la capa continua carregada |
| Quadre de color («Color de la capa») | Obre el selector de color |
| Nom | Nom de la taula del GeoPackage. Quan atures el punter sobre el nom, mostra el camí del fitxer, l'SRC, el nombre d'entitats i el de vèrtexs sense alçada. Si StereoSat ha triat entre diverses transformacions de dàtum (sistema geodèsic de referència), mostra també la triada |
| Estat | Nombre d'entitats, SRC, tipus d'alçades i, si la capa no es dibuixa, el motiu |
| Cercle | Gira mentre la capa està pendent de lectura o de càlcul o StereoSat la llegeix, i s'omple amb el progrés del càlcul. Desapareix quan StereoSat acaba de calcular la capa. Una capa desmarcada pendent de lectura o de càlcul no té cercle |
| «×» («Treu la capa») | Treu la capa; no esborra el fitxer |
| Menú contextual: «Zoom a la capa» | Ajusta la vista a la capa; està habilitada quan la capa està calculada i té alguna part dins del parell |
| Menú contextual: «Ves a la primera geometria d'aquesta capa» | Col·loca el cursor a la primera geometria de la capa, en l'ordre del fitxer, que StereoSat dibuixa dins de les dues imatges del parell. No canvia l'escala |
| Menú contextual: «Ves a l'última geometria d'aquesta capa» | Col·loca el cursor a l'última geometria de la capa, en l'ordre del fitxer, que StereoSat dibuixa dins de les dues imatges del parell. No canvia l'escala |
| Menú contextual: «Color…» | Obre el selector de color |
| Menú contextual: «Alçades» | Tria d'on surten les alçades amb què es dibuixa la capa |
| Menú contextual: «Propietats…» | Obre el quadre de propietats de la capa |
| Doble clic a la fila | Executa «Zoom a la capa» |

«Ves a la primera geometria d'aquesta capa» i «Ves a l'última geometria d'aquesta capa» estan habilitades quan la capa està
calculada, incloses les alçades per correlació si les necessita, i té alguna part dins del parell. StereoSat omet les geometries que no
tenen alçada, perquè no les dibuixa.

StereoSat no desa la visibilitat, el color ni l'opció d'alçades triada per a cada capa en tancar el programa.

## Propietats d'un fitxer o d'una capa

1. Fes clic amb el botó dret a la fila del fitxer o de la capa.
2. Selecciona «Propietats…».

El quadre mostra:

- el camí del fitxer;
- l'SRC;
- el nombre d'entitats, i quantes geometries són punts, línies o polígons;
- el tipus d'alçades que fa servir StereoSat;
- les coordenades mínimes i màximes de X, Y i Z de les geometries del fitxer o de la capa. Si l'SRC és geogràfic, el quadre mostra
  la longitud i la latitud en graus.

En un fitxer, el quadre mostra també el nombre de capes i quantes estan marcades. Si les capes fan servir diversos SRC, el quadre
mostra les coordenades mínimes i màximes de cada SRC per separat.

StereoSat llegeix tot el fitxer per calcular les coordenades mínimes i màximes. Si el fitxer és gran, el quadre
mostra «Llegint el fitxer…» fins que StereoSat acaba de llegir-lo. Pots tancar el quadre sense esperar.

## Color i gruix

StereoSat pren el color, el gruix de línia i la mida del punt de l'estil per defecte que el GeoPackage
desa per a la capa (taula `layer_styles`, en format SLD, Styled Layer Descriptor). Si el fitxer no indica
cap color, StereoSat n'assigna un d'entre cinc colors. Si el fitxer no indica el gruix o la mida en píxels,
StereoSat fa servir línies de 2 píxels i punts de 7 píxels. El gruix de línia va d'1 a 10 píxels i la mida
del punt, de 3 a 32 píxels, amb els extrems inclosos.

Per canviar el color, prem el quadre de color de la fila i tria'n un altre. El gruix no es pot canviar a
StereoSat.

Amb la disposició «Anàglif», StereoSat dibuixa per a l'ull esquerre els components vermell i verd del color
i per a l'ull dret, els components verd i blau. Un vermell pur només es dibuixa per a l'ull esquerre, i un
blau pur, només per al dret. El blanc es dibuixa per als dos ulls.

## Si la capa no es veu

Comprova que estan marcades la casella de la capa i la del seu fitxer, i llegeix l'estat de la fila de la capa. Si la
capa no és a la llista, obre el node del seu fitxer i esborra el text de «Cerca capes».

| Estat de la fila | Causa | Solució |
|---|---|---|
| «cal un parell estereoscòpic» | No hi ha cap parell obert | Obre un parell (vegeu [Tauler «Capes»](panel-capas.md)) |
| «en espera…», «a l'espera de calcular les alçades…» o un cercle de progrés | StereoSat no ha acabat de llegir o de calcular la capa | Espera |
| «fora del parell» | La capa no té geometries a la zona de les imatges | Obre un parell de la zona de la capa, o comprova l'SRC del fitxer |
| «sense alçades: carrega un MDS» | La capa necessita alçades del terreny i StereoSat no les pot obtenir | Carrega un MDS de la zona |
| «alçades no compatibles amb el parell» | StereoSat no pot convertir les alçades al sistema vertical del parell | Tria «Del terreny» a «Alçades» |
| «reixa no baixada» | La capa fa servir alçades EGM2008 i falta la reixa del geoide | Baixa la reixa a [«Geoide»](configuracion/geoide.md) |
| «no s'ha pogut calcular» | Ha fallat el càlcul de la capa | Atura el punter a la fila per llegir-ne el detall |
| «sense dibuixar: límit de vectors assolit» | Les capes visibles superen el nombre màxim de trams que StereoSat dibuixa | Amaga o treu altres capes |

La fila també pot mostrar «dibuixada en part: límit de vectors assolit», «dibuixada en part: falta
memòria de la targeta gràfica», «N entitats omeses» (geometries que StereoSat no pot llegir o no admet) i
«N vèrtexs sense alçada».

Els problemes del fitxer no apareixen a la fila, sinó al quadre «No s'han pogut carregar els vectors»:

| Motiu del quadre | Solució |
|---|---|
| «està bloquejat per un altre programa» | Tanca aquest programa o espera que el programa alliberi el bloqueig del fitxer i torna a afegir el fitxer |
| «no defineix el seu sistema de referència de coordenades» | Assigna un SRC a la capa amb el programa que va crear el fitxer |
| «el seu sistema de referència de coordenades no és admès» | Converteix la capa a un SRC admès per StereoSat |
| «no és un GeoPackage», «no es pot obrir com a GeoPackage» o «No es pot llegir el GeoPackage» | Comprova que el fitxer és un GeoPackage i que tens permís per llegir-lo |
| «no té capes de vectors» | Tria un fitxer amb taules de geometries |

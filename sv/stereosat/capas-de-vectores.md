# Vektorlager
<!-- id: stereosat.panel.layers.vectors -->
<!-- origen: 81ab7dd507e1be24d28ceed33dc443eaca3ee8c0 -->

StereoSat ritar geometrierna i ett GeoPackage (en `.gpkg`-fil) ovanpå stereoparet. StereoSat
ändrar inte filen. Varje geometritabell i filen är ett lager i [panelen ”Lager”](panel-capas.md).

## Läs in ett GeoPackage

1. Klicka på ”Lägg till filer…” i panelen ”Lager”.
2. Välj `.gpkg`-filen. Du kan välja bilder, digitala ytmodeller och
   GeoPackage samtidigt.
3. Klicka på ”Öppna” i filväljaren.

StereoSat läser in alla lager i filen utan att fråga vilka. De 20 första visas och de övriga
döljs. Om du vill visa dolda lager markerar du kryssrutorna för dessa lager eller klickar på ”Alla” (se
[Sök lager och visa eller dölj dem samtidigt](#sök-lager-och-visa-eller-dölj-dem-samtidigt)). En
fil som redan har lager i panelen läses inte in igen. Om inget stereopar är öppet läses lagren in men
ritas inte.

StereoSat ritar punkter, linjer och polygonernas konturer. Polygonerna fylls inte. Programmet utelämnar
kurvor, krökta ytor, trianglar och oregelbundna triangelnät.

Varje lager behöver ett koordinatreferenssystem (CRS) som StereoSat stöder. StereoSat läser inte in
lager utan ett CRS som stöds och visar dialogrutan ”Vektorerna kunde inte läsas in” med orsaken.

## Varifrån höjden för varje punkt kommer

För att rita en punkt i stereo behöver StereoSat dess höjd. Höjden hämtas från filen (Z-koordinaten) eller
från terrängen.

| Filen | Höjd som StereoSat använder |
|---|---|
| Har Z och anger att värdena är höjder över ellipsoiden (mätta från ellipsoiden) | Filens Z |
| Har Z och anger att värdena är EGM2008-höjder (relaterade till geoiden i jordens gravitationsmodell från 2008) | Filens Z |
| Har Z men anger inte sitt vertikala system | Den du väljer i dialogrutan ”Vilka höjder har denna fil?”: filens Z eller terrängens höjd |
| Saknar Z, eller anger inte sitt vertikala system och alla Z är 0 | Terrängens höjd |
| Anger ett vertikalt system som varken avser höjder över ellipsoiden eller EGM2008-höjder | Terrängens höjd; raden visar ”filens vertikala system stöds inte” |

### Fil med Z utan vertikalt system

StereoSat visar dialogrutan ”Vilka höjder har denna fil?” en gång per fil. Välj ett svar och
klicka på ”OK”. Om du klickar på ”Avbryt” läser StereoSat inte in något lager från filen.

| Svar | När du ska välja det |
|---|---|
| ”Höjder över ellipsoiden” (markerat när dialogrutan öppnas) | Z-värdena mäts från ellipsoiden, som höjderna i bildernas rationella polynomkoefficienter (RPC) eller från en GNSS-mottagare (satellitnavigering) utan geoidkorrigering |
| ”Höjder över havet (EGM2008)” | Z-värdena är höjder över havet, som på kartor |
| ”Använd inte filens höjder: använd terrängens höjder” | Du känner inte till Z-värdenas system, eller värdena är inte tillförlitliga |

### Ändra ett lagers höjder

1. Högerklicka på lagrets rad.
2. Välj ”Höjder”.
3. Välj ”Från filen: över ellipsoiden”, ”Från filen: EGM2008” eller ”Från terrängen”. De två första alternativen
   visas inte för lager utan Z eller för lager utan vertikalt system där alla Z är 0.

För EGM2008-höjder behövs geoidmodellen i rutnät (933 MB). Om rutnätet inte har hämtats visar StereoSat
dialogrutan ”Geoidmodellen i rutnät för EGM2008 har inte hämtats”, där du kan välja att hämta det. Du kan också
hämta rutnätet i avsnittet [”Geoid”](configuracion/geoide.md) i inställningarna.

### Terränghöjder

När ett lager använder terränghöjder beräknar StereoSat varje punkts höjd så här:

1. Hämtar höjden från den första inlästa [digitala ytmodellen](modelos-digitales-de-superficies.md) (DSM, ett
   rutnät med höjdvärden) som har ett höjdvärde vid punkten.
2. Där ingen DSM har ett höjdvärde beräknas höjden genom bildmatchning, det vill säga genom att söka efter samma detalj i
   terrängen i båda bilderna.

Bildmatchningen kan ta flera minuter. Lagret visas i delar och raden visar förloppet: ”beräknar höjderna… N %”.
StereoSat beräknar ett lager i taget. Lager som väntar visar ”väntar på att beräkna höjderna…”.
Om du vill använda höjder från en DSM utan att vänta på bildmatchningen läser du in en DSM för området. StereoSat använder höjderna från den inlästa
digitala ytmodellen. Där ingen höjd kan bestämmas blir det ett avbrott i linjen.

När bildmatchningen börjar visar StereoSat meddelandet ”Beräknar vektorernas höjder”
högst en gång per inläst fil:

> StereoSat beräknar utifrån de två bilderna de höjder i ”filnamn” som ingen inläst digital ytmodell tillhandahåller. Vektorerna visas gradvis. Om du läser in en digital ytmodell för området använder StereoSat dess höjder.

Stäng meddelandet med ”×”.

## Sök lager och visa eller dölj dem samtidigt

Ovanför lagerlistan finns ett sökfält och två knappar:

| Element | Åtgärd |
|---|---|
| ”Sök lager” | Visar bara lager vars namn innehåller texten du skriver, utan hänsyn till stora och små bokstäver eller accenter. Visar eller döljer inga lager i bilden |
| ”Alla” | Visar alla lager som finns i listan |
| ”Inga” | Döljer alla lager som finns i listan |

”Alla” och ”Inga” ändrar inte synligheten för lager som sökningen har filtrerat bort från listan. Om du till exempel vill visa
bara höjdkurvor:

1. Radera texten i ”Sök lager” och klicka på ”Inga”.
2. Skriv en del av namnet på lagren med höjdkurvor i ”Sök lager”, till exempel `höjdkurva`.
3. Klicka på ”Alla”.

Radera texten i fältet för att visa hela listan igen.

## Ett lagers rad

Lagren visas under bilderna och ovanför de digitala ytmodellerna i den ordning de lästes in. Det första lagret i
listan ritas ovanpå de övriga.

| Element | Åtgärd |
|---|---|
| Kryssruta (”Visa eller dölj lagret”) | Visar eller döljer lagret; lagret är fortfarande inläst |
| Färgruta (”Lagerfärg”) | Öppnar färgväljaren |
| Namn | Namnet på tabellen i GeoPackage-filen. När du håller pekaren över namnet visas filens sökväg, CRS, antalet objekt och antalet brytpunkter utan höjd. Om StereoSat har valt mellan flera datumtransformationer (transformationer mellan geodetiska referenssystem) visas också den valda transformationen |
| Status | Antal objekt, CRS, typ av höjder och beräkningsförlopp eller orsaken till att lagret inte ritas |
| ”×” (”Ta bort lagret”) | Tar bort lagret; filen raderas inte |
| Snabbmeny: ”Visa hela lagret” | Anpassar vyn till lagret; är tillgängligt när lagret är beräknat och någon del av det ligger inom stereoparet |
| Snabbmeny: ”Färg…” | Öppnar färgväljaren |
| Snabbmeny: ”Höjder” | Väljer varifrån höjderna som används för att rita lagret hämtas |
| Snabbmeny: ”Ta bort alla lager från denna fil” | Tar bort lagren från samma GeoPackage |
| Dubbelklick på raden | Kör ”Visa hela lagret” |

StereoSat sparar inte synligheten, färgen eller det valda höjdalternativet för något lager när programmet stängs.

## Färg och tjocklek

StereoSat hämtar färg, linjetjocklek och punktstorlek från den standardstil som GeoPackage-filen
sparar för lagret (tabellen `layer_styles`, i formatet SLD, Styled Layer Descriptor). Om filen inte anger
någon färg tilldelar StereoSat lagret en av fem färger. Om filen inte anger tjocklek eller storlek i pixlar
använder StereoSat linjer på 2 pixlar och punkter på 7 pixlar. Linjetjockleken är mellan 1 och 10 pixlar och
punktstorleken mellan 3 och 32 pixlar, inklusive gränsvärdena.

Om du vill ändra färgen klickar du på radens färgruta och väljer en annan. Tjockleken kan inte ändras i
StereoSat.

Med layouten ”Anaglyf” ritar StereoSat färgens röda och gröna komponenter för vänster öga
och dess gröna och blå komponenter för höger öga. En rent röd färg ritas bara för vänster öga och en
rent blå färg bara för höger öga. Vitt ritas för båda ögonen.

## Om lagret inte syns

Kontrollera att lagrets kryssruta är markerad och läs statusen på dess rad. Om lagret inte finns i listan
raderar du texten i ”Sök lager”.

| Status på raden | Orsak | Åtgärd |
|---|---|---|
| ”kräver ett stereopar” | Inget stereopar är öppet | Öppna ett stereopar (se [Panelen ”Lager”](panel-capas.md)) |
| ”väntar…”, ”läser…”, ”beräknar… N %” eller ”beräknar höjderna… N %” | StereoSat har inte läst in eller beräknat lagret färdigt | Vänta |
| ”utanför stereoparet” | Lagret saknar geometrier inom bildernas område | Öppna ett stereopar för lagrets område eller kontrollera filens CRS |
| ”inga höjder: läs in en digital ytmodell” | Lagret behöver terränghöjder som StereoSat inte kan hämta eller beräkna | Läs in en DSM för området |
| ”höjderna är inte kompatibla med stereoparet” | StereoSat kan inte omvandla höjderna till stereoparets vertikala system | Välj ”Från terrängen” under ”Höjder” |
| ”rutnätet har inte hämtats” | Lagret använder EGM2008-höjder och geoidmodellen i rutnät saknas | Hämta rutnätet under [”Geoid”](configuracion/geoide.md) |
| ”kunde inte beräknas” | Beräkningen av lagret misslyckades | Håll pekaren över raden för att läsa detaljerna |
| ”inte ritat: vektorgränsen nådd” | De synliga lagren överskrider det högsta antal linjesegment som StereoSat ritar | Dölj eller ta bort andra lager |

Raden kan också visa ”delvis ritat: vektorgränsen nådd”, ”delvis ritat: för lite grafikminne”,
”N objekt utelämnade” (geometrier som StereoSat inte kan läsa eller inte stöder) och
”N brytpunkter utan höjd”.

Problem med filen visas inte på raden utan i dialogrutan ”Vektorerna kunde inte läsas in”:

| Orsak i dialogrutan | Åtgärd |
|---|---|
| ”är låst av ett annat program” | Stäng det programmet eller vänta tills programmet släpper låsningen av filen och lägg till filen igen |
| ”koordinatreferenssystemet är inte definierat” | Tilldela lagret ett CRS med programmet som skapade filen |
| ”koordinatreferenssystemet stöds inte” | Konvertera lagret till ett CRS som StereoSat stöder |
| ”är inte ett GeoPackage”, ”kan inte öppnas som GeoPackage” eller ”GeoPackage-filen … kan inte läsas” | Kontrollera att filen är ett GeoPackage och att du har behörighet att läsa den |
| ”saknar vektorlager” | Välj en fil med geometritabeller |

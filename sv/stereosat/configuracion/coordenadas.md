# Koordinater
<!-- id: stereosat.config.coordenadas -->
<!-- origen: 0e31ae31a2c40f071595625b8477ac35adb6d686 -->

Avsnittet ”Koordinater” styr vilka koordinater för markören som StereoSat visar längst ned till
vänster ovanpå bilden. Markören är terrängpunkten vid det centrala mätmärket. Koordinaterna visas bara när ett
stereopar är öppet.

<!-- captura: texto de coordenadas «UTM» y altura elipsoidal con el sufijo del MDS sobre la imagen -->

## Horisontella koordinater

1. Välj ett alternativ under ”Horisontella koordinater”.

| Alternativ | Visar |
|---|---|
| ”Ingen” | Ingenting |
| ”Geografiska koordinater (WGS 84)” | Longitud och latitud i grader med 7 decimaler, i det globala geodetiska systemet från 1984 |
| ”UTM” (standard) | Öst- och nordkoordinat i meter med 3 decimaler samt namnet på systemet för projektionen Universal Transverse Mercator |
| ”Pixel på nivå 0” | Rad och kolumn i varje bild vid full upplösning, med 1 decimal |

## Höjd

1. Välj ett alternativ under ”Höjd”.

| Alternativ | Visar |
|---|---|
| ”Ingen” | Ingenting |
| ”Över ellipsoiden” (standard) | Höjden i meter över WGS 84-ellipsoiden, med 3 decimaler |
| ”Ortometrisk (EGM2008)” | Höjden i meter över geoiden EGM2008 (jordens gravitationsmodell från 2008), med 3 decimaler |

Ortometrisk höjd kräver [geoidmodellen i rutnät](geoide.md). Utan den visar StereoSat ”Geoidmodellen i rutnät för EGM2008 har inte hämtats (se Inställningar… → Geoid)”.

När [”Projicera Z”](../pestana-inicio/raton.md) är aktiverat slutar höjden med ”(DSM)” om den kommer från en
digital ytmodell eller med ”(bildmatchning)” om StereoSat beräknar den genom att jämföra de två bilderna. Ett värde som
inte kan beräknas visas som ”—”.

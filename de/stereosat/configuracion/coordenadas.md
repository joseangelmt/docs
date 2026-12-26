# Koordinaten
<!-- id: stereosat.config.coordenadas -->
<!-- origen: 0e31ae31a2c40f071595625b8477ac35adb6d686 -->

Im Abschnitt „Koordinaten“ wählen Sie, welche Cursorkoordinaten StereoSat unten links über dem Bild anzeigt.
Der Cursor ist der Geländepunkt an der mittigen Messmarke. Koordinaten werden nur angezeigt, wenn ein Paar
geöffnet ist.

<!-- captura: texto de coordenadas «UTM» y altura elipsoidal con el sufijo del MDS sobre la imagen -->

## Horizontale Koordinaten

1. Wählen Sie unter „Horizontale Koordinaten“ eine Option.

| Option | Anzeige |
|---|---|
| „Keine“ | Keine Anzeige |
| „Geografisch (WGS 84)“ | Länge und Breite in Grad mit 7 Nachkommastellen im World Geodetic System 1984 |
| „UTM“ (Standard) | Ostwert und Nordwert in Metern mit 3 Nachkommastellen sowie der Name des Koordinatensystems der Universalen Transversalen Mercator-Projektion |
| „Pixel der Stufe 0“ | Zeile und Spalte in jedem Bild bei voller Auflösung mit 1 Nachkommastelle |

## Höhe

1. Wählen Sie unter „Höhe“ eine Option.

| Option | Anzeige |
|---|---|
| „Keine“ | Keine Anzeige |
| „Ellipsoidisch“ (Standard) | Die Höhe in Metern über dem WGS 84-Ellipsoid mit 3 Nachkommastellen |
| „Orthometrisch (EGM2008)“ | Die Höhe in Metern über dem Geoid EGM2008 (Erdgravitationsmodell von 2008) mit 3 Nachkommastellen |

Die orthometrische Höhe benötigt das [Geoidgitter](geoide.md). Ohne dieses zeigt StereoSat „EGM2008-Gitter
nicht heruntergeladen (siehe Einstellungen… → Geoid)“ an.

Wenn [„Z projizieren“](../pestana-inicio/raton.md) aktiviert ist, steht hinter der Höhe „(DOM)“, wenn sie
aus einem digitalen Oberflächenmodell stammt, oder „(Bildkorrelation)“, wenn StereoSat sie durch den
Vergleich der beiden Bilder berechnet. Ein Wert, der sich nicht berechnen lässt, wird als „—“ angezeigt.

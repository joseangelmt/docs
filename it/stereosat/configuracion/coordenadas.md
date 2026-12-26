# Coordinate
<!-- id: stereosat.config.coordenadas -->
<!-- origen: 0e31ae31a2c40f071595625b8477ac35adb6d686 -->

La sezione «Coordinate» permette di scegliere quali coordinate del cursore StereoSat mostra sull'immagine, in basso a
sinistra. Il cursore è il punto del terreno indicato dalla marca centrale. Le coordinate vengono mostrate solo con una
coppia aperta.

<!-- captura: texto de coordenadas «UTM» y altura elipsoidal con el sufijo del MDS sobre la imagen -->

## Coordinate orizzontali

1. Scegli un'opzione in «Coordinate orizzontali».

| Opzione | Mostra |
|---|---|
| «Nessuna» | Nulla |
| «Geografiche (WGS 84)» | Longitudine e latitudine in gradi con 7 decimali, nel sistema geodetico mondiale del 1984 |
| «UTM» (predefinita) | Est e nord in metri con 3 decimali e il nome del sistema della proiezione Universale Trasversa di Mercatore |
| «Pixel del livello 0» | Riga e colonna in ogni immagine a piena risoluzione, con 1 decimale |

## Quota

1. Scegli un'opzione in «Quota».

| Opzione | Mostra |
|---|---|
| «Nessuna» | Nulla |
| «Ellissoidica» (predefinita) | La quota in metri sull'ellissoide WGS 84, con 3 decimali |
| «Ortometrica (EGM2008)» | La quota in metri sul geoide EGM2008 (modello gravitazionale terrestre del 2008), con 3 decimali |

La quota ortometrica richiede la griglia del [geoide](geoide.md). Senza di essa, StereoSat mostra «Griglia EGM2008
non scaricata (vedi Impostazioni… → Geoide)».

Con [«Proietta Z»](../pestana-inicio/raton.md) attivo, la quota termina con «(DSM)» se proviene da un modello
digitale delle superfici o con «(correlazione)» se StereoSat la calcola confrontando le due immagini. Un valore che
non può essere calcolato viene mostrato come «—».

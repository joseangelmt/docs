# Coordenadas
<!-- id: stereosat.config.coordenadas -->

La sección «Coordenadas» elige qué coordenadas del cursor muestra StereoSat sobre la imagen, abajo a la
izquierda. El cursor es el punto del terreno de la marca central. Las coordenadas se muestran solo con un
par abierto.

<!-- captura: texto de coordenadas «UTM» y altura elipsoidal con el sufijo del MDS sobre la imagen -->

## Coordenadas horizontales

1. Elige una opción en «Coordenadas horizontales».

| Opción | Muestra |
|---|---|
| «Ninguna» | Nada |
| «Geográficas (WGS 84)» | Longitud y latitud en grados con 7 decimales, en el sistema geodésico mundial de 1984 |
| «UTM» (por defecto) | Este y norte en metros con 3 decimales y el nombre del sistema de la proyección Universal Transversa de Mercator |
| «Píxel del nivel 0» | Fila y columna en cada imagen a resolución completa, con 1 decimal |

## Altura

1. Elige una opción en «Altura».

| Opción | Muestra |
|---|---|
| «Ninguna» | Nada |
| «Elipsoidal» (por defecto) | La altura en metros sobre el elipsoide WGS 84, con 3 decimales |
| «Ortométrica (EGM2008)» | La altura en metros sobre el geoide EGM2008 (modelo gravitatorio terrestre de 2008), con 3 decimales |

La altura ortométrica necesita la malla del [geoide](geoide.md). Sin ella, StereoSat muestra «Malla EGM2008
no descargada (ver Configuración… → Geoide)».

Con [«Proyectar Z»](../pestana-inicio/raton.md) activado, la altura termina en «(MDS)» si la da un modelo
digital de superficies o en «(correlación)» si StereoSat la calcula comparando las dos imágenes. Un valor que
no se puede calcular se muestra como «—».

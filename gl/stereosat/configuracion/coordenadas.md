# Coordenadas
<!-- id: stereosat.config.coordenadas -->
<!-- origen: 0e31ae31a2c40f071595625b8477ac35adb6d686 -->

A sección «Coordenadas» escolle que coordenadas do cursor mostra StereoSat sobre a imaxe, abaixo á
esquerda. O cursor é o punto do terreo da marca central. As coordenadas móstranse só cunha
parella aberta.

<!-- captura: texto de coordenadas «UTM» y altura elipsoidal con el sufijo del MDS sobre la imagen -->

## Coordenadas horizontais

1. Escolle unha opción en «Coordenadas horizontais».

| Opción | Mostra |
|---|---|
| «Ningunha» | Nada |
| «Xeográficas (WGS 84)» | Lonxitude e latitude en graos con 7 decimais, no sistema xeodésico mundial de 1984 |
| «UTM» (por defecto) | Leste e norte en metros con 3 decimais e o nome do sistema da proxección Universal Transversa de Mercator |
| «Píxel do nivel 0» | Fila e columna en cada imaxe a resolución completa, con 1 decimal |

## Altura

1. Escolle unha opción en «Altura».

| Opción | Mostra |
|---|---|
| «Ningunha» | Nada |
| «Elipsoidal» (por defecto) | A altura en metros sobre o elipsoide WGS 84, con 3 decimais |
| «Ortométrica (EGM2008)» | A altura en metros sobre o xeoide EGM2008 (modelo gravitatorio terrestre de 2008), con 3 decimais |

A altura ortométrica necesita a malla do [xeoide](geoide.md). Sen ela, StereoSat mostra «Malla EGM2008
non descargada (ver Configuración… → Xeoide)».

Con [«Proxectar Z»](../pestana-inicio/raton.md) activado, a altura remata en «(MDS)» se a dá un modelo
dixital de superficies ou en «(correlación)» se StereoSat a calcula comparando as dúas imaxes. Un valor que
non se pode calcular móstrase como «—».

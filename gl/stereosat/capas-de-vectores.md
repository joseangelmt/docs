# Capas de vectores
<!-- id: stereosat.panel.layers.vectors -->
<!-- origen: 19ab2cf6e5f1974560ec0dd4f6ee47007dfc3c07 -->

StereoSat debuxa sobre a parella estereoscópica as xeometrías dun GeoPackage (ficheiro `.gpkg`). StereoSat
non modifica o ficheiro. No [panel «Capas»](panel-capas.md), cada ficheiro é un nodo dunha árbore e cada táboa
de xeometrías do ficheiro é unha capa dentro dese nodo. Podes cargar varios ficheiros á vez.

## Cargar un GeoPackage

1. Preme «Engadir ficheiros…» no panel «Capas».
2. Selecciona o ficheiro `.gpkg`. Podes seleccionar á vez imaxes, modelos dixitais de superficies e
   GeoPackage.
3. Preme «Abrir» no selector de ficheiros.

StereoSat engade ao panel un nodo pechado co nome do ficheiro. Para ver as súas capas, preme a frecha do nodo.
StereoSat carga todas as capas do ficheiro, sen preguntar cales. As 20 primeiras móstranse e as demais
quedan ocultas; para velas, marca a súa caixa de verificación ou preme «Todas» (ver
[Buscar capas e mostralas ou ocultalas á vez](#buscar-capas-e-mostralas-ou-ocultalas-á-vez)). Un
ficheiro que xa ten capas no panel non se volve cargar. Sen unha parella aberta, as capas cárganse e non
se debuxan.

StereoSat debuxa puntos, liñas e contornos de polígonos. Non debuxa o recheo dos polígonos. Omite as
curvas, as superficies curvas, os triángulos e as redes irregulares de triángulos.

Cada capa necesita un sistema de referencia de coordenadas (SRC) que StereoSat admita. StereoSat non carga as
capas sen un SRC admitido e mostra o cadro «Non se puideron cargar os vectores» co motivo.

## De onde sae a altura de cada punto

Para debuxar un punto en estéreo, StereoSat necesita a súa altura. A altura sae do ficheiro (coordenada Z) ou
do terreo.

| O ficheiro | Altura que usa StereoSat |
|---|---|
| Ten Z e declara que son alturas elipsoidais (medidas sobre o elipsoide) | A Z do ficheiro |
| Ten Z e declara que son alturas EGM2008 (referidas ao xeoide do modelo gravitatorio terrestre de 2008) | A Z do ficheiro |
| Ten Z e non declara o seu sistema vertical | A que escollas no cadro «Que alturas ten este ficheiro?»: a Z do ficheiro ou a do terreo |
| Non ten Z, ou non declara o seu sistema vertical e todas as súas Z son 0 | A do terreo |
| Declara un sistema vertical que non é nin elipsoidal nin EGM2008 | A do terreo; a fila mostra «sistema vertical do ficheiro non admitido» |

### Ficheiro con Z sen sistema vertical

StereoSat mostra unha vez por ficheiro o cadro «Que alturas ten este ficheiro?». Escolle unha resposta e
preme «Aceptar». Se premes «Cancelar», StereoSat non carga ningunha capa do ficheiro.

| Resposta | Cando escollela |
|---|---|
| «Alturas elipsoidais» (marcada ao abrirse o cadro) | As Z mídense sobre o elipsoide, como as alturas dos coeficientes polinómicos racionais (RPC) das imaxes, ou as dun receptor GNSS (navegación por satélite) sen corrección de xeoide |
| «Alturas sobre o nivel do mar (EGM2008)» | As Z son alturas sobre o nivel do mar, como as dos mapas |
| «Non usar as alturas do ficheiro: usar as do terreo» | Non coñeces o sistema das Z, ou as Z non son fiables |

### Cambiar as alturas dunha capa

1. Fai clic co botón dereito na fila da capa.
2. Selecciona «Alturas».
3. Escolle «Do ficheiro: elipsoidais», «Do ficheiro: EGM2008» ou «Do terreo». As dúas primeiras opcións non
   aparecen nunha capa sen Z, nin nunha capa sen sistema vertical con todas as súas Z a 0.

Para as alturas EGM2008 necesítase a malla do xeoide (933 MB). Se a malla non está descargada, StereoSat
mostra o cadro «Malla do xeoide EGM2008 non descargada», que ofrece descargala. A malla tamén se pode
descargar na sección [«Xeoide»](configuracion/geoide.md) da configuración.

### Alturas do terreo

Cando unha capa usa as alturas do terreo, StereoSat calcula a altura de cada punto así:

1. Toma a altura do primeiro [modelo dixital de superficies](modelos-digitales-de-superficies.md) (MDS, unha
   grella de alturas) cargado que ten altura nese punto.
2. Onde ningún MDS ten altura, calcula a altura por correlación, é dicir, buscando o mesmo detalle do
   terreo nas dúas imaxes.

A correlación pode tardar varios minutos. A capa aparece por partes e a fila mostra un círculo que se enche co
progreso. Ao deter o punteiro sobre o círculo, vese a porcentaxe.
StereoSat calcula as capas dunha en unha; as que agardan mostran «á espera de calcular as alturas…».
Para usar as alturas dun MDS sen agardar pola correlación, carga un MDS da zona: StereoSat usa as súas
alturas. Onde non consegue ningunha altura, a liña queda interrompida.

Ao comezar a correlación, StereoSat mostra como máximo unha vez por ficheiro cargado o aviso «Calculando
as alturas dos vectores»:

> StereoSat está calculando, a partir das dúas imaxes, as alturas de «nome do ficheiro» que non proporciona ningún MDS cargado. Os vectores aparecen pouco a pouco. Se cargas un MDS da zona, StereoSat usa as súas alturas.

Pecha o aviso con «×».

## Buscar capas e mostralas ou ocultalas á vez

Enriba da lista de capas hai un cadro de busca e dous botóns:

| Elemento | Acción |
|---|---|
| «Buscar capas» | Deixa na lista só as capas cuxo nome contén o texto que escribes, sen distinguir maiúsculas nin acentos, e abre os nodos dos ficheiros que conteñen esas capas. Non mostra nin oculta ningunha capa na imaxe |
| «Todas» | Marca todas as capas que están na lista, tamén as dos ficheiros cuxo nodo está pechado, e a caixa de verificación dos seus ficheiros |
| «Ningunha» | Desmarca todas as capas que están na lista. Non cambia a caixa de verificación dos ficheiros |

«Todas» e «Ningunha» non cambian a visibilidade das capas que a busca deixou fóra da lista. Por exemplo, para ver
só as curvas de nivel:

1. Borra o texto de «Buscar capas» e preme «Ningunha».
2. Escribe en «Buscar capas» unha parte do nome das capas de curvas de nivel, como `curva`.
3. Preme «Todas».

Para volver ver a lista completa, borra o texto do cadro. Cada nodo volve estar aberto ou pechado, como
estaba antes da busca.

## Fila dun ficheiro

Os ficheiros aparecen debaixo das imaxes e enriba dos MDS, na orde de carga.

| Elemento | Acción |
|---|---|
| Frecha | Abre ou pecha o nodo para mostrar ou ocultar a lista das súas capas |
| Caixa de verificación («Mostrar ou ocultar as capas marcadas deste ficheiro») | Mostra ou oculta na imaxe as capas marcadas do ficheiro. Non cambia as caixas de verificación das capas |
| Nome | Nome do ficheiro. Ao deter o punteiro sobre o nome, StereoSat mostra a ruta do ficheiro |
| Estado | Número de capas marcadas e, se algunha capa visible non se pode debuxar, o motivo ou o número de capas con avisos |
| Círculo | Progreso do cálculo das capas visibles do ficheiro. Xira mentres o progreso é do 0 % e énchese a partir do 1 %. Desaparece cando remata o cálculo |
| «×» («Quitar o ficheiro») | Quita o ficheiro do panel; non o borra do disco |
| Menú contextual: «Zoom extensión» | Axusta a vista ás capas visibles do ficheiro que están calculadas e teñen algunha parte dentro da parella |
| Menú contextual: «Mostrar todas as capas deste ficheiro» | Marca todas as capas do ficheiro e a caixa de verificación do ficheiro |
| Menú contextual: «Ocultar todas as capas deste ficheiro» | Desmarca todas as capas do ficheiro |
| Menú contextual: «Quitar todas as capas deste ficheiro» | Quita o ficheiro do panel, como «×» |
| Menú contextual: «Propiedades…» | Abre o cadro de propiedades do ficheiro (ver [Propiedades dun ficheiro ou dunha capa](#propiedades-dun-ficheiro-ou-dunha-capa)) |
| Dobre clic na fila | Executa «Zoom extensión» |

## Fila dunha capa

Para que StereoSat debuxe unha capa, teñen que estar marcadas a caixa de verificación da capa e a do seu ficheiro. A primeira capa da lista debúxase
enriba das demais.

| Elemento | Acción |
|---|---|
| Caixa de verificación («Mostrar ou ocultar a capa») | Mostra ou oculta a capa; a capa segue cargada |
| Cadro de cor («Cor da capa») | Abre o selector de cor |
| Nome | Nome da táboa do GeoPackage. Ao deter o punteiro sobre o nome, mostra a ruta do ficheiro, o SRC, o número de entidades e o de vértices sen altura. Se StereoSat escolleu entre varias transformacións de datum (sistema xeodésico de referencia), mostra tamén a escollida |
| Estado | Número de entidades, SRC, tipo de alturas e, se a capa non se debuxa, o motivo |
| Círculo | Xira mentres a capa está pendente de lectura ou de cálculo ou StereoSat a le, e énchese co progreso do cálculo. Desaparece cando StereoSat remata de calcular a capa. Unha capa desmarcada pendente de lectura ou de cálculo non ten círculo |
| «×» («Quitar a capa») | Quita a capa; non borra o ficheiro |
| Menú contextual: «Zoom á capa» | Axusta a vista á capa; está activada cando a capa está calculada e ten algunha parte dentro da parella |
| Menú contextual: «Ir á primeira xeometría desta capa» | Coloca o cursor na primeira xeometría da capa, na orde do ficheiro, que StereoSat debuxa dentro das dúas imaxes da parella. Non cambia a escala |
| Menú contextual: «Ir á última xeometría desta capa» | Coloca o cursor na última xeometría da capa, na orde do ficheiro, que StereoSat debuxa dentro das dúas imaxes da parella. Non cambia a escala |
| Menú contextual: «Cor…» | Abre o selector de cor |
| Menú contextual: «Alturas» | Escolle de onde saen as alturas coas que se debuxa a capa |
| Menú contextual: «Propiedades…» | Abre o cadro de propiedades da capa |
| Dobre clic na fila | Executa «Zoom á capa» |

«Ir á primeira xeometría desta capa» e «Ir á última xeometría desta capa» están activadas cando a capa está
calculada, incluídas as alturas por correlación se as necesita, e ten algunha parte dentro da parella. StereoSat omite as xeometrías que non
teñen altura, porque non as debuxa.

Ao pechar StereoSat, o programa non garda a visibilidade, a cor nin a opción de alturas escollida para cada capa.

## Propiedades dun ficheiro ou dunha capa

1. Fai clic co botón dereito na fila do ficheiro ou da capa.
2. Selecciona «Propiedades…».

O cadro mostra:

- a ruta do ficheiro;
- o SRC;
- o número de entidades, e cantas xeometrías son puntos, liñas ou polígonos;
- o tipo de alturas que usa StereoSat;
- as coordenadas mínimas e máximas de X, Y e Z das xeometrías do ficheiro ou da capa. Se o SRC é xeográfico, o cadro mostra
  a lonxitude e a latitude en graos.

Nun ficheiro, o cadro mostra tamén o número de capas e cantas están marcadas. Se as capas usan varios SRC, o cadro
mostra as coordenadas mínimas e máximas de cada SRC por separado.

StereoSat le todo o ficheiro para calcular as coordenadas mínimas e máximas. Se o ficheiro é grande, o cadro
mostra «Lendo o ficheiro…» ata que StereoSat remata de lelo. Podes pechar o cadro sen agardar.

## Cor e grosor

StereoSat toma a cor, o grosor de liña e o tamaño do punto do estilo predeterminado que o GeoPackage
garda para a capa (táboa `layer_styles`, en formato SLD, Styled Layer Descriptor). Se o ficheiro non indica
unha cor, StereoSat asigna unha de cinco cores. Se o ficheiro non indica o grosor ou o tamaño en píxeles,
StereoSat usa liñas de 2 píxeles e puntos de 7 píxeles. O grosor de liña vai de 1 a 10 píxeles e o tamaño
do punto, de 3 a 32 píxeles, cos extremos incluídos.

Para cambiar a cor, preme o cadro de cor da fila e escolle outra. O grosor non se pode cambiar en
StereoSat.

Coa disposición «Anaglifo», StereoSat debuxa para o ollo esquerdo os compoñentes vermello e verde da cor
e para o ollo dereito, os compoñentes verde e azul. Un vermello puro só se debuxa para o ollo esquerdo, e un
azul puro, só para o dereito. O branco debúxase para os dous ollos.

## Se a capa non se ve

Comproba que están marcadas a caixa de verificación da capa e a do seu ficheiro, e le o estado da fila da capa. Se a
capa non está na lista, abre o nodo do seu ficheiro e borra o texto de «Buscar capas».

| Estado da fila | Causa | Solución |
|---|---|---|
| «precisa unha parella estereoscópica» | Non hai unha parella aberta | Abre unha parella (ver [Panel «Capas»](panel-capas.md)) |
| «en espera…», «á espera de calcular as alturas…» ou un círculo de progreso | StereoSat non rematou de ler ou de calcular a capa | Agarda |
| «fóra da parella» | A capa non ten xeometrías na zona das imaxes | Abre unha parella da zona da capa, ou comproba o SRC do ficheiro |
| «sen alturas: carga un MDS» | A capa necesita alturas do terreo e StereoSat non pode obtelas | Carga un MDS da zona |
| «alturas non compatibles coa parella» | StereoSat non pode converter as alturas ao sistema vertical da parella | Escolle «Do terreo» en «Alturas» |
| «malla non descargada» | A capa usa alturas EGM2008 e falta a malla do xeoide | Descarga a malla en [«Xeoide»](configuracion/geoide.md) |
| «non se puido calcular» | Fallou o cálculo da capa | Detén o punteiro na fila para ler o detalle |
| «sen debuxar: límite de vectores alcanzado» | As capas visibles superan o número máximo de tramos que StereoSat debuxa | Oculta ou quita outras capas |

A fila tamén pode mostrar «debuxada en parte: límite de vectores alcanzado», «debuxada en parte: falta
memoria da tarxeta gráfica», «N entidades omitidas» (xeometrías que StereoSat non pode ler ou non admite) e
«N vértices sen altura».

Os problemas do ficheiro non aparecen na fila, senón no cadro «Non se puideron cargar os vectores»:

| Motivo do cadro | Solución |
|---|---|
| «está bloqueado por outro programa» | Pecha ese programa ou espera a que o programa libere o bloqueo do ficheiro e volve engadir o ficheiro |
| «non define o seu sistema de referencia de coordenadas» | Asigna un SRC á capa co programa que creou o ficheiro |
| «o seu sistema de referencia de coordenadas non está admitido» | Converte a capa a un SRC admitido por StereoSat |
| «non é un GeoPackage», «non se pode abrir como GeoPackage» ou «Non se pode ler o GeoPackage» | Comproba que o ficheiro é un GeoPackage e que tes permiso para lelo |
| «non ten capas de vectores» | Escolle un ficheiro con táboas de xeometrías |

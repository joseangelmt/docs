# Camadas de vetores
<!-- id: stereosat.panel.layers.vectors -->
<!-- origen: 19ab2cf6e5f1974560ec0dd4f6ee47007dfc3c07 -->

O StereoSat desenha sobre o par estereoscópico as geometrias de um GeoPackage (ficheiro `.gpkg`). O StereoSat
não modifica o ficheiro. No [painel «Camadas»](panel-capas.md), cada ficheiro é um nó de uma árvore e cada tabela
de geometrias do ficheiro é uma camada dentro desse nó. Pode carregar vários ficheiros ao mesmo tempo.

## Carregar um GeoPackage

1. Prima «Adicionar ficheiros…» no painel «Camadas».
2. Selecione o ficheiro `.gpkg`. Pode selecionar ao mesmo tempo imagens, modelos digitais de superfície e
   GeoPackage.
3. Prima «Abrir» no seletor de ficheiros.

O StereoSat adiciona ao painel um nó fechado com o nome do ficheiro. Para ver as suas camadas, prima a seta do nó.
O StereoSat carrega todas as camadas do ficheiro, sem perguntar quais. As 20 primeiras ficam visíveis e as restantes
ficam ocultas; para as ver, marque a respetiva caixa de verificação ou prima «Todas» (ver
[Pesquisar camadas e mostrar ou ocultar em conjunto](#pesquisar-camadas-e-mostrar-ou-ocultar-em-conjunto)). Um
ficheiro que já tenha camadas no painel não volta a ser carregado. Sem um par aberto, as camadas são carregadas mas não
são desenhadas.

O StereoSat desenha pontos, linhas e contornos de polígonos. Não desenha o preenchimento dos polígonos. Omite as
curvas, as superfícies curvas, os triângulos e as redes irregulares de triângulos.

Cada camada precisa de um sistema de referência de coordenadas (SRC) suportado pelo StereoSat. O StereoSat não carrega as
camadas sem um SRC suportado e apresenta a caixa «Não foi possível carregar os vetores» com o motivo.

## De onde vem a altura de cada ponto

Para desenhar um ponto em estéreo, o StereoSat precisa da sua altura. A altura vem do ficheiro (coordenada Z) ou
do terreno.

| O ficheiro | Altura que o StereoSat usa |
|---|---|
| Tem Z e declara que são alturas elipsoidais (medidas em relação ao elipsoide) | A Z do ficheiro |
| Tem Z e declara que são alturas EGM2008 (referidas ao geoide do modelo gravitacional terrestre de 2008) | A Z do ficheiro |
| Tem Z e não declara o seu sistema vertical | A que escolher na caixa «Que alturas tem este ficheiro?»: a Z do ficheiro ou a do terreno |
| Não tem Z, ou não declara o seu sistema vertical e todas as suas Z são 0 | A do terreno |
| Declara um sistema vertical que não é elipsoidal nem EGM2008 | A do terreno; a linha mostra «sistema vertical do ficheiro não suportado» |

### Ficheiro com Z sem sistema vertical

O StereoSat apresenta uma vez por ficheiro a caixa «Que alturas tem este ficheiro?». Escolha uma resposta e
prima «OK». Se premir «Cancelar», o StereoSat não carrega nenhuma camada do ficheiro.

| Resposta | Quando escolher |
|---|---|
| «Alturas elipsoidais» (selecionada ao abrir a caixa) | As Z são medidas em relação ao elipsoide, como as alturas dos coeficientes polinomiais racionais (RPC) das imagens, ou as de um recetor GNSS (navegação por satélite) sem correção do geoide |
| «Alturas acima do nível do mar (EGM2008)» | As Z são alturas acima do nível do mar, como as dos mapas |
| «Não utilizar as alturas do ficheiro: utilizar as do terreno» | Não conhece o sistema das Z, ou as Z não são fiáveis |

### Alterar as alturas de uma camada

1. Clique com o botão direito na linha da camada.
2. Selecione «Alturas».
3. Escolha «Do ficheiro: elipsoidais», «Do ficheiro: EGM2008» ou «Do terreno». As duas primeiras opções não
   aparecem numa camada sem Z, nem numa camada sem sistema vertical com todas as suas Z a 0.

Para as alturas EGM2008 é necessária a grelha do geoide (933 MB). Se a grelha não estiver transferida, o StereoSat
apresenta a caixa «Grelha do geoide EGM2008 não transferida», que permite transferi-la. Também pode
transferir a grelha na secção [«Geoide»](configuracion/geoide.md) da configuração.

### Alturas do terreno

Quando uma camada usa as alturas do terreno, o StereoSat calcula a altura de cada ponto da seguinte forma:

1. Usa a altura do primeiro [modelo digital de superfície](modelos-digitales-de-superficies.md) (MDS, uma
   grelha de alturas) carregado que tem uma altura nesse ponto.
2. Onde nenhum MDS tem uma altura, calcula-a por correlação, ou seja, procurando o mesmo pormenor do
   terreno nas duas imagens.

A correlação pode demorar vários minutos. A camada aparece por partes e a linha mostra um círculo que se preenche à medida que
o cálculo avança. Ao manter o ponteiro sobre o círculo, é apresentada a percentagem.
O StereoSat calcula as camadas uma de cada vez; as que aguardam mostram «à espera de calcular as alturas…».
Para usar as alturas de um MDS sem esperar pela correlação, carregue um MDS da zona: o StereoSat usa as suas
alturas. Onde não consegue obter nenhuma altura, a linha fica interrompida.

Ao iniciar a correlação, o StereoSat apresenta, no máximo uma vez por ficheiro carregado, o aviso «A calcular
as alturas dos vetores»:

> O StereoSat está a calcular, a partir das duas imagens, as alturas de «nome do ficheiro» que nenhum MDS carregado fornece. Os vetores aparecem gradualmente. Se carregar um MDS da zona, o StereoSat utiliza as suas alturas.

Feche o aviso com «×».

## Pesquisar camadas e mostrar ou ocultar em conjunto

Por cima da lista de camadas há uma caixa de pesquisa e dois botões:

| Elemento | Ação |
|---|---|
| «Pesquisar» | Mantém na lista apenas as camadas cujo nome contém o texto que escreve, sem distinguir maiúsculas de minúsculas nem acentos, e abre os nós dos ficheiros que contêm essas camadas. Não mostra nem oculta nenhuma camada na imagem |
| «Todas» | Marca todas as camadas que estão na lista, incluindo as dos ficheiros cujo nó está fechado, e a caixa de verificação dos respetivos ficheiros |
| «Nenhuma» | Desmarca todas as camadas que estão na lista. Não altera a caixa de verificação dos ficheiros |

«Todas» e «Nenhuma» não alteram a visibilidade das camadas que a pesquisa deixou de fora da lista. Por exemplo, para ver
apenas as curvas de nível:

1. Apague o texto de «Pesquisar» e prima «Nenhuma».
2. Escreva em «Pesquisar» uma parte do nome das camadas de curvas de nível, como `curva`.
3. Prima «Todas».

Para voltar a ver a lista completa, apague o texto da caixa. Cada nó volta a ficar aberto ou fechado, conforme
estava antes da pesquisa.

## Linha de um ficheiro

Os ficheiros aparecem por baixo das imagens e por cima dos MDS, pela ordem de carregamento.

| Elemento | Ação |
|---|---|
| Seta | Abre ou fecha o nó para mostrar ou ocultar a lista das suas camadas |
| Caixa de verificação («Mostrar ou ocultar as camadas marcadas deste ficheiro») | Mostra ou oculta na imagem as camadas marcadas do ficheiro. Não altera as caixas de verificação das camadas |
| Nome | Nome do ficheiro. Ao manter o ponteiro sobre o nome, o StereoSat apresenta o caminho do ficheiro |
| Estado | Número de camadas marcadas e, se alguma camada visível não puder ser desenhada, o motivo ou o número de camadas com avisos |
| Círculo | Progresso do cálculo das camadas visíveis do ficheiro. Gira enquanto o progresso está nos 0 % e preenche-se a partir de 1 %. Desaparece quando o cálculo termina |
| «×» («Remover o ficheiro») | Remove o ficheiro do painel; não o elimina do disco |
| Menu de contexto: «Zoom à extensão» | Ajusta a vista às camadas visíveis do ficheiro que estão calculadas e têm alguma parte dentro do par |
| Menu de contexto: «Mostrar todas as camadas deste ficheiro» | Marca todas as camadas do ficheiro e a caixa de verificação do ficheiro |
| Menu de contexto: «Ocultar todas as camadas deste ficheiro» | Desmarca todas as camadas do ficheiro |
| Menu de contexto: «Remover todas as camadas deste ficheiro» | Remove o ficheiro do painel, como «×» |
| Menu de contexto: «Propriedades…» | Abre a caixa de propriedades do ficheiro (ver [Propriedades de um ficheiro ou de uma camada](#propriedades-de-um-ficheiro-ou-de-uma-camada)) |
| Duplo clique na linha | Executa «Zoom à extensão» |

## Linha de uma camada

Para que o StereoSat desenhe uma camada, devem estar marcadas a caixa de verificação da camada e a do respetivo ficheiro. A primeira camada da lista é desenhada
por cima das restantes.

| Elemento | Ação |
|---|---|
| Caixa de verificação («Mostrar ou ocultar a camada») | Mostra ou oculta a camada; a camada continua carregada |
| Caixa de cor («Cor da camada») | Abre o seletor de cor |
| Nome | Nome da tabela do GeoPackage. Ao manter o ponteiro sobre o nome, mostra o caminho do ficheiro, o SRC, o número de elementos e o de vértices sem altura. Se o StereoSat tiver escolhido entre várias transformações de datum (sistema geodésico de referência), mostra também a escolhida |
| Estado | Número de elementos, SRC, tipo de alturas e, se a camada não for desenhada, o motivo |
| Círculo | Gira enquanto a camada está pendente de leitura ou de cálculo ou o StereoSat a lê, e preenche-se com o progresso do cálculo. Desaparece quando o StereoSat termina de calcular a camada. Uma camada desmarcada pendente de leitura ou de cálculo não tem círculo |
| «×» («Remover a camada») | Remove a camada; não elimina o ficheiro |
| Menu de contexto: «Zoom à camada» | Ajusta a vista à camada; está ativada quando a camada está calculada e tem alguma parte dentro do par |
| Menu de contexto: «Ir para a primeira geometria desta camada» | Coloca o cursor na primeira geometria da camada, pela ordem do ficheiro, que o StereoSat desenha dentro das duas imagens do par. Não altera a escala |
| Menu de contexto: «Ir para a última geometria desta camada» | Coloca o cursor na última geometria da camada, pela ordem do ficheiro, que o StereoSat desenha dentro das duas imagens do par. Não altera a escala |
| Menu de contexto: «Cor…» | Abre o seletor de cor |
| Menu de contexto: «Alturas» | Escolhe de onde vêm as alturas usadas para desenhar a camada |
| Menu de contexto: «Propriedades…» | Abre a caixa de propriedades da camada |
| Duplo clique na linha | Executa «Zoom à camada» |

«Ir para a primeira geometria desta camada» e «Ir para a última geometria desta camada» estão ativadas quando a camada está
calculada, incluindo as alturas por correlação se forem necessárias, e tem alguma parte dentro do par. O StereoSat omite as geometrias que não
têm altura, porque não as desenha.

Ao fechar o StereoSat, o programa não guarda a visibilidade, a cor nem a opção de alturas escolhida para cada camada.

## Propriedades de um ficheiro ou de uma camada

1. Clique com o botão direito na linha do ficheiro ou da camada.
2. Selecione «Propriedades…».

A caixa mostra:

- o caminho do ficheiro;
- o SRC;
- o número de elementos e quantas geometrias são pontos, linhas ou polígonos;
- o tipo de alturas que o StereoSat usa;
- as coordenadas mínimas e máximas de X, Y e Z das geometrias do ficheiro ou da camada. Se o SRC for geográfico, a caixa mostra
  a longitude e a latitude em graus.

No caso de um ficheiro, a caixa mostra também o número de camadas e quantas estão marcadas. Se as camadas usarem vários SRC, a caixa
mostra as coordenadas mínimas e máximas de cada SRC em separado.

O StereoSat lê todo o ficheiro para calcular as coordenadas mínimas e máximas. Se o ficheiro for grande, a caixa
mostra «A ler o ficheiro…» até o StereoSat terminar a leitura. Pode fechar a caixa sem esperar.

## Cor e espessura

O StereoSat usa a cor, a espessura de linha e o tamanho do ponto do estilo predefinido que o GeoPackage
guarda para a camada (tabela `layer_styles`, em formato SLD, Styled Layer Descriptor). Se o ficheiro não indicar
uma cor, o StereoSat atribui uma de cinco cores. Se o ficheiro não indicar a espessura ou o tamanho em píxeis,
o StereoSat usa linhas de 2 píxeis e pontos de 7 píxeis. A espessura de linha vai de 1 a 10 píxeis e o tamanho
do ponto, de 3 a 32 píxeis, incluindo os extremos.

Para alterar a cor, prima a caixa de cor da linha e escolha outra. Não é possível alterar a espessura no
StereoSat.

Com a disposição «Anaglifo», o StereoSat desenha para o olho esquerdo os componentes vermelho e verde da cor
e para o olho direito, os componentes verde e azul. Um vermelho puro só é desenhado para o olho esquerdo, e um
azul puro, só para o direito. O branco é desenhado para os dois olhos.

## Se a camada não estiver visível

Verifique se estão marcadas a caixa de verificação da camada e a do respetivo ficheiro, e leia o estado da linha da camada. Se a
camada não estiver na lista, abra o nó do respetivo ficheiro e apague o texto de «Pesquisar».

| Estado da linha | Causa | Solução |
|---|---|---|
| «necessita de um par estereoscópico» | Não há um par aberto | Abra um par (ver [Painel «Camadas»](panel-capas.md)) |
| «em espera…», «à espera de calcular as alturas…» ou um círculo de progresso | O StereoSat ainda não terminou de ler ou de calcular a camada | Aguarde |
| «fora do par» | A camada não tem geometrias na zona das imagens | Abra um par da zona da camada, ou verifique o SRC do ficheiro |
| «sem alturas: carregue um MDS» | A camada precisa de alturas do terreno e o StereoSat não consegue obtê-las | Carregue um MDS da zona |
| «alturas não compatíveis com o par» | O StereoSat não consegue converter as alturas para o sistema vertical do par | Escolha «Do terreno» em «Alturas» |
| «grelha não transferida» | A camada usa alturas EGM2008 e falta a grelha do geoide | Transfira a grelha em [«Geoide»](configuracion/geoide.md) |
| «não foi possível calcular» | O cálculo da camada falhou | Mantenha o ponteiro sobre a linha para ler os detalhes |
| «não desenhada: limite de vetores atingido» | As camadas visíveis ultrapassam o número máximo de segmentos que o StereoSat desenha | Oculte ou remova outras camadas |

A linha também pode mostrar «desenhada em parte: limite de vetores atingido», «desenhada em parte: falta
memória da placa gráfica», «N elementos omitidos» (geometrias que o StereoSat não consegue ler ou não suporta) e
«N vértices sem altura».

Os problemas do ficheiro não aparecem na linha, mas sim na caixa «Não foi possível carregar os vetores»:

| Motivo da caixa | Solução |
|---|---|
| «está bloqueado por outro programa» | Feche esse programa ou aguarde que o programa liberte o bloqueio do ficheiro e adicione novamente o ficheiro |
| «não define o seu sistema de referência de coordenadas» | Atribua um SRC à camada com o programa que criou o ficheiro |
| «o seu sistema de referência de coordenadas não é suportado» | Converta a camada para um SRC suportado pelo StereoSat |
| «não é um GeoPackage», «Não é possível abrir … como GeoPackage» ou «Não é possível ler o GeoPackage» | Verifique se o ficheiro é um GeoPackage e se tem permissão para o ler |
| «não tem camadas de vetores» | Escolha um ficheiro com tabelas de geometrias |

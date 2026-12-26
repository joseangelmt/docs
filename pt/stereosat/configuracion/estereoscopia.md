# Estereoscopia
<!-- id: stereosat.config.estereoscopia -->
<!-- origen: 8b5f4755f6a0ab695d3bfcc155cb879c1f896c49 -->

A secção «Estereoscopia» permite escolher como a janela principal apresenta as duas imagens de um par (um par são duas
imagens do mesmo terreno, uma para cada olho).

## Disposição

Escolha uma opção em «Disposição».

| Opção | Como são apresentadas as imagens |
|---|---|
| «Monoscópica» (por predefinição) | Uma única imagem em toda a área da imagem |
| «Divisão horizontal» | A do olho esquerdo na metade esquerda e a do direito na metade direita, comprimidas horizontalmente para metade |
| «Estereoscópio» | A do olho esquerdo na metade esquerda e a do direito na metade direita, sem compressão |
| «Divisão vertical» | A do olho esquerdo na faixa inferior e a do direito na faixa superior |
| «Anaglifo» | As duas em toda a área da imagem, cada uma nos seus canais de cor; vê-se com óculos anáglifos vermelhos e ciano |

A disposição é aplicada de imediato e é a que o StereoSat usa no arranque. Enquanto a janela
de [«Estéreo SBS»](../pestana-inicio/vision-estereoscopica.md) (óculos lado a lado) estiver aberta, a janela
principal mostra uma única imagem.

## Norte na metade superior

Ao formar um par, o StereoSat roda as imagens para que o desfasamento entre as duas vistas de um mesmo
ponto, que produz o relevo, seja horizontal no ecrã. Essa rotação pode deixar o norte do terreno na metade inferior.

Se ativar «Norte na metade superior» e o norte ficar em baixo, o StereoSat roda as duas imagens 180° e troca a imagem que cada olho vê, de modo que o
relevo se mantém correto. A opção está desativada por predefinição. O comando «Norte na metade
superior» (`north_in_upper_half`) ativa-a e desativa-a a partir da [caixa de
comandos](../cuadro-de-comandos.md).

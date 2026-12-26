# Estereoscopía
<!-- id: stereosat.config.estereoscopia -->
<!-- origen: 8b5f4755f6a0ab695d3bfcc155cb879c1f896c49 -->

A sección «Estereoscopía» escolle como debuxa a xanela principal as dúas imaxes dunha parella (unha parella son dúas
imaxes do mesmo terreo, unha para cada ollo).

## Disposición

Escolle unha opción en «Disposición».

| Opción | Como se debuxan as imaxes |
|---|---|
| «Monoscópica» (por defecto) | Unha soa imaxe en toda a zona da imaxe |
| «Dividido horizontal» | A do ollo esquerdo na metade esquerda e a do dereito na metade dereita, comprimidas horizontalmente á metade |
| «Estereoscopio» | A do ollo esquerdo na metade esquerda e a do dereito na metade dereita, sen compresión |
| «Dividido vertical» | A do ollo esquerdo na franxa inferior e a do dereito na franxa superior |
| «Anaglifo» | As dúas en toda a zona da imaxe, cada unha nas súas canles de cor; vese con lentes anaglifo vermello e cian |

A disposición aplícase no momento e é a disposición coa que arranca StereoSat. Mentres a xanela
de [«Estéreo SBS»](../pestana-inicio/vision-estereoscopica.md) (lentes lado a lado) está aberta, a xanela
principal mostra unha soa imaxe.

## Norte na metade superior

Ao formar unha parella, StereoSat xira as imaxes para que o desprazamento entre as dúas vistas dun mesmo
punto, que produce o relevo, sexa horizontal na pantalla. Ese xiro pode deixar o norte do terreo na metade inferior.

Se activas «Norte na metade superior» e o norte queda abaixo, StereoSat xira as dúas imaxes 180° e cambia cal ve cada ollo, de xeito que o
relevo segue sendo correcto. A opción está desactivada por defecto. O comando «Norte na metade
superior» (`north_in_upper_half`) actívaa e desactívaa desde o [cadro de
comandos](../cuadro-de-comandos.md).

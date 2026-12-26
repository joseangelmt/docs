# Atallos de teclado
<!-- id: stereosat.config.atajos -->
<!-- origen: 19dd4059f1dadc9d894164a86b558ef7b9779db2 -->

A sección «Atallos de teclado» asigna teclas aos comandos. Un atallo pode ser unha combinación, como
Ctrl+K, ou dúas combinacións seguidas, como Ctrl+K e despois Ctrl+L. Os atallos predeterminados están na táboa
do [cadro de comandos](../cuadro-de-comandos.md).

<!-- captura: sección «Atajos de teclado» con la casilla «Combinación», el campo «Comando», el botón «Asignar» y la tabla -->

A táboa mostra «Comando», «Nome do comando», «Atallo», «Predeterminado» e «Nota». A nota indica se o atallo
predeterminado non se aplica porque entra en conflito con outro atallo. «Buscar por comando, nome do comando ou teclas»
filtra a táboa.

## Asignar un atallo

1. Fai clic na caixa «Combinación» e preme as teclas. Para un atallo de dous pasos, preme a continuación
   a segunda combinación.
2. Escolle o comando en «Comando».
3. Preme «Asignar».
4. Se as teclas xa pertencen a outro comando, confirma en «Substituír o atallo?» con «Substituír».

O botón «Borrar a combinación» baleira a caixa.

## Botóns de cada fila

| Botón | Acción |
|---|---|
| «Seleccionar este comando para capturar un atallo» | Leva o comando ao campo «Comando» |
| «Quitar este atallo» | Deixa o comando sen ese atallo |
| «Restablecer os atallos deste comando ao seu atallo predeterminado» | Recupera o atallo predeterminado |

Os cambios aplícanse sen reiniciar StereoSat.

## Teclas especiais

- F1 é o atallo predeterminado do comando `help`, que abre a axuda. Podes asignar outro atallo ao comando `help` ou quitar o atallo dese comando.
- Esc sen Ctrl nin Alt non pode ser o segundo paso dun atallo, porque cancela a espera do segundo paso.
- O primeiro paso dun atallo de dous pasos non pode ser á vez un atallo dun paso.
- Sen Ctrl nin Alt, algunhas teclas úsaas o ribbon para moverse por el co teclado. Se as asignas, o
  ribbon deixa de recibilas.

Os atallos non actúan mentres escribes nunha caixa de texto ou hai un cadro ou un menú aberto. O atallo de
`help` si actúa neses casos se é unha tecla de función (F1 a F24) ou unha combinación con Ctrl ou Alt que non se
use para editar texto. As combinacións usadas para editar texto, como Ctrl+C, quedan excluídas.

# Stereoscopia
<!-- id: stereosat.config.estereoscopia -->
<!-- origen: 8b5f4755f6a0ab695d3bfcc155cb879c1f896c49 -->

La sezione «Stereoscopia» permette di scegliere come la finestra principale visualizza le due immagini di una coppia (una coppia è formata da due
immagini dello stesso terreno, una per ciascun occhio).

## Disposizione

Scegli un'opzione in «Disposizione».

| Opzione | Come vengono visualizzate le immagini |
|---|---|
| «Monoscopica» (predefinita) | Una sola immagine in tutta l'area dell'immagine |
| «Divisione orizzontale» | Quella dell'occhio sinistro nella metà sinistra e quella del destro nella metà destra, compresse orizzontalmente a metà |
| «Stereoscopio» | Quella dell'occhio sinistro nella metà sinistra e quella del destro nella metà destra, senza compressione |
| «Divisione verticale» | Quella dell'occhio sinistro nella fascia inferiore e quella del destro nella fascia superiore |
| «Anaglifo» | Entrambe in tutta l'area dell'immagine, ciascuna nei propri canali di colore; si osserva con occhiali anaglifi rossi e ciano |

La disposizione viene applicata subito ed è quella usata all'avvio di StereoSat. Mentre la finestra
«[Stereo SBS](../pestana-inicio/vision-estereoscopica.md)» (occhiali side-by-side) è aperta, la finestra
principale mostra una sola immagine.

## Nord nella metà superiore

Quando forma una coppia, StereoSat ruota le immagini affinché lo spostamento tra le due viste di uno stesso
punto, che produce il rilievo, sia orizzontale sullo schermo. Questa rotazione può lasciare il nord del terreno nella metà inferiore.

Se attivi «Nord nella metà superiore» e il nord si trova in basso, StereoSat ruota entrambe le immagini di 180° e scambia l'immagine vista da ciascun occhio, in modo che il
rilievo rimanga corretto. L'opzione è disattivata per impostazione predefinita. Il comando «Nord nella metà
superiore» (`north_in_upper_half`) la attiva e la disattiva dalla [casella dei
comandi](../cuadro-de-comandos.md).

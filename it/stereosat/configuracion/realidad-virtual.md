# Realtà virtuale
<!-- id: stereosat.config.realidad-virtual -->
<!-- origen: 140d1011073bf7a16b36b401468a48b60f0c732e -->

La sezione «Realtà virtuale» regola la finestra che il comando [«Finestra
VR»](../pestana-inicio/vision-estereoscopica.md) (VR, realtà virtuale) mostra nel visore per la realtà virtuale. La
finestra è piatta e rimane fissa nella stanza.

| Opzione | Intervallo | Valore predefinito | Effetto |
|---|---|---|---|
| «Larghezza della finestra (m)» | Da 0,3 a 3 metri, estremi inclusi | 1 | La larghezza della finestra; l'altezza è pari a 9/16 della larghezza |
| «Distanza (m)» | Da 0,5 a 5 metri, estremi inclusi | 1,2 | La distanza dalla testa al centro della finestra quando la centri |
| «Passthrough» | Attivo o disattivo | Attivo | Mostra la stanza intorno alla finestra |

«Passthrough» (la visualizzazione dell'ambiente reale attraverso il visore) funziona se il visore e il relativo ambiente di esecuzione
OpenXR (lo standard di Khronos per la realtà virtuale) lo supportano. Se l'ultimo visore usato non lo supporta,
la descrizione dell'opzione lo segnala.

Le modifiche si applicano anche a una sessione in corso. Per riposizionare la finestra davanti alla testa, usa
«Ricentra finestra VR».

# Asetukset
<!-- id: stereosat.config -->
<!-- origen: ad65ca2148eb1f828a2f8849c123b4003ad1948d -->

”Asetukset”-ikkuna kokoaa yhteen StereoSatin asetukset. Muutokset tulevat voimaan heti ja tallentuvat;
niitä ei tarvitse vahvistaa painikkeella.

## Ikkunan avaaminen

1. Paina otsikkorivin ”Asetukset”-painiketta, jossa on hammasrattaan kuva.

Ikkunan voi avata myös suorittamalla komennon ”Asetukset…” (`settings`)
[komentoruudusta](../cuadro-de-comandos.md). Ikkuna avautuu ensimmäiseen osioon.

<!-- captura: ventana «Configuración» con el menú de secciones y la sección «Estereoscopía» -->

## Osiot

| Osio | Sisältö |
|---|---|
| [”Stereoskopia”](estereoscopia.md) | Kahden kuvan asettelu ja pohjoisen pitäminen yläpuoliskossa |
| [”Koordinaatit”](coordenadas.md) | Kuvan päällä näytettävät koordinaatit |
| [”Virtuaalitodellisuus”](realidad-virtual.md) | Virtuaalitodellisuusikkunan koko ja etäisyys |
| [”Lasit rinnakkaiskuville”](gafas-lado-a-lado.md) | Stereolasien näyttö ja asettelu |
| [”Hiiret”](ratones.md) | Kunkin hiiren toiminto ja kaappausviesti |
| [”Pikanäppäimet”](atajos.md) | Kunkin komennon pikanäppäin |
| [”Geoidi”](geoide.md) | EGM2008-geoidihilan lataaminen (ellipsoidisten korkeuksien ja geoidista mitattujen korkeuksien erotus) |
| [”Lisenssit”](licencias.md) | Tietokoneen rekisteröinti ja laajennusten lisenssit |
| [”Tietoja”](acerca-de.md) | Versio, tuki ja kolmansien osapuolten lisenssit |

Asetukset tallennetaan tiedostoon `%APPDATA%\StereoSat\StereoSat.WinUI.configuracion.json`. Jos tiedosto
poistetaan StereoSatin ollessa suljettuna, ohjelma käynnistyy oletusasetuksilla.

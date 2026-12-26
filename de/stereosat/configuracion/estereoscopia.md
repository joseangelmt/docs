# Stereoskopie
<!-- id: stereosat.config.estereoscopia -->
<!-- origen: 8b5f4755f6a0ab695d3bfcc155cb879c1f896c49 -->

Im Abschnitt „Stereoskopie“ wählen Sie, wie das Hauptfenster die beiden Bilder eines Paares darstellt
(ein Paar besteht aus zwei Bildern desselben Geländes, eines für jedes Auge).

## Anordnung

Wählen Sie unter „Anordnung“ eine Option.

| Option | Darstellung der Bilder |
|---|---|
| „Monoskopisch“ (Standard) | Ein einzelnes Bild im gesamten Bildbereich |
| „Horizontal geteilt“ | Das Bild des linken Auges in der linken Hälfte und das des rechten Auges in der rechten Hälfte, horizontal auf die Hälfte gestaucht |
| „Stereoskop“ | Das Bild des linken Auges in der linken Hälfte und das des rechten Auges in der rechten Hälfte, ohne Stauchung |
| „Vertikal geteilt“ | Das Bild des linken Auges im unteren und das des rechten Auges im oberen Streifen |
| „Anaglyphe“ | Beide Bilder im gesamten Bildbereich, jeweils in ihren Farbkanälen; zur Betrachtung mit einer Rot-Cyan-Anaglyphenbrille |

Die Anordnung wird sofort angewendet und beim nächsten Start von StereoSat wieder verwendet. Solange das
Fenster [„SBS-Stereo“](../pestana-inicio/vision-estereoscopica.md) (Side-by-Side-Brille) geöffnet ist,
zeigt das Hauptfenster nur ein Bild.

## Norden in oberer Hälfte

Beim Zusammenstellen eines Paares dreht StereoSat die Bilder so, dass der Versatz zwischen den beiden
Ansichten desselben Punktes, der den räumlichen Eindruck erzeugt, auf dem Bildschirm horizontal verläuft.
Durch diese Drehung kann die Nordrichtung des Geländes in der unteren Hälfte liegen.

Wenn Sie „Norden in oberer Hälfte“ aktivieren und Norden unten liegt, dreht StereoSat beide Bilder um 180°
und vertauscht die Zuordnung zu den Augen, sodass der räumliche Eindruck korrekt bleibt. Die Option ist
standardmäßig deaktiviert. Mit dem Befehl „Norden in oberer Hälfte“ (`north_in_upper_half`) können Sie sie
über das [Befehlsfeld](../cuadro-de-comandos.md) aktivieren und deaktivieren.

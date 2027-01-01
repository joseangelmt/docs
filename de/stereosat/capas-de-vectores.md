# Vektorebenen
<!-- id: stereosat.panel.layers.vectors -->
<!-- origen: 19ab2cf6e5f1974560ec0dd4f6ee47007dfc3c07 -->

StereoSat zeichnet die Geometrien eines GeoPackages (Datei `.gpkg`) über das Stereopaar. StereoSat
verändert die Datei nicht. Im [Bereich „Ebenen“](panel-capas.md) ist jede Datei ein Knoten in einer Baumstruktur und jede
Geometrietabelle der Datei eine Ebene innerhalb dieses Knotens. Sie können mehrere Dateien gleichzeitig laden.

## Ein GeoPackage laden

1. Klicken Sie im Bereich „Ebenen“ auf „Dateien hinzufügen…“.
2. Wählen Sie die Datei `.gpkg` aus. Sie können Bilder, digitale Oberflächenmodelle und
   GeoPackages gleichzeitig auswählen.
3. Klicken Sie im Dateiauswahldialog auf „Öffnen“.

StereoSat fügt dem Bereich einen zugeklappten Knoten mit dem Dateinamen hinzu. Klicken Sie auf den Pfeil des Knotens, um seine Ebenen zu sehen.
StereoSat lädt alle Ebenen der Datei, ohne nach einer Auswahl zu fragen. Die ersten 20 werden angezeigt, die übrigen
bleiben ausgeblendet. Um ausgeblendete Ebenen anzuzeigen, aktivieren Sie die Kontrollkästchen dieser Ebenen oder klicken Sie auf „Alle“ (siehe
[Ebenen suchen und gemeinsam ein- oder ausblenden](#ebenen-suchen-und-gemeinsam-ein--oder-ausblenden)). Eine
Datei, deren Ebenen bereits im Bereich vorhanden sind, wird nicht erneut geladen. Wenn kein Stereopaar geöffnet ist,
werden die Ebenen geladen, aber nicht gezeichnet.

StereoSat zeichnet Punkte, Linien und Polygonumrisse. Die Flächen der Polygone werden nicht ausgefüllt. Kurven,
gekrümmte Flächen, Dreiecke und unregelmäßige Dreiecksnetze werden ausgelassen.

Jede Ebene benötigt ein Koordinatenreferenzsystem (KRS), das StereoSat unterstützt. StereoSat lädt keine
Ebenen ohne unterstütztes KRS und zeigt den Grund im Dialogfeld „Die Vektoren konnten nicht geladen werden“ an.

## Woher die Höhe jedes Punktes stammt

Um einen Punkt in Stereo zu zeichnen, benötigt StereoSat dessen Höhe. Die Höhe stammt aus der Datei (Z-Koordinate)
oder vom Gelände.

| Die Datei | Von StereoSat verwendete Höhe |
|---|---|
| Enthält Z-Werte und gibt an, dass es sich um ellipsoidische Höhen handelt (auf das Ellipsoid bezogen) | Der Z-Wert aus der Datei |
| Enthält Z-Werte und gibt an, dass es sich um EGM2008-Höhen handelt (auf das Geoid des Erdgravitationsmodells von 2008 bezogen) | Der Z-Wert aus der Datei |
| Enthält Z-Werte und gibt ihr vertikales System nicht an | Ihre Auswahl im Dialogfeld „Welche Höhen hat diese Datei?“: der Z-Wert aus der Datei oder die Geländehöhe |
| Enthält keine Z-Werte oder gibt ihr vertikales System nicht an und alle Z-Werte sind 0 | Die Geländehöhe |
| Gibt ein vertikales System an, das weder ellipsoidisch noch EGM2008 ist | Die Geländehöhe; die Zeile zeigt „vertikales System der Datei nicht unterstützt“ an |

### Datei mit Z-Werten ohne vertikales System

StereoSat zeigt das Dialogfeld „Welche Höhen hat diese Datei?“ einmal pro Datei an. Wählen Sie eine Antwort und
klicken Sie auf „OK“. Wenn Sie auf „Abbrechen“ klicken, lädt StereoSat keine Ebene der Datei.

| Antwort | Wann Sie diese wählen sollten |
|---|---|
| „Ellipsoidische Höhen“ (beim Öffnen des Dialogfelds ausgewählt) | Die Z-Werte sind auf das Ellipsoid bezogen, wie die Höhen der rationalen Polynomkoeffizienten (RPC) der Bilder oder die eines GNSS-Empfängers (Satellitennavigation) ohne Geoidkorrektur |
| „Höhen über dem Meeresspiegel (EGM2008)“ | Die Z-Werte sind Höhen über dem Meeresspiegel, wie die in Karten |
| „Höhen der Datei nicht verwenden: Geländehöhen verwenden“ | Sie kennen das System der Z-Werte nicht oder die Z-Werte sind unzuverlässig |

### Die Höhen einer Ebene ändern

1. Klicken Sie mit der rechten Maustaste auf die Zeile der Ebene.
2. Wählen Sie „Höhen“.
3. Wählen Sie „Aus der Datei: ellipsoidisch“, „Aus der Datei: EGM2008“ oder „Vom Gelände“. Die ersten beiden Optionen
   erscheinen weder bei einer Ebene ohne Z-Werte noch bei einer Ebene ohne vertikales System, deren Z-Werte alle 0 sind.

Für EGM2008-Höhen wird das Geoidgitter (933 MB) benötigt. Ist das Gitter nicht heruntergeladen, zeigt StereoSat
das Dialogfeld „EGM2008-Geoidgitter nicht heruntergeladen“ an, das den Download anbietet. Sie können das Gitter auch
im Abschnitt [„Geoid“](configuracion/geoide.md) der Einstellungen herunterladen.

### Geländehöhen

Wenn eine Ebene Geländehöhen verwendet, berechnet StereoSat die Höhe jedes Punktes wie folgt:

1. StereoSat übernimmt die Höhe des ersten geladenen [digitalen Oberflächenmodells](modelos-digitales-de-superficies.md)
   (DOM, ein Höhenraster), das an diesem Punkt einen Höhenwert enthält.
2. Wo kein DOM einen Höhenwert enthält, berechnet StereoSat die Höhe durch Korrelation, indem es dasselbe Geländedetail
   in beiden Bildern sucht.

Die Korrelation kann mehrere Minuten dauern. Die Ebene erscheint nach und nach, und ihre Zeile zeigt einen Kreis, der sich mit
dem Fortschritt füllt. Wenn Sie den Mauszeiger auf dem Kreis verweilen lassen, wird der Prozentsatz angezeigt.
StereoSat berechnet die Ebenen nacheinander; wartende Ebenen zeigen „wartet auf die Berechnung der Höhen…“ an.
Um die Höhen eines DOM zu verwenden, ohne auf die Korrelation zu warten, laden Sie ein DOM des Gebiets: StereoSat verwendet dessen
Höhen. Wo keine Höhe ermittelt werden kann, bleibt die Linie unterbrochen.

Zu Beginn der Korrelation zeigt StereoSat höchstens einmal pro geladener Datei den Hinweis „Höhen der Vektoren werden berechnet“ an:

> StereoSat berechnet anhand der beiden Bilder die Höhen von „Dateiname“, die kein geladenes DOM liefert. Die Vektoren erscheinen nach und nach. Wenn Sie ein DOM des Gebiets laden, verwendet StereoSat dessen Höhen.

Schließen Sie den Hinweis mit „×“.

## Ebenen suchen und gemeinsam ein- oder ausblenden

Über der Ebenenliste befinden sich ein Suchfeld und zwei Schaltflächen:

| Element | Aktion |
|---|---|
| „Ebenen suchen“ | Zeigt in der Liste nur Ebenen an, deren Name den eingegebenen Text enthält, ohne zwischen Groß- und Kleinschreibung oder zwischen Buchstaben mit und ohne Akzent zu unterscheiden, und klappt die Knoten der Dateien auf, die diese Ebenen enthalten. Blendet keine Ebene im Bild ein oder aus |
| „Alle“ | Aktiviert die Kontrollkästchen aller Ebenen in der Liste, auch der Ebenen in Dateien mit zugeklapptem Knoten, sowie die Kontrollkästchen ihrer Dateien |
| „Keine“ | Deaktiviert die Kontrollkästchen aller Ebenen in der Liste. Ändert die Kontrollkästchen der Dateien nicht |

„Alle“ und „Keine“ ändern nicht die Sichtbarkeit der Ebenen, die durch die Suche aus der Liste ausgeschlossen wurden. Um zum Beispiel nur
Höhenlinien anzuzeigen:

1. Löschen Sie den Text in „Ebenen suchen“ und klicken Sie auf „Keine“.
2. Geben Sie in „Ebenen suchen“ einen Teil des Namens der Höhenlinienebenen ein, zum Beispiel `Höhenlinie`.
3. Klicken Sie auf „Alle“.

Um wieder die vollständige Liste anzuzeigen, löschen Sie den Text im Suchfeld. Jeder Knoten ist dann wieder so auf- oder zugeklappt wie
vor der Suche.

## Zeile einer Datei

Die Dateien erscheinen unterhalb der Bilder und oberhalb der DOM in der Reihenfolge, in der sie geladen wurden.

| Element | Aktion |
|---|---|
| Pfeil | Klappt den Knoten auf oder zu, um die Liste seiner Ebenen ein- oder auszublenden |
| Kontrollkästchen („Angehakte Ebenen dieser Datei ein- oder ausblenden“) | Zeigt die angehakten Ebenen der Datei im Bild an oder blendet sie aus. Ändert die Kontrollkästchen der Ebenen nicht |
| Name | Name der Datei. Zeigt beim Verweilen des Mauszeigers auf dem Namen den Dateipfad an |
| Status | Anzahl der angehakten Ebenen und, wenn eine sichtbare Ebene nicht gezeichnet werden kann, der Grund oder die Anzahl der Ebenen mit Warnungen |
| Kreis | Berechnungsfortschritt der sichtbaren Ebenen der Datei. Dreht sich, solange der Fortschritt bei 0 % liegt, und füllt sich ab 1 %. Verschwindet, wenn die Berechnung abgeschlossen ist |
| „×“ („Datei entfernen“) | Entfernt die Datei aus dem Bereich; die Datei wird nicht vom Datenträger gelöscht |
| Kontextmenü: „Zoom auf Ausdehnung“ | Passt die Ansicht an die sichtbaren Ebenen der Datei an, die berechnet sind und zumindest teilweise innerhalb des Stereopaars liegen |
| Kontextmenü: „Alle Ebenen dieser Datei einblenden“ | Aktiviert die Kontrollkästchen aller Ebenen der Datei und das Kontrollkästchen der Datei |
| Kontextmenü: „Alle Ebenen dieser Datei ausblenden“ | Deaktiviert die Kontrollkästchen aller Ebenen der Datei |
| Kontextmenü: „Alle Ebenen dieser Datei entfernen“ | Entfernt die Datei aus dem Bereich, wie „×“ |
| Kontextmenü: „Eigenschaften…“ | Öffnet das Dialogfeld mit den Eigenschaften der Datei (siehe [Eigenschaften einer Datei oder einer Ebene](#eigenschaften-einer-datei-oder-einer-ebene)) |
| Doppelklick auf die Zeile | Führt „Zoom auf Ausdehnung“ aus |

## Zeile einer Ebene

Damit StereoSat eine Ebene zeichnet, müssen das Kontrollkästchen der Ebene und das ihrer Datei aktiviert sein. Die erste Ebene in der Liste wird
über den übrigen gezeichnet.

| Element | Aktion |
|---|---|
| Kontrollkästchen („Ebene ein- oder ausblenden“) | Zeigt die Ebene an oder blendet sie aus; die Ebene bleibt geladen |
| Farbfeld („Ebenenfarbe“) | Öffnet die Farbauswahl |
| Name | Name der Tabelle im GeoPackage. Zeigt beim Verweilen des Mauszeigers auf dem Namen den Dateipfad, das KRS, die Anzahl der Objekte und die Anzahl der Stützpunkte ohne Höhe an. Wenn StereoSat zwischen mehreren Datumstransformationen (Wechsel des geodätischen Bezugssystems) gewählt hat, wird auch die gewählte Transformation angezeigt |
| Status | Anzahl der Objekte, KRS, Art der Höhen und, wenn die Ebene nicht gezeichnet wird, der Grund |
| Kreis | Dreht sich, während das Lesen oder Berechnen der Ebene noch aussteht oder StereoSat sie liest, und füllt sich mit dem Berechnungsfortschritt. Verschwindet, wenn StereoSat die Berechnung der Ebene abgeschlossen hat. Eine nicht angehakte Ebene, deren Lesen oder Berechnen noch aussteht, hat keinen Kreis |
| „×“ („Ebene entfernen“) | Entfernt die Ebene; die Datei wird nicht gelöscht |
| Kontextmenü: „Zoom auf Ebene“ | Passt die Ansicht an die Ebene an; ist verfügbar, wenn die Ebene berechnet ist und zumindest teilweise innerhalb des Stereopaars liegt |
| Kontextmenü: „Zur ersten Geometrie dieser Ebene wechseln“ | Setzt den Cursor auf die in der Dateireihenfolge erste Geometrie der Ebene, die StereoSat innerhalb beider Bilder des Stereopaars zeichnet. Ändert den Maßstab nicht |
| Kontextmenü: „Zur letzten Geometrie dieser Ebene wechseln“ | Setzt den Cursor auf die in der Dateireihenfolge letzte Geometrie der Ebene, die StereoSat innerhalb beider Bilder des Stereopaars zeichnet. Ändert den Maßstab nicht |
| Kontextmenü: „Farbe…“ | Öffnet die Farbauswahl |
| Kontextmenü: „Höhen“ | Legt fest, woher die Höhen zum Zeichnen der Ebene stammen |
| Kontextmenü: „Eigenschaften…“ | Öffnet das Dialogfeld mit den Eigenschaften der Ebene |
| Doppelklick auf die Zeile | Führt „Zoom auf Ebene“ aus |

„Zur ersten Geometrie dieser Ebene wechseln“ und „Zur letzten Geometrie dieser Ebene wechseln“ sind verfügbar, wenn die Ebene
einschließlich der gegebenenfalls durch Korrelation zu ermittelnden Höhen berechnet ist und zumindest teilweise innerhalb des Stereopaars liegt. StereoSat lässt Geometrien ohne
Höhe aus, da es diese nicht zeichnet.

Beim Schließen von StereoSat speichert das Programm für keine Ebene die Sichtbarkeit, die Farbe oder die gewählte Höhenoption.

## Eigenschaften einer Datei oder einer Ebene

1. Klicken Sie mit der rechten Maustaste auf die Zeile der Datei oder der Ebene.
2. Wählen Sie „Eigenschaften…“.

Das Dialogfeld zeigt:

- den Dateipfad;
- das KRS;
- die Anzahl der Objekte und wie viele Geometrien Punkte, Linien oder Polygone sind;
- die Art der Höhen, die StereoSat verwendet;
- die minimalen und maximalen X-, Y- und Z-Koordinaten der Geometrien der Datei oder der Ebene. Wenn das KRS geografisch ist, zeigt das Dialogfeld
  den Längengrad und den Breitengrad in Grad an.

Bei einer Datei zeigt das Dialogfeld auch die Anzahl der Ebenen und wie viele davon angehakt sind. Wenn die Ebenen mehrere KRS verwenden, zeigt das Dialogfeld
die minimalen und maximalen Koordinaten für jedes KRS getrennt an.

StereoSat liest die gesamte Datei, um die minimalen und maximalen Koordinaten zu berechnen. Bei einer großen Datei zeigt das Dialogfeld
„Datei wird gelesen…“ an, bis StereoSat die Datei vollständig gelesen hat. Sie können das Dialogfeld schließen, ohne zu warten.

## Farbe und Linienstärke

StereoSat übernimmt die Farbe, die Linienstärke und die Punktgröße aus dem Standardstil, den das GeoPackage
für die Ebene speichert (Tabelle `layer_styles`, im Format SLD, Styled Layer Descriptor). Gibt die Datei keine
Farbe an, weist StereoSat eine von fünf Farben zu. Gibt die Datei keine Linienstärke oder Punktgröße in Pixeln an,
verwendet StereoSat Linien mit 2 Pixeln Stärke und Punkte mit 7 Pixeln Größe. Die Linienstärke reicht von 1 bis 10 Pixeln,
die Punktgröße von 3 bis 32 Pixeln, jeweils einschließlich der Grenzwerte.

Um die Farbe zu ändern, klicken Sie auf das Farbfeld in der Zeile und wählen Sie eine andere Farbe. Die Linienstärke
kann in StereoSat nicht geändert werden.

Bei der Anordnung „Anaglyphe“ zeichnet StereoSat für das linke Auge den roten und grünen Farbanteil
und für das rechte Auge den grünen und blauen Farbanteil. Reines Rot wird nur für das linke Auge gezeichnet,
reines Blau nur für das rechte. Weiß wird für beide Augen gezeichnet.

## Wenn die Ebene nicht sichtbar ist

Prüfen Sie, ob das Kontrollkästchen der Ebene und das ihrer Datei aktiviert sind, und lesen Sie den Status in der Zeile der Ebene. Wenn die
Ebene nicht in der Liste steht, klappen Sie den Knoten ihrer Datei auf und löschen Sie den Text in „Ebenen suchen“.

| Status der Zeile | Ursache | Lösung |
|---|---|---|
| „benötigt ein Stereopaar“ | Es ist kein Stereopaar geöffnet | Öffnen Sie ein Stereopaar (siehe [Bereich „Ebenen“](panel-capas.md)) |
| „wartet…“, „wartet auf die Berechnung der Höhen…“ oder ein Fortschrittskreis | StereoSat hat das Lesen oder Berechnen der Ebene noch nicht abgeschlossen | Warten Sie |
| „außerhalb des Paares“ | Die Ebene enthält keine Geometrien im Bereich der Bilder | Öffnen Sie ein Stereopaar des Gebiets der Ebene oder prüfen Sie das KRS der Datei |
| „keine Höhen: DOM laden“ | Die Ebene benötigt Geländehöhen, die StereoSat nicht ermitteln kann | Laden Sie ein DOM des Gebiets |
| „Höhen nicht mit dem Paar kompatibel“ | StereoSat kann die Höhen nicht in das vertikale System des Stereopaars umrechnen | Wählen Sie unter „Höhen“ die Option „Vom Gelände“ |
| „Gitter nicht heruntergeladen“ | Die Ebene verwendet EGM2008-Höhen und das Geoidgitter fehlt | Laden Sie das Gitter unter [„Geoid“](configuracion/geoide.md) herunter |
| „konnte nicht berechnet werden“ | Die Berechnung der Ebene ist fehlgeschlagen | Lassen Sie den Mauszeiger auf der Zeile verweilen, um die Einzelheiten zu lesen |
| „nicht gezeichnet: Vektorlimit erreicht“ | Die sichtbaren Ebenen überschreiten die maximale Anzahl der Linienabschnitte, die StereoSat zeichnet | Blenden Sie andere Ebenen aus oder entfernen Sie sie |

Die Zeile kann auch „teilweise gezeichnet: Vektorlimit erreicht“, „teilweise gezeichnet: zu wenig Grafikspeicher“,
„N Objekte ausgelassen“ (Geometrien, die StereoSat nicht lesen kann oder nicht unterstützt) und
„N Stützpunkte ohne Höhe“ anzeigen.

Probleme mit der Datei erscheinen im Dialogfeld „Die Vektoren konnten nicht geladen werden“, nicht in der Zeile:

| Grund im Dialogfeld | Lösung |
|---|---|
| „ist durch ein anderes Programm gesperrt“ | Schließen Sie dieses Programm oder warten Sie, bis das Programm die Dateisperre freigibt, und fügen Sie die Datei erneut hinzu |
| „Das Koordinatenreferenzsystem ist nicht definiert“ | Weisen Sie der Ebene mit dem Programm, das die Datei erstellt hat, ein KRS zu |
| „Das Koordinatenreferenzsystem wird nicht unterstützt“ | Konvertieren Sie die Ebene in ein von StereoSat unterstütztes KRS |
| „ist kein GeoPackage“, „kann nicht als GeoPackage geöffnet werden“ oder „Das GeoPackage … kann nicht gelesen werden“ | Prüfen Sie, ob die Datei ein GeoPackage ist und Sie Leseberechtigung haben |
| „hat keine Vektorebenen“ | Wählen Sie eine Datei mit Geometrietabellen |

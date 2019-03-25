Nach guter wissenschaftlicher Praxis werden Artikel nach der Publi­kation nicht verändert, sondern es wird eine neue Version des Artikels veröffentlicht. Ab OJS 3.2 ist das möglich.

# Ansicht im Workflow

Die Versionierung ist in den Workflow-Schritt Produktion eingebunden. Jede Version wird in einem eigenen Reiter dargestellt. Bearbeitet werden kann immer nur die aktuellste Version. Alte, bereits publizierte Versionen können nicht bearbeitet werden.

# Artikel veröffentlichen

In der Tabansicht erscheint ein Hinweis, ob die aktuelle Version veröffentlicht ist oder nicht.

![](https://github.com/ojsde/versioning/raw/master/versionierung_produktion_2.PNG)
Abbildung 1: Ansicht einer unveröffentlichten Version im Workflowschritt Produktion.

# Eine neue Version erstellen

Ist ein Artikel einer Ausgabe zugeordnet worden und diese veröffentlicht, wird der Button Neue Version in der Versions-Tableiste angezeigt.

![](https://github.com/ojsde/versioning/raw/master/versionierung_produktion_3.PNG)
Abbildung 2: Ansicht eines veröffentlichten Artikels mit dem Button Neue Version.

Ein Klick auf den Button Neue Version erzeugt einen neuen Tab und erstellt automatisch eine Kopie der bisherigen Daten.

![](https://github.com/ojsde/versioning/raw/master/versionierung_produktion_4.PNG)
Abbildung 3: Ansicht einer zweiten - noch unveröffentlichten - Version.

Diese können bearbeitet und anschließend veröffentlicht werden. Bei der Erstellung einer neuen Version werden hierbei typischerweise die Metadaten angepasst, falls nötig (Metadaten dieser Version). Es kann beispielsweise ein neuer Autor hinzugefügt werden, oder auch der Abstract angepasst werden. Außerdem können überarbeitete Fahnen hochgeladen werden. Hierfür kann einfach die vorhandene Datei in der entsprechenden Version überschrieben werden.

Sobald alle Änderungen an der neuen Version vorgenommen wurden, kann die Version veröffentlicht werden (Diese Version veröffentlichen). Ist das DOI-Plugin aktiviert, wird bei der Veröffentlichung automatisch eine DOI für jede Version erzeugt und bei der Veröffentlichung angezeigt.

Produktionsfertige Dateien und der Diskussionsbereich (Diskussion zur Herstellung) sind keiner speziellen Version zugeordnet und können übergeordnet verwendet werden.

# Anzeige auf der Artikelseite

Ist keine Version des Artikels vorhanden, wird eine normale Artikelansicht erzeugt.

![](https://github.com/ojsde/versioning/raw/master/versionierung_artikel_1.PNG)

Abbildung 4: Ansichts eines Artikels ohne ältere Versionen.

Sobald es mehrere Versionen eines Artikels gibt, wird die Artikelseite ergänzt durch eine Liste der Versionen (Versionsgeschichte). Hier wird das Publikationsdatum jeder Version angezeigt und der unterliegende Link führt auf eine versionsspezifische Artikelseite.

![](https://github.com/ojsde/versioning/raw/master/versionierung_artikel_2.PNG)
Abbildung 5: Ansicht eines Artikels mit Versionsgeschichte.

Alte Versionen werden auf einer eigenen Seite dargestellt. Hier werden die Metadaten und Dateien der entsprechenden Version angezeigt. Außerdem werden alte Artikelversionen ergänzt durch einen Hinweis, dass es sich um eine alte Version handelt und es wird die aktuellste Version verlinkt.

![](https://github.com/ojsde/versioning/raw/master/versionierung_artikel_3.PNG)
Abbildung 6: Ansicht einer älteren Version eines Artikels mit Hinweis auf neuere Version.

# URL-Struktur und DOIs

Die URL-Struktur in OJS bleibt erhalten. Die jeweils aktuellste Version ist immer unter der bisher verwendeten URL zu erreichen: …/article/view/11

Die versionsspezifischen Artikelseiten – auch die der aktuellsten Version – können darüber hinaus unter dieser URL erreicht werden: …/article/version/11/2

DOIs werden standardmäßig durch die Versionsnummer des Artikels ergänzt. So können DOIs und Versionierung zusammen verwendet werden.
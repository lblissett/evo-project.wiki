###Plan zur Umsetzung des evolutionären Algorithmus'

#### Zu untersuchender Faktor: 

* **Kodierung** -> Reelle vs. Binärkodierung

#### Testfunktion:

* Minimierung der Griewank–Funktion


#### Population
 
* fixe Alleldefinition
* X Anfangsindividuen

#### Elternselektion

* Anzahl Elternpaare = Y
* zufällige Auswahl

#### Rekombination

* für Reelle Kodierung: *intermediäre Rekombination*
* für Binärkodierung: *Zwei-Punkt-Rekombination*

#### Umweltselektion

* *(μ + λ)–Selektion* (Plus–Selektion) 
 * aus Eltern + Kindern soll neue Population gewählt werden
* zuerst die besten A Individuen nehmen
 * A wächst linear von Generation zu Generation um +1 an (Gesamtpopulation soll wachsen) 
* dann aus Rest zufällig B Individuen auswählen (B = const)

#### Mutation

* Mutationswahrscheinlichkeit M [0,1]
* von jedem Individuum soll zufällig ein Gen ausgewählt werden
* Für Mutation eines Gens Zufallszahl z [0,1] ermitteln
* Reelle Kodierung: 
  * wenn z < M, dann mutiere: addiere zum gewählten Allel einen festen Wert w
* Binärkodierung:
  * zufällig von dem gewählten Binär-Allel ein Bit auswählen
  * wenn z < M, dann switche Bit von 0 zu 1 bzw. 1 zu 0

#### Abbruchkriterium

* Wenn Fitnesswert f(x) < 0.1 UND
* nach 2000 Generationen Abbruch
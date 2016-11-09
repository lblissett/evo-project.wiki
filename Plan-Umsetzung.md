###Plan zur Umsetzung des evolutionären Algorithmus'

#### Zu untersuchender Faktor: 

* **Kodierung** -> Reelle vs. Binärkodierung

#### Testfunktion:

* Minimierung der Griewank–Funktion


#### Population
 
* fixe Alleldefinition
* x Anfangsindividuen

#### Elternselektion

* Anzahl Elternpaare = y
* zufällige Auswahl

#### Rekombination

* für Reelle Kodierung: intermediäre Rekombination
* für Binärkodierung: Zwei-Punkt-Rekombination

#### Umweltselektion

* (μ + λ)–Selektion (Plus–Selektion) 
 * aus Eltern + Kindern soll neue Population gewählt werden
* zuerst die besten a Individuen nehmen
 * a wächst linear von Generation zu Generation um +1 an (Gesamtpopulation soll wachsen) 
* dann aus Rest zufällig b Individuen auswählen (b = const)

#### Mutation

* Mutationswahrscheinlichkeit m [0,1]
* von jedem Individuum soll zufällig ein Gen ausgewählt werden
* Für Mutation eines Gens Zufallszahl z [0,1] ermitteln
* Reelle Kodierung: 
  * wenn z < m, dann mutiere: addiere zum gewählten Allel einen festen Wert w
* Binärkodierung:
  * zufällig von dem gewählten Binär-Allel ein Bit auswählen
  * wenn z < m, dann switche Bit von 0 zu 1 bzw. 1 zu 0

#### Abbruchkriterium

* Wenn Fitnesswert f(x) < 0.1 UND
* nach 2000 Generationen Abbruch
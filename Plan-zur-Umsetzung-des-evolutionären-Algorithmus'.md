## Zu untersuchender Faktor

* **Kodierung** -> Reelle vs. Binärkodierung

## Testfunktion

* Minimierung der Griewank–Funktion
* für 3 verschiedene n (n = 5, 20, 50)


## Population
 
* fixe Ausgangspopulation
* X Anfangsindividuen

## Elternselektion

* Anzahl Elternpaare = E
* **zufällige Selektion**

## Rekombination

* für **Reelle Kodierung**: *intermediäre Rekombination*
* für **Binärkodierung**: *Ein-Punkt- und Zwei-Punkt-Rekombination* (Zwei-Punkt: Mittelteil austauschen)

## Mutation

* Mutationswahrscheinlichkeit M [0,1]
* von jedem Individuum soll zufällig ein Gen ausgewählt werden
* Für Mutation eines Gens Zufallszahl z [0,1] ermitteln
* **Reelle Kodierung**: 
  * wenn z < M, dann mutiere: addiere zum gewählten Allel einen festen Wert w
* **Binärkodierung**:
  * zufällig von dem gewählten Binär-Allel ein Bit auswählen
  * wenn z < M, dann switche Bit von 0 zu 1 bzw. 1 zu 0

## Umweltselektion

* *(μ + λ)–Selektion* (**Plus–Selektion**) 
 * aus Eltern + Kindern soll neue Population gewählt werden
* zuerst die besten **A Individuen** nehmen (**deterministische Selektion**)
 * **Gesamtpopulation soll wachsen**  (A wächst linear von Generation zu Generation um +1 an)
* dann aus Rest **zufällig B Individuen** auswählen

## Abbruchkriterium

* Wenn Fitnesswert **f(x) < 0.01**
* nach 2000 Generationen Abbruch
### Plan, welche Ergebnisse dargestellt werden sollen:

Mittelwert aus jeweils 100 Algorithmus-Durchläufen bilden

1. Mittleren Fitnesswert-Zyklusschritt-Verlauf (für 2000 Zyklen)
 * Reelle Kodierung
 * Binärcodierung mit 1-Punkt-Rekombination
 * Binärcodierung mit 2-Punkt-Rekombination
 * für n = 5, 20, 50
2. Mittleren Fitnesswert Reelle vs. Binärcodierung
 * für n = 5, 20, 50

# Empirie
##Fall 1 (sehr gute Ergebnisse = 0,0)

* Binäre.Twopoint
* Zyklen: 500
* Startpopulation: 10
* Gene: 5
* Rekombinationswahrscheinlichkeit: 0.7
* Mutationswahrscheinlichkeit: 0.001

## Fall 2 (schlechte Ergebnisse > 1)

* Binäre.Twopoint
* Zyklen: 500
* Startpopulation: 10
* Gene: >10
* Rekombinationswahrscheinlichkeit: 0.7
* Mutationswahrscheinlichkeit: 0.001

## Wachsende Bevölkerung

![](https://github.com/lblissett/evo-project/blob/master/src/presentation/results/growing/1500/5-gene.svg)

![](https://github.com/lblissett/evo-project/blob/master/src/presentation/results/growing/1500/20-gene.svg)

![](https://github.com/lblissett/evo-project/blob/master/src/presentation/results/growing/1500/50-gene.svg)

## Stabile Bevölkerung

![](https://github.com/lblissett/evo-project/blob/master/src/presentation/results/stable/1500/stable-5-gene.svg)

![](https://github.com/lblissett/evo-project/blob/master/src/presentation/results/stable/1500/stable-20-gene.svg)

![](https://github.com/lblissett/evo-project/blob/master/src/presentation/results/stable/1500/stable-50-gene.svg)





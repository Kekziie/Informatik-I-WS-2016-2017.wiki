### Definitionsbereich und Interaktionsbereich (REPL)
Definitionsbereich, obiger Teil von DrRacker Fenster

Interaktionsbereich, unterer Teil von DrRacket Fenster

REPL: Read -> Evaluation -> Print -> Read

### Präfixnotation
Funktion steht vor Argumenten

    ({funktion} {argument} ... {argument})

### Ausdruck (expression)
Beispiele: 

    (+ 40 2)
    (odd? 42)

### Auswertung (evaluation)
Beispiel: 

    (+ 40 2) => 42

### Literal
konstanter Wert, nicht weiter reduzierbar

Beispiele: #t #f "abc" "Baum" 007 1/2 3.5

### lexikalische Bindung
das bindende Vorkommen eines Identifier {x} im Programmtext kann systematisch bestimmt werden: "von innen nach außen"

### Akkumulator
enthält Endergebnis einer Rekursion, damit Reduktion iterativ verlaufen kann

### iterativ
eine Reduktionsprozess ist iterativ, falls seine Größe konstant bleibt

### Kontext (ungebundener Ausdruck)

### endrekursiv
rekursiver Aufruf ersetzt den reduzierten Ausdruck vollständig, d.h. es gibt keinen Kontext der auf das Ergebnis des rekursiven Aufrufs "wartet"

ein Prozeduraufruf ist endrekursiv (tail call), wenn er keinen Kontext besitzt

Prozeduren, die nur endrekursive Prozeduraufrufe enthalten, heißen selbst endrekursiv 

endrekursive Prozeduren führen zu iterativen Reduktion



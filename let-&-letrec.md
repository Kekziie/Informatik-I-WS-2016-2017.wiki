## let
Sprachlevel: Die Macht der Abstraktion
 
mittels let lassen sich Werte an lokale Namen binden

    (let (({id1} {e1})
           ...
          ({id(n)} {e(n)}))
       {e})

die Ausdrücke {e1} ... {e(n)} werden parallel ausgewertet -> {id1} ... {id(n)} können in {e} (und nur dort!!) verwendet werden

nur lokale Verwendung, d.h. nicht außerhalb von (let ...)

## letrec

mittels letrec lassen sich Werte an lokale Namen binden

    (letrec (({id1} {e1})
              ...
             ({id(n)} {e(n)}))
         {e})

die Ausdrücke {e1} ... {e(n)}  dürfen selbst auf die Namen {id1} ... {id(n)} beziehen

der Wert des gesamten letrec-Ausdrucks ist der Wert von {e}

Beispiel:

    (define x 40)

    (let ((x 2)
          (y x))
      (+ x y))       => 42

    (letrec ((x 2)
             (y x))
      (+ x y))       => 4

Erklärung:
* let: x in 2.Klammer (y x) bezieht sich auf die 40, also (+ 2 40) => 42
* letrec: x in 2.Klammer bezieht sich auf x in 1.Klammer, d.h. (y 2), daraus folgt (+ 2 2) => 4

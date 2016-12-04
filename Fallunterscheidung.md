## Fallunterscheidung (conditional)

    (cond ({test1} {e1})
          ({test2} {e2})
           ...
          ({test(n)} {e(n)}))
optional am Schluss von (cond ... :

    (else {e(n+1)})

führt Tests in Reihenfolge {test1} {test2} ... {test(n)} durch

sobald {test(i)} zu #t ausgwertet wird, dann ist Ergebnis der Fahlunterscheidung {e(i)}

wenn {test(n)} #f liefert, dann:
* {e(n+1)} oder
* Fehlermeldung: "cond. alle Tests ergaben #f"

## binäre Fallunterscheidung

    (if {test}
        {e1}
        {e2})

{e1} ausgeführt, falls {test} #t ausgewertet, bei #f {e2}


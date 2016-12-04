* eval(lit):
Literal (1, #t, "abc", ...), keine Reduktion möglich

    1 => 1

* eval(id):
Identifier, bei Auswertung liefert Wert an den {id} gebunden

    {id} => Wert

* apply(λ):
Applikation einer lambda-Abstraktion

   (lambda (...) ...) => (...)

* apply(prim):
Applikation einer eingebauten Funktion
Beispiel: eval(id), dann apply(prim)

    (+ 40 2) => (#{procedure:+} 40 2) => 42 

* eval(cond):
Reduktion von cond

    (cond ({t1} {e1}) ({t2} {e2}) ...))

1. reduziere {t1} , erhalte {t1#}
2. * {e1} = {t1'} #t, dann {t2} {e2}, ... werden nicht ausgewertet
   * (cond ({t2} {e2}) ... ) sonst, {e1} nicht ausgewertet

    (cond (else {e(n+1)}) => {e(n+1)}

    (cond ...) => Fehler "cond. alle Tests ergaben #f"


 
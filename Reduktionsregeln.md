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


 
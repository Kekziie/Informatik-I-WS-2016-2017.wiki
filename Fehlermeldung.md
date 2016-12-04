## Programmabbruch

    (violation {msg})

erzwingen des Programmabbruchs mit violation

{msg} ist ein String, mit selbstgewählter Fehlermeldung

testen mit check-error

Beispiel:

    (violation "ist falsch")
    (check-error ({f} {e1}) "ist falsch")
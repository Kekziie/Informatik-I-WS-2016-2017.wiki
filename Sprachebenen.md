## Die Macht der Abstraktion - Anfänger

## Die Macht der Abstraktion

Signatur (list-of %a) eingebaut

neuer syntaktischer Zucker

    (list {e1} {e2} ... {en}) <=> (make-pair {e1}
                                             (make-pair {e2} ...
                                                        (make-pair {en} empty)))

Ausgabeformat für nicht leeren Listen

(list {e1} {e2} ... {en})

## Die Macht der Abstraktion - Fortgeschritten

neues Ausgabeformat in der REPL

    (list x1 x2 ... xn) --> (x1 x2 ... xn)
    empty --> ()

neuer Gleichheitstest für Werte (auch benutzerdefinierte) Signaturen

    (: equal? (%a %b -> boolean))

Quote: Sei e ein beliebiger Scheme Ausdruck. Dann liefert (quote {e} die Repräsentation von {e}. ({e} wird nicht ausgewertet)

Beispiele

     (quote 42) --> 42
     (quote "Baum") --> "Baum"
     (quote #t) --> #t
     (quote (+ 40 2)) --> (+ 40 2)   Funktionsapplikation repräsentiert als Liste

    (quote {e}) <=> '{e}

Symbole: Neue Signatursymbole zur Repräsentation von Namen in Programmen. Effiziente interne Darstellung, effizient vergleichbar (mit equal?). Kein Zugriff auf einzelne Zeichen des Symbols.

Mögliche Operationen sind:

    (: symbol? (%a -> boolean))
    (: symbol->string (symbol -> string))
    (: string->symbol (string->symbol))
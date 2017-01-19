## Die Macht der Abstraktion

### Zahlen
siehe Kapitel: Arithmetik

### Strings
Prädikat string?, prüft ob Wert ein String ist

    (: string? (any -> boolean))
    (string? x) --> #t oder #f

Funktion vergleicht 2 Strings miteinander, ob sie identisch sind

    (: string=? (string string -> boolean))
    (string=? x y) --> #t oder #f

Funktion schaut, ob der erste String alphabetisch vor den zweiten String eingeordnet ist (analog dazu auch: string>=?, string>? und string<=?)

    (: string<? (string string -> boolean)
    (string<? x y) --> #t oder #f

Funktion gibt die Länge des Strings an

    (: string-length (string -> natural))
    (string-length "abc") --> 3

Funktion verbindet alle Strings zu einem langen String

    (: string-append (string(1) ... string(n) -> string))
    (string-append "a" "b" "c") --> "abc"

### Listen
Funktion erstellt eine Liste (siehe auch Kapitel: polymorphe Paare und Listen)

Beispiele:

    (make-pair x empty)

    (list 1 2 3)

Funktion gibt Länge der Liste aus

    (: length ((list-of %a) -> natural))
    (length (list 1 2 3)) --> 3

Funktion hängt Listen aneinenander

    (: append ((list-of %a) ... (list-of %a)) -> (list-of %a)))
    (append (list 1) (list 2) (list 3)) --> (list 1 2 3)

Funktion gibt Element einer Liste an der Stelle n aus (wobei das erste Element an der Stelle 0 ist)

    (: list-ref ((list-of %a) natural -> %a))
    (list-ref (list 1 2 3) 1) --> 2

### Higher Order Procedure
map wendet Funktion f auf alle Elemente von der Liste xs an (siehe auch Kapitel: H.O.P.)

    (: map ((%a -> %b) (list-of %a) -> (list-of %b))
    (map (lambda (x) (+ x 1)) (list 1 2 3)) --> (list 2 3 4)

fold transformiert Listen (Listenfaltung /list folding) (siehe auch Kapitel: H.O.P.)

    (: fold (%b (%a %b -> %b) (list-of %a) -> %b))
    (fold 0 + (list 1 2 3)) --> 6





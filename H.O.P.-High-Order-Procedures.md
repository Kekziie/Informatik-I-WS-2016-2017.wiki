# Prozeduren höherer Ordnung
Abstraktion von Funktionsparameter

    ; Extrahiere die Elemente xs, die das Prädikat p? erfüllen

    (: filter ((%a -> boolean) (list-of %a) -> (list-of %a)))

    (define filter
      (lambda (p? xs)
        (cond
          ((empty? xs) empty)
          ((pair? xs) (if (p? (first xs))
                          (make-pair (first xs)
                                     (filter p? (rest xs)))
                          (filter p? (rest xs)))))))

Prozeduren höherer Ordnung:

(1) akzeptieren Prozeduren als Parameter und/oder

(2) liefern eine Prozedur als Ergebnis

(Prozedur filter von Typ (1))

H.O.P: vermeiden Duplizierung von Code und führen zu : kompaktere Programme, verbesserte Lesbarkeit und verbesserte Wartbarkeit

### Beispiel
(map f xs)

    ; wende f auf alle Elemente von xs an

    (: map ((%a -> %b) (list-of %a) -> (list-of %b))

    (define map
      (lambda (f xs)
        (cond
          ((empty? xs) empty)
          ((pair? xs) (make-pair (f (first xs))
                                 (map f (rest xs)))))))

Hinweis: Verwende einfache Lambda-Abstraktion direkt als anonyme Funktion, wenn eine globale Benennung (via define) nicht gerechtfertigt erscheint. (z.B. bei lokaler/einmaliger Benutzung)

## Listenfaltung (list folding)
Idee: die Listenkonstruktoren und empty werden systematisch ersetzt

(foldr z c xs) wirkt als Spine Transformer (empty-> z, make-pair -> c)

Eingabe: Liste (list-of %a)

Ausgabe: im allg. keine Liste (etwa %b)

    (: foldr (%b (%a %b -> %b) (list-of %a) -> %b))

    (define foldr
     (lambda (z c xs)
       (cond
         ((empty? xs) z)
         ((pair? xs) (c (first xs)
                        (foldr z c (rest xs)))))))

### Beispiel
Reduktion von xs

    (: sum ((list-of number) -> number))

    (define sum
      (lambda (xs)
         (foldr 0 + xs)))
 
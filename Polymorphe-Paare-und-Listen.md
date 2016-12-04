## polymorphe Paare

    ; ein polymorphes Paar (pair) besteht aus
    ; - erste Komponente (first)
    ; - zweite Komponente (rest)
    ; wobei die Komponenten jeweils beliebige Werte sind

    (define-record-procedures-parametric pair pair-of
       make-pair
       pair?
       (first
        rest))

### Signatur für polymorphe Paare

    (: make-pair (%a %b -> (pair-of %a %b))

    (: first ((pair-of %a %b) -> %a)
    (: rest ((par-of %a %b) -> %b))

(pair-of {t1} {t2}) ist eine Signatur für Paare deren erste und zweite Komponente von der Signatur {t1} bzw. {t2} sind

## Listen
eine Liste von Werten der Signatur {t}, (list-of {t}) ist entweder
leer (Signatur empty-list) oder
ein Paar (Signatur pair-of) aus (einem Listenkopf (Signatur {t}) und einer Restliste (Signatur (list-of {t}))    

    (define list-of
      (lambda (t)
         (signature (mixed empty-list
                           (pair-of t
                                    (list-of t))))))

## Prozeduren über Listen

    (: {f} ((list-of {t1}) -> {t2})))
    (define {f}
      (lambda (xs)
        (cond
          ((empty?? xs) ...)
          ((pair? xs) ... (first xs) ... ({f} (rest xs)) ...))))

Schablone für Funktion {f}, die Liste xs konsumiert




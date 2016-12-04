## Rekursion bei Listen

Beispiel:

    (: list-sum ((list-of number) -> number))

    (check-expect (list-sum empty) 0)
    (check-expect (list-sum (make-pair 40
                                       (make-pair 2
                                                  empty))) 42)

    (define list-sum
      (lambda (xs)
        (cond
          ((empty? xs) 0)
          ((pair? xs) (+ (first xs)
                         (list-sum (rest xs))))))

## Rekursion über natürliche Zahlen
Beispiel: Fakultätsfunktion n!

    (: factorial (natural -> natural))
    (define factorial
      (lambda (n)
        (cond
          ((= n 0) 1)
          ((> n 0) (* (factorial (- n 1)) n)))

Allgemeine Schablone:

    (: {f} (natural -> {t}))
    (define {f}
      (lambda (n)
        (cond
          ((= n 0) ...)
          ((> n 0) ... ({f} (- n 1)) ...))))

eine Funktion, die nach der Schablone für Listen oder natürliche Zahlen geschrieben ist, terminiert immer (= liefert immer ein Ergebnis)

Reduktion kann durchaus zur Konstruktion von Ausdrücken führen, die zunehmende Größe aufweisen

(im Beispiel factorial bestimmt das Argument die Größe)
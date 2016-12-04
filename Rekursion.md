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
eine natürliche Zahl (natural) ist entweder 0 (zero) oder der Nachfolger (succ) einer natürlichen Zahl

\mathbb {N}  
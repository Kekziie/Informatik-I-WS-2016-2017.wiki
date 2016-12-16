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

Allgemeine Schablone für Funktion {f}, die Liste xs konsumiert:

    (: {f} ((list-of {t1}) -> {t2}))
    (define {f}
      (lambda (xs)
        (cond
          ((empty? xs) ...)
          ((pair? xs) ... (first xs)
                      ... ({f} (rest xs)) ...))))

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

## Endrekursion
Reduktion kann durchaus zur Konstruktion von Ausdrücken führen, die zunehmende Größe aufweisen (für factorial bestimmt das Argument die Größe)

Wenn möglich erzeugt man einen Reduktionsprozess, bei dem ein konstanter Platzverbrauch -unabhängig von Funktionsargumenten- zu sehen ist

Idee:schleifen des Zwischenergebnisses in einem akkumulierendem Argument durch die Berechechnung, sodass der Akkumulator am Ende das Endergebnis enthält

    (: fac-worker (natural natural -> natural))

    (define fac-worker
      (lambda (n acc)
        (cond
          ((= n 0) acc)
          ((> n 0) (fac-worker (- n 1) (* acc n)))))))

    (: fac (natural -> natural))

    (define fac
      (lambda (n)
        (fac-worker n 1)))

Ein Reduktionsprozess ist iterativ, falls seine Größe konstant ist, z.B. fac-worker ist iterativ, weil der rekursive Aufruf ersetzt den aktuell reduzierten Ausdruck vollständig. Es gibt keinen Kontext (ungebundenen Ausdruck), der auf das Ergebnis des rekursiven Aufrufs "wartet".

Ein Prozeduraufruf ist endrekursiv (tail call), wenn er keinen Kontext besitzt.

Prozeduren, die nur endrekurive Prozedureaufrufe enthalten. heißen selbst endrekursiv.
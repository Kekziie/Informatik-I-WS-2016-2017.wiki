# syntaktischer Zucker

verschiedene Schreibweisen mit gleicher Funktionalität

    (if {t1} {e1} {e2})

    (cond ({t1} {e1})
          (else {e2}))

=====

    (let (({id1} {e1}) ... ({id(n)} {e(n)})) {e})

    ((lambda ({id1} ... {id(n)}) {e}) {e1} ... {e(n)})

=====

    (list {e1} {e2} ... {e(n)}

    (make-pair {e1}
               (make-pair {e2}
                          ...
                          (make-pair {e(n)}
                                     empty)))

=====

    (delay {e})  

    (lambda () e)

=====

    (quote {e})

    '{e}
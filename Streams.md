unendliche Ströme von Elementen x der Signatur %a, ein Stream ist ein Paar bestehend aus einem stream-head und einem stream-tail

### delay
verzögerte Auswertung eines Ausdrucks

     (: delay (%a -> (-> %a)))

(delay {e}): verzögerte Auswertung des Ausdrucks {e} und liefert "Versprechen" (promise) {e} bei Bedarf später auswerten zu können

### force

    (: force ((-> %a) -> %a))

    (define force
       (lambda (p)
          (p)))

(force {p}): erzwinge Auswertung des Promise {p}, liefere Wert des verzögerten Ausdrucks
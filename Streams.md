unendliche Ströme von Elementen x der Signatur %a, ein Stream ist ein Paar bestehend aus einem stream-head und einem stream-tail

### promise
(promise {t}): Versprechen, einen Wert der Signatur t zu liefern

    (define promise
      (lambda (t)
        (signature (-> t))))

### delay
verzögerte Auswertung eines Ausdrucks

     (: delay (%a -> (-> %a)))

(delay {e}): verzögerte Auswertung des Ausdrucks {e} und liefert "Versprechen" (promise) {e} bei Bedarf später auswerten zu können

syntaktischer Zucker: (delay {e}) <=> (lambda () e)

### force

    (: force ((-> %a) -> %a))

    (define force
       (lambda (p)
          (p)))

(force {p}): erzwinge Auswertung des Promise {p}, liefere Wert des verzögerten Ausdrucks

### Sieb des Eratosthenes (Generierung aller Primzahlen)
Stream Programm

(1) starte mit dem Stream str der Zahlen 2,3,4,...

(2) die erste Zahl n in str ist eine Primzahl

(3) streichen von allen Vielfachen von n im Stream str

(4) weiter bei (2)

(siehe Funktion in Beispielen)
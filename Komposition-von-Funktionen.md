## compose

((compose f g) x) <=> (f (g x))

Mathe: (compose f g) <=> f o g ["f nach g"]

-> compose konstruiert aus f und g eine neue Funktion ("Funktionsfabrik")

    (: compose ((%b -> %c) (%a -> %b) -> (%a -> %c)))

     (define compose
       (lambda (f g)
         (lambda (x)
            (f (g x)))))

## repeat
n-fache Komposition einer Funktion f mit sich selbst (n-fache Anwendung von f, Expotentiation):
* f^0 = id (Identität id = (lambda (x) x))
* f^n = f^n-1 o f

    (: repeat (natural (%a -> %a) -> (%a -> %a)))

    (define repeat
      (lambda (n f)
        (cond
          ((= n 0) (lambda (x) x))
          ((> n 0) (compose (repeat (- n 1) f) f)))))

### Beispiel
greife auf das n-te Element von xs zu (n>0)

    (: nth (natural (list-of %a) -> %a)

    (define nth
      (lambda (n xs)
         ((compose first (repeat (- n 1) rest)) xs)))

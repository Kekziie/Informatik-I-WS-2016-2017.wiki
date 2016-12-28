von Haskell B. Curry und Moses Schönfinkel

## Curry and Uncurry
 
                            Anwendung auf zwei Argumente (Signatur %a,%b)
    (%a %b -> %c) --------------------------------------------------------------------> %c
      /         ^
      \         /                                                                %c = %c
      / curry   \ uncurry                                                 Schönfinkel Isomorphismus
      \         /                                                         (uncurry (curry f)) = f
      v         \
     (%a -> (%b -> %c)) -------------------------> (%b -> %c) -------------------------> %c
                        Anwendung auf ein Argument            Anwendung auf ein Argument                                           
                              (Signatur %a)                          (Signatur %b)



      (: curry ((%a %b -> %c) -> (%a -> (%b -> %c))))

      (define curry
        (lambda (f)
          (lambda (x)
            (lambda (y)
               (f x y)))))


      (: uncurry ((%a -> (%b -> %c)) -> (%a %b -> %c)))

      (define uncurry
        (lambda (f)
          (lambda (x y)
             ((f x) y))))

* Currying: Anwendung einer Funktion auf ihr erstes Argument liefert eine Funktion der restlichen Argumente
* jede n-stellige Funktion lässt sich in eine alternative **curried** Variante transformieren, die in n-Schritten jeweils nur ein Argument konsumiert : curry /Gegemrichtung: uncurry

     
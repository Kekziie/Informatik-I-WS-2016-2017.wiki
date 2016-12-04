### Division mit 2 Zahlen n und m

    (quotient n m)
    (quotient 10 3) => 3
    (quotient -10.0 3) => -3

ganzzahliges Ergebnis einer Division

    (remainder n m)
    (remainder 10 3) => 1
    (remainder -10 -3) => -1
    (remainder -10.0 3) => -1.0

Rest einer Division einer ganzen Zahl

    (quotient/remainder n m)
    (quotient/remainder 10 3) => 3 1

=====

    (modulo n m)
    (modulo 10 3) => 1

Rest einer Division

### Betrag von einer Zahl x

    (abs x)
    (abs 1.0) => 1.0
    (abs -1) => 1

### max und min
gibt den höchsten bzw. den kleinsten Wert an

    (max x ...)
    (max 1 3 2) => 3
    (max 4 -2.5 3) => 4.0

    (min x ...)
    (min -4 5 0) => -4
    (min 6 2.5 1) => 1.0

### Runden einer Zahl x

    (round x)
    (round 17/4) => 4
    (round 2.5) => 3.0
    (round -2.5) => -3.0

auf- und abrunden von Fließkommazahlen

    (floor x)
    (floor 17/4) => 4
    (floor 2.5) => 2.0
    (floor -2.5) => -3.0

nur abrunden

    (ceiling x)
    (ceiling 17/4) => 5
    (ceiling 2.5) => 3
    (ceiling -2.5) => -2.0

nur aufrunden

### Vergleiche

    (: = (number number -> boolean))
    (= 1 1.0) => #t
    (= 4 5) => #f

    (: <= (number number -> boolean))
    (<= 0 1) => #t
    (<= 4 4.0) => #t
    (<= 5 -1) => #f

ähnlich auch <, >, >=

### Wurzel ziehen

    (sqrt x)
    (sqrt 4) => 2
    (sqrt 4/9) => 2/3
    (sqrt 2) => 1.414213562373095

### Potenz

    (expt x w)
    (expt 4 2) => 16 (= 4^2)
    (expt 4 0) => 1 (= 4^0)


    
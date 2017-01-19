# Signaturen
Signatur prüft, ob ein Name {id} an einen Wert einer angegebenen Sorte gebunden wird
    
    (: {id} {signatur})

Signaturverletzungen werden protokolliert

bei Auswertung keinen Wert

### eingebaute Signaturen
* natural (Zahl 0 enthalten)
* integer
* rational
* real
* number
* boolean
* string
* image

## Prozedur-Signaturen
spezifizieren Signaturen für Parameter {p1}, {p2}, ... und Ergebniswert der Prozedur

    (: {id} ({sig-p1} {sig-p2} ... -> {sig-Ergebnis}))

bei jeder Anwendung der Funktion {id}, wird auf Signaturverletzung geprüft

### one-of
lässt genau einen der n aufgezählten Werte zu

    (one-of {e1} {e2} ... {e(n)})

### mixed
ist gültig für jeden Wert, der mindestens eine der Signaturen {t1} ... {t(n)} erfüllt

    (mixed {t1} ... {t(n)})

### predicate
ist spezifischer (restriktiver) als Signatur {t}

eine Signatur (predicate {p}) gilt für jeden Wert x mit Signatur {t} für den zusätzlich ({p} x) => #t gilt

    (predicate {p})

### combined
Mit combined kann man mehrere Signaturen kombinieren

    (combined {signature1} ... {signature(n)})

Beispiel: die Signatur (pips t) erlaubt in diesem Beispiel nur ein Argument mit der Signatur t und einen Wert von 1 2 3 4 5 oder 6, d.h. das Argument muss hier zwei Signaturen, in einer kombiniert, erfüllen (sinnvoll wäre t=natural zu wählen (pips natural))

    (define pips
      (lambda (t)
         (signature (combined t
                              (one-of 1 2 3 4 5 6)))))

### neuen Signaturnamen bestimmen
Einführung eines neuen Signaturnamens {new-t} für die Signatur {t}

    (define {new-t}
      (signature {t}))

Beispiele:

    (define farbe
        (signature (one-of "karo" "herz" "pik" "kreuz"))

    (: {f} (natural -> farbe))


    (define 1-to-4?
        (lambda (x)
           (<= 1 x 4)))

    (define 1-to-4
        (signature (predicate 1-to-4?))

    (: {f2} (1-to-4 -> real))

## polymorphe Signaturen
Beispiel

    (: id (%a -> %a))
    (define id (lambda (x) x))

    (: const (%a %b -> %a))
    (define const (lambda (x y) x))

    (: proj ((one-of 1 2) %a %b -> (mixed %a %b)))
    (define proj
      (lambda (i x y)
         (cond ((= i 1) x)
               ((= i 2) y))))

eine polymorphe Signatur steht für alle Signaturen, in denen die Signaturvariablen konsistent durch konkrete Signaturen ersetzt werden



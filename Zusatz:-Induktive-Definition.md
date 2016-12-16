## Definition - Peano Axiome

(P1) 0∈N (Null)

(P2) ∀n∈N:succ(n)∈N (Nachfolger)

(P3) ∀n∈N:succ(n)≠0

(P4) ∀m,n∈N:succ(m)=succ(n)=>m=n

(P5) Induktionsaxiom 

für jede Menge M Teilmenge von N: Falls 0∈M und  ∀n:(n∈M=>succ(n)∈M), dann ist M=N

# Beweisschema der vollständigen Induktion
Sie P(n) ist eine Eigenschaft einer Zahl n∈N (Prädikat)

     (: P (natural -> boolean))

Ziel: zeige ∀n∈N:P(n)

Definiere: M:={n∈N: P(n) gilt} Teilemenge von N

(P5) Iduktionsaxiom für M

Falls P(0) [Induktionsbasis] und ∀n:(P(n)=>P(succ(n))) dann ∀n∈N:P(n) [Induktionsschritt]

Beispiel: Jedes f, das sich an die Schablone für Funktionen über natürliche Zahlen hält liefert immer ein Ergebnis (terminiert immer)

Sei (: f (natural -> %a) als definiert durch

    (define f
      (lambda (n)
        (if (= n 0)
            basis
            (step (f (- n 1)) n))))

Bemerkung:

    (: basis %a) ; Ausdruck
    (: step (%a natural -> %a) totale Funktion

Dann gilt: P(n)=f(n) terminiert mit Ergebnis der Signatur %a

Beweis:

1) Induktionsbasis P(0)

f(0) 
 

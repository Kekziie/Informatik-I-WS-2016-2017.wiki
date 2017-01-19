## Definition - Peano Axiome

(P1) 0∈N (Null)

(P2) ∀n∈N:succ(n)∈N (Nachfolger)

(P3) ∀n∈N:succ(n)≠0

(P4) ∀m,n∈N:succ(m)=succ(n)=>m=n

(P5) Induktionsaxiom 

für jede Menge M Teilmenge von N: Falls 0∈M und  ∀n:(n∈M=>succ(n)∈M), dann ist M=N

### Beweisschema der vollständigen Induktion
Sie P(n) ist eine Eigenschaft einer Zahl n∈N (Prädikat)

     (: P (natural -> boolean))

Ziel: zeige ∀n∈N:P(n)

Definiere: M:={n∈N: P(n) gilt} Teilemenge von N

(P5) Iduktionsaxiom für M

Falls P(0) [Induktionsbasis] und ∀n:(P(n)=>P(succ(n))) [Induktionsschritt], dann ∀n∈N:P(n) 

### Beispiel 
Jedes f, das sich an die Schablone für Funktionen über natürliche Zahlen hält liefert immer ein Ergebnis (terminiert immer)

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

f(0) => (if (= 0 0) basis ...) => (if #t basis ...) => basis

2) Induktionsschritt ∀n:(P(n)=>P(n+1))

(f n+1) => (if (= n+1 0) ... (step ...)) => (if #f ... (step ...))

        => (step (f (- n+1 1)) n+1) => (step (f n) n+1) => (step R n+1) terminiert

## Definition Listen
die Menge M* (=Listen mit Elementen aus M (list-of M)) ist induktiv definiert

(L1) empty∈M*

(L2) ∀x∈M, xs∈M*: (make-pair x xs)∈M*

(L3) Nichts sonst in M*

### Schema der Listeninduktion
Sei P(xs) eine Eigenschaft von Listen über M:

    (: P ((list-of M) -> boolean))

Falls P(empty) [Induktionsbasis] und ∀x∈M, xs∈M*:(P(xs)=>P(make-pair x xs)) [Induktionsschritt], dann ∀xs∈M*:P(xs)

## Induktion über Binärbäume
Sei P(t) eine Eigenschaft von Binärbäumen t∈T(M), also (: P ((btree-of M) -> boolean)).

Falls P(empty-tree) [Induktionsbasis] und ∀x∈M,l∈T(M),r∈T(M): P(l) and P(r) => P((make-node l x r)) [Induktionsschritt] dann ∀t∈T(M):P(t).

Beispiel: Zusammenhang zwischen Größe (btree-size) und Tiefe (btree-depth) eines Binärbaumes t (für (btree-size)- und (btree-depth)-Definition siehe Kapitel Binärbäume)

P(t) = (btree-depth t) <= (btree-size t) <= 2^(btree-depth t) -1

1) Induktionsbasis: P(empty-tree)

(btree-size empty-tree) => 0

                        = 2^0 -1 

                        <= 2^(btree-depth empty-tree) -1

2) Induktionsschritt: P(l) and P(r) => P((make-node l x r)) 

   (btree-size (make-node l x r))

=> (btree-size l) + 1 + (btree-size r)

<= 2^(btree-depth l) -1 + 1 +2^(btree-depth r) -1

= 2^(btree-depth l) + 2^(btree-depth r) -1

<= 2* max(2^(btree-depth l),2^(btree-depth r)) -1

=  2*2^max((btree-depth l),(btree-depth r)) -1

=  2^1+max((btree-depth l),(btree-depth r)) -1

<= 2^(btree-depth (make-node l x r)) -1



 

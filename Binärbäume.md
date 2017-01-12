Menge der Binärbäume T(M) über M ist induktiv definiert

(T1) empty-tree ∈ T(M)

(T2) ∀n∈M,l,r∈T(M):(make-node l x r) ∈ T(M)

(T3) Nichts sonst ist in T(M)

Hinweise:
*Jeder Knoten (made-node) in einem Binärbaum hat zwei Teilbäume l und r sowie eine Markierung (label) x∈M
*vergleiche: M* und T(M), empty-list und empty-tree, make-pair und make-node

Terminologie:
*Anfang des Baumes wird Wurzel (root) genannt
*ein Knoten, der nur leere Teilbäume besitzt heißt Blatt (leaf); alle anderen Knoten sind innere Knoten (inner nodes)

### Bäume sind DIE induktive Datenstruktur in der Informatik!!


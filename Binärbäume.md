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

### Tiefe (depth)
Die Tiefe eines Binärbaumes t ist die maximale Länge eines Wege von der Wurzel bis zu einem leeren Teilbaum

    (: btree-depth ((btree-of %a) -> natural))

    (define btree-depth
      (lambda (t)
        (cond
          ((empty-tree? t) 0)
          ((node? t) (+ 1 (max (btree-depth (node-left-branch t))
                               (btree-depth (node-right-branch t))))))))
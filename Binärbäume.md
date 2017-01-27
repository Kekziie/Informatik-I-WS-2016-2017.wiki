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

### Definition

Ein Knoten (node) besitzt: einen linken Zweig (left-branch), eine Markierung (label) und einen rechten Zweig (right-branch)

    (: make-node (%a %b %c -> (node-of %a %b %c)))
    (: node-left-branch  ((node-of %a %b %c) -> %a))
    (: node-label        ((node-of %a %b %c) -> %b))
    (: node-right-branch ((node-of %a %b %c) -> %c))

    (define-record-procedures-parametric node node-of
       make-node
       node?
      (node-left-branch
       node-label
       node-right-branch))

leerer Baum (the-empty-tree) besitzt keine weiteren Eigenschaften

    (: make-empty-tree (-> the-empty-tree))

    (define-record-procedures the-empty-tree
      make-empty-tree
      empty-tree?
     ())

    (: empty-tree the-empty-tree)
    (define empty-tree (make-empty-tree))

Signatur für Binärbäume (btree-of t) 

    (define btree-of
      (lambda (t)
         (signature (mixed the-empty-tree
                           (node-of (btree-of t) t (btree-of t))))))

### Tiefe (depth)
Die Tiefe eines Binärbaumes t ist die maximale Länge eines Wege von der Wurzel bis zu einem leeren Teilbaum

    (: btree-depth ((btree-of %a) -> natural))

    (define btree-depth
      (lambda (t)
        (cond
          ((empty-tree? t) 0)
          ((node? t) (+ 1 (max (btree-depth (node-left-branch t))
                               (btree-depth (node-right-branch t))))))))

### Größe (size)
Die Größe eines Binärbaumes t ist seine Anzahl der Knoten.

    (: btree-size ((btree-of %a) -> natural))

    (define btree-size
      (lambda (t)
        (cond 
          ((empty-tree? t) 0)
          ((node? t) (+ (btree-size (node-left-branch t))
                        1
                       (btree-size (node-right-branch t)))))))

### Listenfaltung (btree-fold) 
Tree-Transformer für Bäume t:

    (: btree-fold (%b (%b %a %b -> %b) (btree-of %a) -> %b))

    (define btree-fold
      (lambda (z c t)
        (cond 
          ((empty-tree? t) z)
          ((node? t) (c (btree-fold z c (node-left-branch t))
                        (node-label t)
                        (btree-fold z c (node-right-branch t)))))))

### Markierung links-außen (leftmost)
Bestimme die Markierung lm links-außen im Baum t (oder empty, falls t leer ist)

    (: leftmost ((btree-of %a) -> (list-of %a)))

    (define leftmost
       (lambda (t)
          (btree-fold empty
                      (lambda (l1 x l2) (if (empty? l1) 
                                            (list x)
                                            l1))
                      t)))

## Baumdurchläufe
### Tiefdurchlauf (depth-first-traversal)
Ein Tiefdurchlauf eines Baumes t sammelt die Markierungen jedes Knoten n in t auf. Die Markierungen der Teilbäume l,r des Knotens n=(make-node l x r) werden vor x eingesammelt.

Je nachdem, ob x (a) zwischen, (b) vor, (c) nach den Markierungen von l,r eingeordnet wird, erhält man ein

(a) inorder traversal    (1)(2)(3)

(b) preorder traversal   (2)(1)(3)

(c) postorder traversal. (1)(3)(2)

    (: inorder ((btree-of %a) -> (list-of %a))

    (define inorder
       (lambda (t)
          (btree-fold empty
                      (lambda (xs1 x xs2) (append 
                                               xs1             ; (1)
                                               (list x)        ; (2)
                                               xs2))           ; (3)
                      t)))

### Breitendurchlauf (breath-first-traversal)
Ein Breitendurchlauf eines Baumes t sammelt die Markierungen der Knoten ebenenweise von der Wurzel ausgehend auf.

Idee: Gegeben sei eine Liste ts von Bäumen

(1) Sammle die Liste der Markierungen der Wurzeln der (nicht-leeren) Bäumen in ts (= (roots ts))

(2) Bestimme die Liste ts' der Teilbäume der (nicht-leeren) Bäume in ts (= (subtrees ts))

(3) Führe (1) rekursiv auf ts' aus

(4) Konkateniere die Listen aus (1) und (3)

(Hinweis: Man braucht Definition von flatten und filter)

Breitendurchlauf für die Liste der Bäume ts

    (: traverse ((list-of (btree-of %a)) -> (list-of %a)))
    (define traverse
      (lambda (ts)
         (cond ((empty? ts) empty)
               ((pair? ts)  (append (roots ts) 
                                    (traverse (subtrees ts)))))))

Liste der Wurzelmarkierungen der nicht-leeren Bäume in ts

    (: roots ((list-of (btree-of %a)) -> (list-of %a)))
    (define roots
       (lambda (ts)
          (map node-label 
               (filter node? ts))))

Liste der Teilbäume der nicht-leeren Bäume in ts

    (: subtrees ((list-of (btree-of %a)) -> (list-of (btree-of %a))))
    (define subtrees
       (lambda (ts)
         (flatten 
           (map (lambda (t) (list (node-left-branch t)
                                  (node-right-branch t)))
                (filter node? ts)))))

Breitendurchlauf für den Baum t

    (: levelorder ((btree-of %a) -> (list-of %a)))
    (define levelorder
      (lambda (t)
        (traverse (list t))))
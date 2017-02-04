## λ-Kalkül
Das λ-Kalkül ist eine Notation für beliebige Funktionen entwickelt in den 1930er von Alonzo Church (1903-1995). Seither verwendet als theoretischer Unterbau für Programmiersprachen.

### Syntax
Die Menge der Ausdrücke (expressions) E des λ-Kalküls ist induktiv definiert.

Sei V unendliche Menge von Variablennamen

* ∀v∈V: v∈E (Variablen)
* ∀e1,e2∈E: (e1 e2)∈E (Applikation: e1 ist Funktion, e2 ist Argument)
* ∀v∈V, e1∈E: (λv.e1)∈E (Abstraktion: v ist Parameter, e1 ist Rumpf

[((e1 e2) e3) <=currying=> (e1 e2 e3)]

### Beispiele

* y∈E
* (λy.y)∈E (Identitätsfunktion)
* (λy.z)∈E (Funktion ignoriert Argument yund liefert z)
* ((f x) y)∈E (Anwendung von f auf x und y [currying])
* (λf.(f x))∈E (Anwendung von Argument f auf x [H.O.P. Typ 1])

## Freie/ gebundene Variablen
Welche Variablen eines Ausdrucks frei/ gebunden?
* free(v) = {v}
* free((e1 e2)) = free(e1) ∪ free(e2)
* free ((λx.e1)) = free(e1) \ {x}

* bound(v) = ∅
* bound((e1 e2)) = bound(e1) ∪ bound(e2)
* (bound((λv.e1)) = bound(e1) ∪ {v}

**Achtung:** Bindung/ Freiheit muss für jedes Vorkommen einer Variablen seperat entschieden werden!

Beispiel:
E2 = (**x** (λx._x_))
* free(E2) = {**x**}
* bound(E2) = {_x_}

## β-Reduktion
Die Anwendung einer Funktion (= λ-Abstraktion) auf ein Argument wird im λ-Kalkül durch β-Reduktion ( --β--> ) beschrieben. Die Applikation ((λx.e1) e2) wird druchgeführt, indem

(1) eine Kopie des Rumpfes e1 hergestellt wird und

(2) alle freien Vorkommen von v in e1 durch e2 ersetzt werden

### Beispiele

           ((λx. (* ((λx. (+ x a)) b) x)) c)
    --β--> (* ((λx. (+ x a)) b) c)
    --β--> (* (+ b a) c)
=====
           ((λx.apfel) baum)
    --β--> apfel
=====
           ((λx. ((λy. (* y x)) a)) b)
    --β--> ((λy. (* y b)) a)
    --β--> (* a b)
=====
           ((λf. (f c)) (λx. (+ x a)))
    --β--> ((λx. (+ x a)) c)
    --β--> (+ c a)

### Definition
((λx.e) a) --β--> e[x→a] 

(e ist Kopie des Rumpfes, [x→a] meint: "ersetze freie Vorkommen von x in e durch a")

(1) x[x→a] = a

(2) v[x→a] = v

(3) (e1 e2)[x→a] = (e1[x→a] e2[x→a])

(4) (λx.e)[x→a] = (λx.e)

(5) (λv.e)[x→a] = (λv.e[x→a]) falls v nicht frei von a

(6) (λv.e)[x→a] = (λv'.e[v→v'])[x→a] sonst; (v' neuer Variablenname)
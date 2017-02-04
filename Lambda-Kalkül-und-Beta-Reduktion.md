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
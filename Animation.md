Um Animationen in Racket zu definieren, braucht man das Teachpack "universe".

## Big Bang

    (big-bang {init}
              (on-tick {tock}
              (to-draw {render} {w} {h}))
                              ; {width} und {height} optional

* Startzustand

    (: {init} %a)

* Funktion, die neuen aus alten Zustand berechnet, wird 28 Mal pro Sekunde aufgerufen

    (: {tock} (%a -> %a))

* Funktion. die aus aktuellen Zustand eine Szene berechnet (wird in Fenster mit {w}x{h} Pixeln angezeigt)

    (: {render} (%a -> image))

* beim Schließen der Animation wird der letzte aktuelle Zustand zurückgegeben
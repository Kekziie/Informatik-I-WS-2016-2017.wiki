     (require 2htdp/image)
## Formen
### Kreis

    (circle {radius} {mode} {color})
    (circle 10 "solid" "blue")
    (circle 2.5 "outline" "orchid")

### Ellipse

    (ellipse {width} {height} {mode} {color})
    (ellipse 10 20 "solid" "black")

### Dreiecke

    (triangle {side-length} {mode} {color})
    (triangle 10 "solid" "red")
gleichseitiges Dreieck

    (right-triangle {side-length1} {side-length2} {mode} {color})
    (right-triangle 12.5 25.5 "solid" "chocolate")
rechtwinkliges Dreieck

    (triangle/sss {side-length-a} {side-length-b} {side-length-c} {mode} {color})
    (triangle/sss 20 15 10 "solid" "aquamarine")
Dreieck mit den Seitenlängen abc

### Quadrat

    (square {side-length} {mode} {color})
    (square 10 "solid" "orange")

### Rechteck

    (rectangle {width} {height} {mode} {color})
    (rectangle 20 15 "solid" "slateblue")

### Rhombus
 
    (rhombus {side-length} {angle} {mode} {color})
    (rhombus 10 60 "solid" "aqua")

### Stern

    (star {side-length} {mode} {color})
    (star 33 "solid" "gray")

### Polygon
 
    (regular-polygon {side-length} {side-count} {mode} {color})
    (regular-polygon 30 3 "outline" "yellow") => {Dreieck}
    (regular-polygon 40 8 "solid" "pink") => {Oktagon/ Achteck}

## Linien und Text
### Linien

    (line {x1} {y1} {color})
    (line 30 30 "black")

zeichnet Linie mit x1-/y1-Koordinaten

### Text

    (text {string} {font-size} {color})
    (text "hello" 45 "olive")
    (text "BAUM" 500 "green")

## Overlay
### beside

    (beside {i1} {i2} ... {i(n)})

stellt {i1} {i2} ... {i(n)} Bilder von links nach rechts nebeneinander entlang ihres Zentrums auf

    (beside/align {y-place} {i1} ... {i(n)})

stellt Bilder nebeneinander auf entlang des "y-place" (z.B. "bottom" "top" ...)

### above

    (above {i1} ... {i(n)})

stellt {i1} ... {i(n)} Bilder von oben nach unten entlang ihres Zentrums auf

    (above/align {x-place} {i1} ... {i(n)})

stellt Bilder untereinander auf entlang des "x-place" (z.B. "left" "right" ...)

### overlay

    (overlay {i1} ... {i(n)})

legt Bilder {i1} ... {i(n)} im Zentrum übereinander, wobei {i1} ganz vorne liegt

    (overlay {x-place} {y-place} {i1} ... {i(n)})

legt Bilder in x/y-Ausrichtung übereinander

    (overlay/xy {i1} {x} {y} {i2})

legt Bild {i1} auf {i2} mit Verschiebung von x-pixel nach rechts/links und y-pixel nach oben/unten


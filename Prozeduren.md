## Definition
ein Wert kann an einen Namen (identifier) gebunden werden

    (define {id} {expression})

erlaubt konsistente Wiederverwendung und dient zur Selbstdokumentation von Programmen

Namen können beliebig gewählt werden

Verbote: 
1. besondere Zeichen dürfen nicht vorkommen (z.B. () {} " ` ´#)
2. der Name darf keinem numerischen Literal gleichen
3. kein Whitespace (Leertaste, Tabulator, Newlines)

Groß- /Kleinschreibung im Identifier nicht relevant

## Lambda-Abstraktion
erlaubt Formulierung von Ausdrücken in denen mittels Parametern von konkreten Werten abstrahiert wird

    (lambda ({p1} {p2} ...) {expression})

{expression} ist der Rumpf der Lambda-Abstraktion und enthält die Parameter {p(i)}

Wert der Lambda-Abstraktion #{procedure}

bei Applikation der Lambda-Abstraktion führt zur Ersetzung aller vorkommenden Parameter im Rumpf durch die angegebenen konkreten Argumente

### let
Sprachlevel: Die Macht der Abstraktion
 
mittels let lassen sich Werte an lokale Namen binden

    (let (({id1} {e1})
           ...
          ({id(n)} {e(n)})))
        {e}

die Ausdrücke {e1} ... {e(n)} werden parallel ausgewertet -> {id1} ... {id(n)} können in {e} (und nur dort!!) verwendet werden

nur lokale Verwendung, d.h. nicht außerhalb von (let ...)


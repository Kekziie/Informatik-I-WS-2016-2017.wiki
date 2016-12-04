### Record-Definition
Record-Definition legt fest:
* Record-Signatur (Name)
* Konstruktor (baut aus Komponenten ein Record)
* Prädikat
* Liste von Selektoren


       (define-record-procedures {t}
          make-{t}
          {t}?
          ({t}-{c1}
           ...
           {t}-{c(n)}))


{t} Signaturname, make-{t} Konstruktor, {t}? Prädikat, ({t}-{c1} ... {t}-{c(n)}) Liste der Selektoren (legt Komponenten -Anzahl,Reihenfolge,Name- fest)

### Signatur für Konstruktor und Selektor
für Record-Signatur {t} mit n Komponenten {c1} ... {c(n)}

    (: make-{t} ({t1} ... {t(n)} -> {t})

    (: {t}-{c(i)} ({t} -> {t(i)}))
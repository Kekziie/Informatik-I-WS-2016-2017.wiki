### Record-Definition
    (define-record-procedures {t}
       make-{t}
       {t}?
      ({t}-{c1}
        ...
      {t}-{c(n)}))

{t} Signaturname, make-{t} Konstruktor, {t}? Prädikat, ({t}-{c1} ... {t}-{c(n)}) Liste der Selektoren (legt Komponenten -Anzahl,Reihenfolge,Name- fest)

### Daten-Definition

    (define {id}
      (make-{t} ... ... ...))

Definition einer Datei eines Records wird mit dem Konstruktor make-{t} eingeleitet. Es werden Werte für die jeweilige Selektoren, natürlich auch der Signatur entsprechend, eingesetzt.

### Signatur für Konstruktor und Selektor
für Record-Signatur {t} mit n Komponenten {c1} ... {c(n)}

    (: make-{t} ({t1} ... {t(n)} -> {t})

    (: {t}-{c(i)} ({t} -> {t(i)}))

### Prozeduren für Record-Definitionen

    (: {f} (... -> {t}))
    (define {f}
       (lambda (...)
           (... (make-{t} ...) ...))

Prozedur {f} die zusammengesetzte Daten der Signatur {t} konstruiert/ produziert -> Konstruktoraufruf für {t} muss enthalten sein

    (: {f} ((mixed {t1} ... {t(n)}) -> ...))
    (define {f}
      (lambda (x)
        (cond
          (({t1}? x) ...)
           ...
          (({t(n)} x) ...))))

Prozeduren, die gemischte Daten der Signaturen {t1} ... {t(n)} konsumieren

### Prädikat von Record-Definitionen
Prädikat {t}? einer Record-Signatur {t} unterscheidet Werte der Signatur {t} von allen anderen Werten

    (: {t}? (any -> boolean))
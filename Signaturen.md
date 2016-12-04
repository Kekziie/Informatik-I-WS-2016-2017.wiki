# Signaturen
Signatur prüft, ob ein Name {id} an einen Wert einer angegebenen Sorte gebunden wird
    
    (: {id} {signatur})

Signaturverletzungen werden protokolliert

bei Auswertung keinen Wert

### eingebaute Signaturen
* natural (Zahl 0 enthalten)
* integer
* rational
* real
* number
* boolean
* string
* image

### Prozedur-Signaturen
spezifizieren Signaturen für Parameter {p1}, {p2}, ... und Ergebniswert der Prozedur

    (: {id} ({sig-p1} {sig-p2} ... -> {sig-Ergebnis}))

bei jeder Anwendung der Funktion {id}, wird auf Signaturverletzung geprüft



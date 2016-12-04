# Testfälle
dokumentieren des erwarteten Ergebnis einer Prozedur für ausgewählte Argumente

### check-expect

    (check-expect {e1} {e2})

wertet Ausdruck {e1} aus und testet, ob der erhaltene Wert der Erwartung (hier: Wert {e2}) entspricht

Test-Verletzungen werden protokolliert

bei Auswertung keinen Wert

### check-within

    (check-within {e1} {e2} {abweichungsrate})

funktioniert gleich wie check-expect

kann Fließkommazahlen vergleichen mit einer angegebener Abweichungsrate

### check-error

    (check-error {e} {msg})

testet Programmabbruch mit Fehlermeldung {msg}
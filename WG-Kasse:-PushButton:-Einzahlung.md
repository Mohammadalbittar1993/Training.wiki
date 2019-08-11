void MainWindow::on_pBEinzahlung_clicked()

{

/* Die Funktion ist von der Klasse MainWindow und hat keinen Rückgabewert (void) und keine Eingabeparameter.

Sie ist ein Listener, wartet somit auf eine Aktion (hier das Klicken des Push- Buttons "Einzahlung") und wird dann ausgeführt.*/

mbid = ui -> dropdown -> currentIndex(); //"ui" ist von der Klasse MainWindow, der in dem Widget "dropdown" eingegebene Wert "currentIndex ()" wird in der Variable "mbid" als ausgewählter Mitbewohner gespeichert value = ui -> dblSpinBetrag -> value(); //von dem Objekt "ui" wird der im Widget "dblSpinBetrag" eingegebene Wert "vaule()" in der Variable "value" als Geldbetrag für Einzahlungen gespeichert

// der Array "mb" (enthält die Mitbewohner) des Typs MB enthält zwei Attribute, in denen der Name und der aktuelle Kontostand gespeichert werden

mb[mbid].credit += value; ////Der Kontostand "mb [i]. credit" des ausgewählten Mitbewohners "mbid" wird um den ausgewählten Geldbetrag "value" erhöht

reset(); //Die Werte wurden nur im Array verändert, jedoch noch nicht auf dem GUI angezeigt, durch die Funktion "reset()" werden die Einträge auf dem GUI neu eingetragen und somit aktualisiert

}
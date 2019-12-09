    Anwendungslogik
# Funktionen

* 1.Benutzer gelangt an das User Interface
* 2.Benutzer gibt auf der Suchleiste gewünschten Kurs ein
* 3.Benutzer gibt Mitgliedsnummer ein und meldet sich für 
  den Kurs an

* 4.Benutzer gelangt zurück an die Startseite und kann je 
  nach Bedarf ein Auto reservieren

* 5.Die Route zwischen dem Standort des Studios, wo der 
  Nutzer angemeldet ist und dem Zielstudios wird 
 berechnet

* 6.Es wird geprüft, ob nur diese Route gefahren wurde

# Was passiert im Hintergrund?
* 1.App verbindet sich mit dem Internet und lädt die Inhalte, die angezeigt werden müssen
* 2.Indem die Suche startet, werden in den einzelnen Kursen die Menge der Teilnehmer zu dem Zeitpunkt in dem Kurs abgefragt. Falls dieser die maximale Teilnehmeranzahl schon überschritten hat, wird ein Studio angezeigt, der sich in der Nähe des Benutzers befindet und diesen gewünschten Kurs anbietet. Dafür muss ebenso der momentane Standort des Benutzers identifiziert werden. Dies wird durch die API Places durchgeführt. Also erst Standort identifizieren, dann prüfen welche Studios sich in der Nähe befinden, dann prüfen ob sich der gewünschte Kurs dort befinden, falls ja, Studio als Ergebnis liefern, falls nein, in dem Studio der sich als nächstes in der Nähe befindet suchen
* 3.Es wird auf die zuständige Datenbank zugegriffen und geprüft, ob die Mitgliedsnummer einem in der Datenbank gespeicherten Benutzer zugeordnet werden kann
* 4.noch keine Angaben
* 5.Durch API Route wird der Standort des Benutzers und des Zielstudios ermittelt und die Route, die dazwischen liegt wird berechnet und ausgegeben
* 6.Durch das Navigationssystem, was in dem Fahrzeug integriert ist, kann man mittels GPS den momentanen Standort ermitteln und das Auto verfolgen


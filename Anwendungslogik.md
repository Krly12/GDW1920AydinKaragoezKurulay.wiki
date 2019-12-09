    Anwendungslogik

# Funktionen die angeboten werden:
   * -In der App für die Kurse anmelden
*    -Falls gewünschter Kurs belegt, werden automatisch alternativ Studios in der Nähe mit freien Kursräumen vorgeschlagen
*    -Es wird ein Auto angeboten, um an die Kurse kommen zu können
*    -Eine bestimmte route zum Ziel wird angezeigt und Standort des Wagens wird kontrolliert
*    -API Route und API Places

# Soll folgendermaßen umgesetzt werden:
Benutzer klickt auf die App und gelangt an das User Interface.Dort steht eine Suchleiste zur Verfügung, wo er seinen gewünschten Kurs eingeben muss. Indem die Suche startet, werden in den einzelnen Kursen die Menge der Teilnehmer zu dem Zeitpunkt in dem Kurs abgefragt. Falls dieser die maximale Teilnehmeranzahl schon überschritten hat, wird ein Studio angezeigt, der sich in der Nähe des Benutzers befindet und diesen gewünschten Kurs anbietet. Dafür muss ebenso der momentane Standort des Benutzers identifiziert werden. Also erst Standort identifizieren, dann prüfen welche Studios sich in der Nähe befinden, dann prüfen ob sich der gewünschte Kurs dort befinden, falls ja, Studio als Ergebnis liefern, falls nein, in dem Studio der sich als nächstes in der Nähe befindet suchen. Nachdem das Studio mit dem gewünschten freien Kurs gefunden wurde, gibt der Benutzer seine Mitgliedsnummer ein und meldet sich somit für diesen Kurs.Wenn der Benutzer ein Fahrzeug benötigt Das Fahrzeug wird von dem Studio aus, in dem man angemeldet ist, bis zum alternativen Studio angeboten. Also wird dann die Route zwischen dem Standort des Studios, wo der Benutzer angemeldet ist und dem Standort des alternativen Studios berechnet und gespeichert. Dann wird geprüft, ob das Fahrzeug auch tatsächlich nur diese Route gefahren ist, um Eigennutzen zu vermeiden. 

# passende Algorithmen für die Anwendungslogik:

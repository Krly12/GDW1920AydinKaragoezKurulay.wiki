    Anwendungslogik

# Funktionen die angeboten werden:
   * -In der App für die Kurse anmelden
*    -Falls gewünschter Kurs belegt, werden automatisch alternativ Studios in der Nähe mit freien Kursräumen vorgeschlagen
*    -Es wird ein Auto angeboten, um an die Kurse kommen zu können
*    -Eine bestimmte route zum Ziel wird angezeigt und Standort des Wagens wird kontrolliert
*    -API Route und API Places

# Soll folgendermaßen umgesetzt werden:
Benutzer klickt auf die App und gelangt an das User Interface. Wenn es noch kein Account hat, registriert sich der Nutzer. Ansonsten kann er sich mit seiner Mitgliedsnummer und seinem zugehörigen Passwort anmelden. Für die Registration muss eine Anmeldeverwaltung entwickelt werden. Dem Nutzer werden Name, Vorname, Adresse, Ort der Filiale wo er angemeldet ist und Mitgliedsnummer abgefragt. Mit dieser Abfrage entsteht ein neuer Datensatz in der Tabelle Mitglieder der zugehörigen Datenbank und dort werden die Daten gespeichert. Nachdem der Benutzer sich erfolgreich registriert/angemeldet hat gelangt er an die Hauptseite der App. Dort steht eine Suchleiste zur Verfügung, wo folgende Informationen eingegeben werden müssen: gewünschter Kurs und gewünschtes Studio. Indem die Suche startet, werden in den einzelnen Kursen die Menge der Teilnehmer zu dem Zeitpunkt in dem Kurs abgefragt. Falls dieser die maximale Teilnehmeranzahl schon überschritten hat, wird ein Studio angezeigt, der sich in der Nähe des Benutzers befindet und diesen gewünschten Kurs anbietet. Dafür muss ebenso der momentane Standort des Benutzers identifiziert werden. Also erst Standort identifizieren, dann prüfen welche Studios sich in der Nähe befinden, dann prüfen ob sich der gewünschte Kurs dort befinden, falls ja, Studio als Ergebnis liefern, falls nein, in dem Studio der sich als nächstes in der Nähe befindet suchen. Nachdem das Studio mit dem gewünschten freien Kurs gefunden wurde, werden zwei Optionen angezeigt: Teilnehmen und nicht teilnehmen. Wenn man auf nicht teilnehmen drückt, gelangt man wieder auf die Startseite. Wenn auf teilnehmen gedrückt wird, wird abgefragt, ob ein Fahrzeug benötigt wird oder nicht. Das Fahrzeug wird von dem Studio aus, in dem man angemeldet ist, bis zum alternativen Studio angeboten. Also wird dann die Route zwischen dem Standort des Studios, wo der Benutzer angemeldet ist und dem Standort des alternativen Studios berechnet und gespeichert. Dann wird geprüft, ob das Fahrzeug auch tatsächlich nur diese Route gefahren ist, um Eigennutzen zu vermeiden. 

# passende Algorithmen für die Anwendungslogik:

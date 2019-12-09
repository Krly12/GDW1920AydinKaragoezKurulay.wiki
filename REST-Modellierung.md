* REST Tabelle
# 
Mitglieder (Trainierende)

Ressource         | Methode | Semantik                                                  | content-type (req)          | content-type (res) | HTTP statuscodes                         |
------------------|---------|-----------------------------------------------------------|-----------------------------|--------------------|------------------------------------------|
members            | GET     | Ruft alle Mitglieder ab                                   |                             | Application/json   | 200 OK, 404 Not Found, 500 internal error|
members/{member_id}| GET     | ruft Informationen eines bestimmten Mitglieds ab          |                             | application/json   | 200 OK, 404, 500, 400                    |
members/{member_id}         | PUT     | aktualisiert Informationen über ein   bestimmten Mitglied | application/json            | application/json   | 200,204,404,409,500                      |
members            | POST    | fügt ein neues Mitglied hinzu                             | application/json            | application/json   | 201, 400, 500                            |
members/{member_id}| DELETE  | entfernt ein bestimmtes Mitglied                          | application/json            | application/json   | 204, 404, 405, 503                       |




Mitarbeiter (Trainer)

Ressource         | Methode | Semantik                                                     | content-type (req)          | content-type (res) | HTTP statuscodes                         |
------------------|---------|--------------------------------------------------------------|-----------------------------|--------------------|------------------------------------------|
/employees        | GET     | Abrufen nach Informationen von allen Mitarbeitern (Trainern) |                             | application/json   | 200,404,400,500                          |
/employees/{employee_id}   | GET     | Abfrage nach Informationen eines bestimmten Mitarbeiters     |                             | application/json   | 200,404,400,500                          |
/employees/{employee_id}   | PUT     | Aktualisieren der Informationen eines bestimmten Mitarbeiters| application/json            | application/json   | 200,204,404,409,500                      |
/employees         | POST    | Hinzufügen eines neuen Mitarbeiters                          | application/json            | application/json   | 201,400,500                              |
/employees/{employee_id}    | DELETE  | Entfernen eines bestimmten Mitarbeiters                      | application/json            | application/json   | 204,404,405,503                          |
                       


                                                       
Kurse

Ressource         | Methode | Semantik                                                     | content-type (req)          | content-type (res) | HTTP statuscodes                         |
------------------|---------|--------------------------------------------------------------|-----------------------------|--------------------|------------------------------------------|
/courses          | GET     | Ausgabe aller Kurse                                          |                             | application/json   | 200,404,400,500                          |
/courses/{course_id}     | GET     | Ausgabe der Informationen von einem bestimmten Kurs          |                             | application/json   | 200,400,404,500                          |
/courses/{course_id}     | PUT     | Aktualisiert Informationen von einem bestimmten Kurs         | application/json            | application/json   | 200,204,404,409,500                      |
/courses          | POST    | Hinzufügen eines neuen Kurses                                | application/json            | application/json   | 201,400,500                              |
/courses/{course_id}     | DELETE  | Löschen eines Kurses                                         | application/json            | application/json   | 204,404,405,503                          |





Fahrzeug

Ressource         | Methode | Semantik                                                         | content-type (req)          | content-type (res) | HTTP statuscodes                         |
------------------|---------|------------------------------------------------------------------|-----------------------------|--------------------|------------------------------------------|
/cars            | GET     | Ausgabe aller Fahrzeuge                                          |                             | application/json   | 200,404,400,500                          |
/cars/{car_id}        | GET     | Ausgabe der Informationen von einem bestimmten Fahrzeug          |                             | application/json   | 200,400,404,500                          |
/cars/{car_id}        | PUT     | Aktualisiert Informationen von einem bestimmten Fahrzeug         | application/json            | application/json   | 200,204,404,409,500                      |
/cars             | POST    | Hinzufügen eines neuen Fahrzeugs                                 | application/json            | application/json   | 201,400,500                              |
/cars/{car_id}        | DELETE  | Löschen eines Fahrzeugs                                          | application/json            | application/json   | 204,404,405,503                          |                          




* HTTP Statuscodes:

Die Antwort eines RESTful Webservices beinhaltet einen HTTP Statuscode und ggf. die angeforderte Ressource.

2xx: Erfolg


Code             | Beschreibung                                                                                     |
-----------------|--------------------------------------------------------------------------------------------------|
200 - OK         | Die Anfrage war erfolgreich. Die Antwort enthält je nach Anfragemethode die angeforderten Daten. |
201 - Created    | Bestätigt das Anlegen einer Ressource.                                                           |
204 - No Content | Bestätigt eine Änderung, liefert aber keine Daten zurück.                                        |


4xx: Client-Fehler

Code                      | Beschreibung                                                                                                                           |
--------------------------|----------------------------------------------------------------------------------------------------------------------------------------|
400 - Bad Request         | Die Anfrage konnte vom Webservice aufgrund einer fehlerhaften Syntax nicht verstanden werden. Der Client muss die Anfrage korrigieren. |
404 - Not Found           | Die URI ist ungültig. Sie referenziert keine Ressource.                                                                                |
405 - Method not Allowed  | Die URI referenziert eine bekannte Ressource, aber die Methode kann auf diese Ressource nicht angewendet werden.                       |
409 - Conflict            | Die Anfrage wurde unter einer falschen Annahmen gestellt. Bei PUT: Die Ressource wurde zwischenzeitlich geändert.                      |




5xx:Server-Fehler


Code                       | Beschreibung                                                                                                                           |
---------------------------|----------------------------------------------------------------------------------------------------------------------------------------|
500 - Intenal Server Error | Ein allgemeiner Fehler im Webservice oder Server ist aufgetreten.                                                                      |
503 - Service Unavailable  | Der Dienst ist derzeit nicht verfügbar. Dies kann aufgrund hohen Datenaufkommens oder wegen Wartungsarbeiten passieren.                |


* Die REST Prinzipien (Constrains):

REST wird charakterisiert durch 5 Prinzipien, auch constrains genannt. Wenn ein Interface diese Rest constrains erfüllt, bezeichnet man es als restful. Um eine Rest-konforme Architektur zu erhalten, sind wir diesen Rest Prinzipien befolgt.

1. Adressierbrkeit: Jede Ressource lässt sich mit einer eindeutigen Unique Ressource Identifiers (kurz URI) identifizieren.

2. Repräsentation: Man sieht für jede Ressource eine oder mehrere Repräsentationen vor, die über das Web übertragen werden können. Das können XML, -JSON oder andere Datenstrukturen sein. In unseren Fall nutzen wir die JSON Datenstruktur.

3. Zustandlosigkeit: Der Zustand eines Dialoges wird nicht auf dem Server gespeichert. Bei jeder Anfrage werden sämtliche erforderliche Informationen erneut mitgesendet.

4. allgemeingültige Operationen: Für alle Ressourcen wird ein gleichermaßen gültiger Satz von Operationen definiert. Dies sind die CRUD-Operationen: schaffen, lesen, ändern und löschen einer Ressource. Sie gelten für alle Ressourcen gleichermaßen und wurden bei allen verwendet.

5. Hypermedia: Mit der Repräsentationen einer Ressource werden auch Links auf andere Ressourcen geliefert, die für den weiteren Ablauf des Dialogs wichtig sind.

